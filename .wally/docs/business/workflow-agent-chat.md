---
kind: workflow
scope: WF-02-WF-03
status: draft
origin: generated
source_paths: [src/octop_harness/manager.py, src/octop_harness/agent.py, src/octop_harness/request.py, src/octop_harness/registry.py, src/octop_harness/middleware/conversation_mode.py, src/octop_harness/protocols/langgraph.py]
symbols: [HarnessAgentManager.create_agent, HarnessAgent.stream, ChatRequest.to_runnable_config, generate_agent_id, parse_conversation_mode, LangGraphProtocol]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/core-entities.md, integrations/downstream/llm-providers.md]
---

# `WF-02 / WF-03` · Agent 创建、流式对话与 HITL 恢复

同步装配 + 异步流式的组合流程：`create_agent` 编译并注册一张可复用图；`stream` / `call` 用同一 `agent_id` 反复驱动该图，`thread_id` 决定 checkpoint 续跑，`resume_hitl` 恢复被审批中断的流。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: HarnessAgentManager.create_agent(config) -> src/octop_harness/manager.py:249 create_agent(cfg)
  ├─ [Step 1: ID] src/octop_harness/manager.py:258 generate_agent_id(occupied=set(registry.agent_ids()))
  │    └-> src/octop_harness/registry.py:20 6 位 [a-z0-9]，100 次冲突耗尽 -> RuntimeError
  ├─ [Step 2: 配置合并] src/octop_harness/manager.py:146 _register_agent()
  │    ├-> src/octop_harness/mcp.py:31 merge_mcp_server_configs(shared, agent)  // agent 覆盖 manager
  │    ├-> src/octop_harness/manager.py:159 _apply_security_policy -> src/octop_harness/security/models.py:314 apply_to_config
  │    └-> src/octop_harness/manager.py:160 HarnessAgent(effective_config, model_factory=..., team_manager=...)
  │         ├-> src/octop_harness/backends/__init__.py:92 resolve_backend(spec, workspace_dir=...)
  │         ├-> src/octop_harness/llm/factory.py:73 ChatModelFactory(providers)  // 可被 manager 共享注入
  │         ├-> src/octop_harness/mcp.py:264 load_mcp_tools(cfg.mcp_server_configs)
  │         └-> src/octop_harness/agent.py:1976 _build_graph -> src/octop_harness/agent.py:2103 deepagents.create_deep_agent(**kwargs)
  ├─ [Step 3: 播种] src/octop_harness/manager.py:167 agent.init_workspace() -> InitResult
  │    └-> [if 写盘] src/octop_harness/manager.py:178 agent._init_graph()  // 模板/技能在图编译时读取，故需重编译
  └─ [Step 4: 注册] src/octop_harness/registry.py:72 AgentRegistry.add(AgentEntry) -> 重复 ID 抛 ValueError

