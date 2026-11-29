---
kind: component
scope: agent-runtime
status: draft
origin: generated
source_paths: [src/octop_harness/agent.py, src/octop_harness/manager.py, src/octop_harness/registry.py, src/octop_harness/request.py]
symbols: [HarnessAgent, HarnessAgentManager, AgentRegistry, generate_agent_id, ChatRequest, HarnessAgent.close]
upstream: [architecture/index.md, contracts/api/public-and-acp.md]
downstream: [architecture/middleware-pipeline.md, architecture/backends-and-storage.md]
---

# Agent 运行时（核心引擎 / 装配与注册表）

`HarnessAgent` 是 `deepagents.create_deep_agent` 的薄门面：把配置、后端、模型工厂、工具集、中间件与 checkpoint 装配成一张 `CompiledStateGraph`，再对外暴露 `call` / `stream` / `stream_events` 等小接口（`src/octop_harness/agent.py:138`）。`HarnessAgentManager` 是推荐的宿主入口，持有单进程内存注册表与共享 `ChatModelFactory`（`src/octop_harness/manager.py:46`）。

## 1. 引擎核心不变量（Hard Invariants）

1. **装配唯一性**：所有 LLM 对话走 manager 的 `stream/call`；直接 `HarnessAgent(config)` 只适合 backend-only 工作，且无 registry 时 `team_enabled` 是空操作（`AGENTS.md` §8、`src/octop_harness/config/__init__.py:700`）。
2. **图与资源生命周期绑定**：默认 checkpointer 使用 `AsyncSqliteSaver` 上下文，实例持有长生命周期资源；必须显式 `close()` / `aclose()` 或用 `with`/`async with`（`src/octop_harness/agent.py:183`）。同步 `close` 不得放进 `to_thread`，否则 aiosqlite 绑定的事件循环与工作线程互等造成挂起（`src/octop_harness/manager.py:296`）。
3. **单次请求配置隔离**：`ChatRequest.to_runnable_config` 把 `thread_id/user/source/model/skills/conversation_mode/agent_id` 注入 `configurable`，并发请求不修改 Agent 配置（`src/octop_harness/request.py:115`）。
4. **线程 ID 一致性**：`_config_thread_id` 从图实际收到的 config 读回 `thread_id`，文件变更中间件与窗口 drain 必须用同一键（`src/octop_harness/agent.py:105`）。
5. **provider 前置校验**：`HarnessAgentConfig` 缺 provider 时构造即抛 `ValueError`，不延迟到首次对话（`src/octop_harness/agent.py:1440`）。

## 2. 核心类型层次与职责表

```mermaid
classDiagram
    class HarnessAgentManager {
        +create_agent(config) AgentEntry
        +stream(agent_id, request)
        +call(agent_id, request)
        +resume_hitl(agent_id, thread_id, decisions)
        +close() / aclose()
    }
    class AgentRegistry {
        +add(entry)
        +remove(agent_id)
        +list(filters)
    }
    class HarnessAgent {
        +call(request)
        +stream(request)
        +init_workspace()
        +graph / backend / workspace
    }
    class ChatRequest {
        +to_runnable_config()
        +normalize_messages()
    }
    HarnessAgentManager --> AgentRegistry
    HarnessAgentManager --> HarnessAgent
    HarnessAgent --> ChatRequest
```

| 核心符号（类 / 函数） | 源码锚点（`路径:行号`） | 持有的关键状态 | 职责与生命周期 |
|---|---|---|---|
| `HarnessAgent` | `src/octop_harness/agent.py:138` | `_graph`、`_backend`、`_workspace`、`_checkpointer_instance` | 每 Agent 一份，构造即编译图；`close` 释放 sqlite 与模型 client |
| `HarnessAgentManager` | `src/octop_harness/manager.py:46` | `_registry`、`_shared_factory`、`_security_policy`、`_cancel_events`、`_team` | 进程级单例，`close/aclose` 幂等销毁全部 Agent |
| `AgentRegistry` / `AgentEntry` | `src/octop_harness/registry.py:51`、`src/octop_harness/registry.py:30` | `dict[str, AgentEntry]` | 内存表；`add` 重复 ID 抛 `ValueError`（`src/octop_harness/registry.py:74`），`remove` 缺失抛 `KeyError`（`src/octop_harness/registry.py:83`） |
| `generate_agent_id` | `src/octop_harness/registry.py:20` | `_AGENT_ID_ALPHABET` = a-z0-9，长度 6，重试上限 100 | `secrets.choice` 生成不冲突短 ID |
| `ChatRequest` | `src/octop_harness/request.py:28` | `messages`、`thread_id`、`allowed_tools` 等 14 字段 | `__post_init__` 在无 `thread_id` 时生成 `uuid4().hex` 并置 `_auto_thread_id=True` |

