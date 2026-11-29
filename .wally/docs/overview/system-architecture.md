---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [src/octop_harness/agent.py, src/octop_harness/manager.py, src/octop_harness/backends/__init__.py, src/octop_harness/protocols/__init__.py, src/octop_harness/config/__init__.py, src/octop_harness/middleware/runtime.py]
symbols: [HarnessAgent, HarnessAgentManager, resolve_backend, resolve_protocol, HarnessAgentConfig, runtime_config]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

本仓以**单进程 Python 库**形态运行：宿主进程内 `HarnessAgentManager` 持有注册表与共享 `ChatModelFactory`，每个 `HarnessAgent` 把配置、后端、工具集、中间件与 LangGraph checkpoint 装配成一张 `CompiledStateGraph`（`src/octop_harness/agent.py:138`、`src/octop_harness/manager.py:46`）。分层红线是 L0 I/O 助手 → L1 `BackendWorkspace` 门面 → L2 业务/中间件 → L3 `agent.py` 装配，反向 import 被禁止（`AGENTS.md` §5）。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        Py["Python SDK / 宿主应用"]
        Cli["octop-harness CLI"]
        Acp["ACP stdio 协议"]
        Mcp["MCP / 插件宿主"]
    end
    subgraph app ["编排与转换层"]
        Mgr["HarnessAgentManager 注册表"]
        Cfg["HarnessAgentConfig 冻结配置"]
        Mw["LangGraph 中间件管线"]
    end
    subgraph core ["核心引擎层"]
        Agent["HarnessAgent 图装配"]
        Proto["协议解析与事件流"]
    end
    subgraph infra ["存储与外部下游层"]
        Bws["BackendWorkspace / 本地持久化"]
        Back["后端适配 (S3 / PG / 沙箱)"]
        Llm["ChatModelFactory / 下游封装"]
    end
    Py --> Mgr
    Cli --> Mgr
    Acp --> Mgr
    Mcp --> Mgr
    Mgr --> Agent
    Cfg --> Agent
    Agent --> Mw
    Agent --> Proto
    Mw --> Llm
    Agent --> Bws
    Bws --> Back
    Llm --> Back
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与触发层 | `src/octop_harness/cli/`、`acp/`、`__init__.py`、`protocols/mcp.py` | 命令/协议解析、参数初验、把请求交给 manager | 禁止直接拼底层 SQL 或下游私有字典；CLI 不得复制 manager/config 领域逻辑（`AGENTS.md` §8） |
| 编排与转换层 | `src/octop_harness/manager.py`、`registry.py`、`config/`、`request.py` | 多 Agent 注册、配置序列化、`ChatRequest` 归一化、安全策略应用 | 配置解析不做 I/O（`AGENTS.md` §5 L3 说明） |
| 核心引擎层 | `src/octop_harness/agent.py`、`middleware/`、`protocols/` | 图编译、模型路由、工具执行、事件产出、HITL 中断 | 禁止耦合 UI / HTTP 框架对象；可选 SDK 只在调用时懒加载 |
| 存储与适配层 | `src/octop_harness/backends/`、`llm/`、`media/`、`memory/`、`builtin/tools/` | 参数化 SQL、虚拟 FS、checkpoint、传输底座与下游字典拼装 | 外部地址与凭据一律走配置项，禁止硬编码 `*.woa.com` / 密钥 |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
[宿主] HarnessAgentManager() (src/octop_harness/manager.py:58)
  ├─ [1. config] ChatModelFactory(providers) + SecurityPolicy.defaults() (src/octop_harness/manager.py:73)
  ├─ [2. logging] resolve_log_dir + setup_logging (src/octop_harness/observability/logging.py:57)
  ├─ [3. team] TeamManager(self._registry) + bind_invocation_hooks (src/octop_harness/manager.py:93)
  └─ create_agent(config) (src/octop_harness/manager.py:249)
       ├─ [4. backend] resolve_backend (src/octop_harness/backends/__init__.py:92)
       ├─ [5. workspace] agent.init_workspace() -> _seed_workspace (src/octop_harness/init.py:87)
       ├─ [6. tools] load_mcp_tools + 内置工具 (src/octop_harness/mcp.py:264)
       ├─ [7. graph] deepagents.create_deep_agent(middleware=[...], checkpointer=AsyncSqliteSaver)
       └─ [8. protocol] resolve_protocol(cfg.protocol, graph) (src/octop_harness/protocols/__init__.py:22)
[停机] manager.close()/aclose() (src/octop_harness/manager.py:215)
  ├─ team.close/aclose -> 各 agent.close/aclose -> 共享 factory.close
  └─ aiosqlite 连接与会话 HTTP client 释放 (src/octop_harness/agent.py:2230)
```

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 认证鉴权与租户隔离 | `SecurityPolicy.apply_to_config` (`src/octop_harness/security/models.py:314`) | 展开为 `interrupt_on` / `permissions` / `pii_*` / `tool_guard_*`；默认 deny `/etc/**`、`/**/.env` 等敏感路径（`src/octop_harness/security/models.py:27`） |
| 并发、锁与线程卸载 | `_BG_LOCK` + `_BackgroundExecutor` (`src/octop_harness/middleware/memory.py:93`)；`asyncio.to_thread` (`src/octop_harness/manager.py:284`) | 图编译阻塞事件循环时走 `to_thread`；记忆 IO 走独立小线程池；注册表是单进程内存态，不跨进程共享 |
| 缓存与指纹失效 | `ChatModelFactory._cache` (`src/octop_harness/llm/factory.py:82`)；`clear_provider_cache` (`src/octop_harness/llm/factory.py:224`) | 模型实例按 `provider/model` 缓存；provider 变更时按前缀精确淘汰，含 `max_retries` 隔离变体 |
| 异常到协议状态映射 | `LangGraphProtocol` (`src/octop_harness/protocols/langgraph.py:178`)；`ClassifiedStorageError` (`src/octop_harness/backends/storage_errors.py:117`) | 内部异常映射为 `AgentEventType` 事件或 `Error: ` 文本；存储 SDK 错误归一为 `message_key`（全表见 [错误码字典](../contracts/error-codes.md)） |
| 外部边界与默认降级 | `detect_providers_from_env` (`src/octop_harness/config/env.py:133`)；`_require_psycopg` (`src/octop_harness/backends/postgres.py:148`) | 未装可选 extra 时抛带安装提示的 ImportError；provider 可由环境变量自动推导；`searchfree` 为零配置联网搜索兜底（`src/octop_harness/builtin/tools/web_search/_registry.py:101`） |
| 配置覆盖优先级 | `HarnessAgentConfig.from_dict` (`src/octop_harness/config/__init__.py`) + `load_config` (`src/octop_harness/cli/config/loader.py:13`) | 单次请求 `configurable` > 进程环境变量 > `config.json` 持久化 > 代码默认值（详见 [配置手册](../contracts/configuration.md)） |

分层与组件细节见 [组件技术架构总表](../architecture/index.md)，双向上下游拓扑见 [上下游集成总览](../integrations/index.md)。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/middleware/runtime.py` | `runtime_config:12` | 本页契约表与调用树 |

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `system-architecture` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