Trigger: manager.stream(agent_id, request) -> src/octop_harness/manager.py:388 stream()
  ├─ [Step 1: 归一化] src/octop_harness/manager.py:358 _prepare_request -> src/octop_harness/request.py:89 ChatRequest.coerce
  ├─ [Step 2: 图输入] src/octop_harness/request.py:115 to_runnable_config() -> {"configurable": {...}}
  │    └─ [guard] src/octop_harness/request.py:187 _restrict_ask_plan_config  // ask/plan 强制清空 skills/MCP
  ├─ [Step 3: 准入] src/octop_harness/agent.py:851 / :853 thread_id 与 messages 非空校验
  ├─ [Step 4: 中间件] middleware/* -> src/octop_harness/llm/factory.py:193 get_chat_model -> 下游 SDK
  ├─ [Step 5: 工具] DeepAgents ToolNode -> 内置/MCP/下游工具
  ├─ [Step 6: 持久化] AsyncSqliteSaver 写 checkpoints.sqlite (src/octop_harness/agent.py:2255)
  ├─ [Step 7: 事件] src/octop_harness/protocols/langgraph.py:178 LangGraphProtocol -> AgentEventType 9 类
  └─ [Step 8: 收尾] src/octop_harness/manager.py:396 aclosing(...) + _flush_langfuse
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| ID 生成 | `generate_agent_id` (`src/octop_harness/registry.py:20`) | `aid not in occupied`；`_AGENT_ID_LENGTH=6`、`_AGENT_ID_MAX_ATTEMPTS=100` | 唯一则返回；耗尽抛 `RuntimeError` | 无写入 |
| 配置反序列化 | `ChatRequest.coerce` (`src/octop_harness/request.py:89`) | 仅接受 `ChatRequest` / `str` / `dict`；`dict` 中 `allowed_tools` 先经 `normalize_allowed_tools` | 其他类型抛 `TypeError` | 无写入 |
| 消息归一化 | `_normalize_messages` (`src/octop_harness/request.py:209`) | 空 list 抛 `ValueError`；`role` 必须命中 `_ROLE_TO_MESSAGE` 6 键；`ToolMessage` 必须带 `tool_call_id` | 非法 role 抛 `ValueError` 并列出合法集合 | 无写入 |
| 模式路由 | `parse_conversation_mode` (`src/octop_harness/middleware/conversation_mode.py:79`) | 只接受 `ask` / `plan` / `craft` | Ask/Plan → `configurable.skills=[]`、`mcp_servers=[]`、pop `mcp_use_default`；工具白名单为 `extra_read_tools` | 收紧 `configurable` |
| 工具白名单 | `to_runnable_config` (`src/octop_harness/request.py:143`) | `allowed` 与 `configured` 均非 None 时取**交集** `[n for n in allowed if n in configured]` | 空 list 禁用全部工具；`None` 继承配置 | 写入 `configurable.allowed_tools` |
| 模型解析 | `ChatModelFactory.resolve_ref` (`src/octop_harness/llm/factory.py:101`) | 空字符串抛 `ValueError`；含 `/` 直接返回；`"auto"` 走 `resolve_for_turn`；否则查 `role_bindings` 或 `default_model` | 找不到角色且无 agent config → `ValueError` | 无写入 |
| 线程校验 | `HarnessAgent` (`src/octop_harness/agent.py:851`、`:853`) | `thread_id must not be empty` / `messages must not be empty` | 抛 `ValueError` | 无写入 |
| 取消 | `HarnessAgentManager.cancel` (`src/octop_harness/manager.py:434`) | `(agent_id, thread_id)` 命中 `_cancel_events` 则 `event.set()` | 流循环下一轮 break；`aclose` 释放 | checkpoint 保留失败任务，不写合成回复 |
| HITL 恢复 | `resume_hitl` (`src/octop_harness/agent.py:686`) | 决策列表与暂停流的 user/工具选择一并复用 | 进程内按 thread 隔离，流结束即释放 | 图从中断点继续 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> Unregistered: create_agent 开始
    Unregistered --> Registered: AgentRegistry.add 成功
    Registered --> Streaming: stream / call 进入
    Streaming --> HITL_Paused: hitl_required 中断
    HITL_Paused --> Streaming: resume_hitl(decisions)
    Streaming --> Registered: 流正常结束
    Streaming --> Cancelled: cancel 置 Event
    Cancelled --> Registered: 释放资源
    Registered --> Rebuilding: 安全策略 / MCP 变更
    Rebuilding --> Registered: hold_shared_memory 下重建
    Registered --> [*]: remove_agent / close
```

- **不可违反的业务不变量**：注册表是单进程内存态（`src/octop_harness/manager.py:47`），跨进程不共享；`hold_shared_memory`（`src/octop_harness/memory/store.py:211`）必须在 remove-then-create 区间内钉住记忆后端，否则重建会换池。Ask/Plan 收紧发生在 `to_runnable_config` 末端（`src/octop_harness/request.py:151`），任何新增 `configurable` 透传都必须复核此处。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 重复 `agent_id` 注册 | `src/octop_harness/registry.py:74` | 抛 `ValueError`，不覆盖已有 `AgentEntry` |
| 并发请求改同一 Agent 配置 | `src/octop_harness/request.py:115` | 每次请求独立构造 `configurable`，不 mutate Agent 配置 |
| MCP 单个 server 不可达 | `src/octop_harness/mcp.py:248` | 只 WARNING 跳过该 server，其余工具照常注册 |
| 模型失败 | `src/octop_harness/middleware/model_retry.py:9` | 按 `model_retry_max_retries=2` 重试后抛出，不写合成 assistant 回复 |
| 同步 `close` 放进工作线程 | `src/octop_harness/manager.py:296` | 禁止；aiosqlite 与工作线程互等会挂起，必须用 `aremove_agent` |
| 重建途中配置变更 | `src/octop_harness/manager.py:126` | `hold_shared_memory` 保留 metadata/tags 与同一 `agent_id` 重建 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改业务规则时必查联动点**：① 入向参数与权限入口 `src/octop_harness/request.py:115`；② 下游字典拼装 `integrations/topology-and-mapping.md` 与 [`llm-providers.md`](../integrations/downstream/llm-providers.md)；③ 状态枚举与事件展示 `src/octop_harness/protocols/langgraph.py:68`；④ 必跑闭环回归 `pytest tests/test_agent.py tests/test_manager.py tests/test_request.py tests/test_cancel_preempt.py tests/test_close_lifecycle.py`，随后 `make all`。
- 实体字段字典见 [核心实体](domain-models/core-entities.md)，接口清单见 [公共与 ACP 接口](../contracts/api/public-and-acp.md)。