## 3. 核心处理管线与关键阈值（Pipeline & Thresholds）

```text
HarnessAgentManager.create_agent (src/octop_harness/manager.py:249)
  ├─ [id] generate_agent_id(occupied=set(registry.agent_ids())) (src/octop_harness/manager.py:258)
  ├─ [merge] replace(config, mcp_server_configs=merge_mcp_server_configs(...)) (src/octop_harness/manager.py:155)
  ├─ [security] _apply_security_policy (src/octop_harness/manager.py:159)
  ├─ [construct] HarnessAgent(effective_config, model_factory=..., team_manager=...) (src/octop_harness/manager.py:160)
  │    └─ _init_graph() -> deepagents.create_deep_agent + 中间件列表 + AsyncSqliteSaver
  ├─ [seed] init_workspace() -> InitResult (src/octop_harness/manager.py:167)
  │    └─ [if 写盘] agent._init_graph() 重编译（模板/skills 在图编译时被读取）
  └─ [register] AgentEntry(created_at=datetime.now(tz=UTC)) -> registry.add (src/octop_harness/manager.py:181)

HarnessAgent.stream (src/octop_harness/agent.py:622)
  ├─ ChatRequest.to_runnable_config (src/octop_harness/request.py:115)
  ├─ [guard: thread_id 空] raise ValueError("thread_id must not be empty") (src/octop_harness/agent.py:851)
  ├─ [guard: messages 空] raise ValueError("messages must not be empty") (src/octop_harness/agent.py:853)
  ├─ graph.astream(..., config) -> LangGraphProtocol 产出 AgentEventType 事件
  ├─ [on cancel] cancel(thread_id) -> event.set() (src/octop_harness/manager.py:434)
  └─ [on HITL] resume_hitl(thread_id, decisions) 复用暂停流的 request 上下文 (src/octop_harness/agent.py:686)
```

| 关键常量 / 阈值 | 代码值 | 源码位置 | 业务/性能作用（修改影响） |
|---|---|---|---|
| `_AGENT_ID_LENGTH` | `6` | `src/octop_harness/registry.py:16` | 短 ID 长度，改大影响 CLI 展示与日志对齐 |
| `_AGENT_ID_MAX_ATTEMPTS` | `100` | `src/octop_harness/registry.py:17` | 冲突重试上限，耗尽抛 `RuntimeError` |
| 默认 `model_retry_max_retries` | `2` | `src/octop_harness/config/__init__.py:667` | 模型失败重试预算，指数退避 1s → 60s（`:668-669`） |
| `get_history` 默认 limit | `50` | `src/octop_harness/manager.py:418` | 历史读取条数 |
| `allowed_tools` 归一化 | 去空 + `dict.fromkeys` 保序去重 | `src/octop_harness/request.py:184` | 与 `configurable.allowed_tools` 求交集（`:143-150`） |

## 4. 上下游调用关系

- **上游调用方**：Python SDK 宿主、`octop-harness` CLI（`src/octop_harness/cli/commands/chat.py:78`）、ACP server（`src/octop_harness/acp/server.py:209`）、插件宿主。
- **下游被调模块**：[中间件管线](middleware-pipeline.md)、[后端与存储](backends-and-storage.md)、[LLM 服务商下游](../integrations/downstream/llm-providers.md)、deepagents 图内核（[契约专页](../integrations/downstream/deepagents-core.md)）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 改 `HarnessAgent.__init__` 装配顺序：同步 `src/octop_harness/agent.py:195` 的中间件列表、`resolve_backend` 调用与 `_init_graph`；任何新增中间件都要在 `src/octop_harness/middleware/__init__.py` 登记。
2. 改 `ChatRequest` 字段：同步 `src/octop_harness/request.py:115` 的 `configurable` 注入、`_restrict_ask_plan_config`（`:187`）、`coerce`（`:89`）以及 `src/octop_harness/config/__init__.py` 的序列化帮助函数。
3. 改注册表语义：同步 `src/octop_harness/manager.py` 的 `_rebuild_agent`（`:126`）、`arebuild_agent`（`:307`）与共享记忆 `hold_shared_memory` 的占用区间。
4. **必跑单测**：`pytest tests/test_agent.py tests/test_manager.py tests/test_request.py tests/test_close_lifecycle.py`，随后 `make all`；单测禁止真实网络（见 [构建与单测映射](../operations/dev-and-test.md)）。
