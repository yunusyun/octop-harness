---
kind: component
scope: module-dep-matrix
status: draft
origin: generated
source_paths: [src/octop_harness/agent.py, src/octop_harness/manager.py, src/octop_harness/mcp.py, src/octop_harness/init.py, src/octop_harness/backends/__init__.py, src/octop_harness/llm/factory.py, src/octop_harness/protocols/__init__.py]
symbols: [HarnessAgent, HarnessAgentManager, merge_mcp_server_configs, _seed_workspace, resolve_backend, ChatModelFactory, _register_builtins]
upstream: [architecture/index.md]
downstream: [operations/pitfalls-and-adr.md]
---

# 仓内模块依赖矩阵与影响面图谱

刻画 `src/octop_harness/` 各包之间的真实 import/调用边、高扇入底座枢纽与为规避循环依赖而采用的函数内延迟导入；单仓工作区，跨仓 `repo_deps` 为空。

## 1. 模块依赖拓扑图

```mermaid
graph LR
    Cli["cli / acp 接入层"] --> Mgr["manager 注册表"]
    Py["Python SDK 宿主"] --> Mgr
    Mgr --> Agent["agent 图装配"]
    Cfg["config 冻结配置"] --> Agent
    Agent --> Mw["middleware 管线"]
    Agent --> Back["backends 适配"]
    Agent --> Proto["protocols 协议"]
    Mw --> Llm["llm 模型工厂"]
    Mw --> Mem["memory / teams 后台"]
    Mem --> Llm
    Back --> Store["外部存储 / 沙箱"]
    Llm --> Vend["外部模型 SDK"]
    Agent --> Bws["BackendWorkspace L1 门面"]
    Bws --> Back
    Init["init / builtin 播种"] --> Bws
    Mgr --> Sec["security 策略"]
    Sec --> Mw
```

## 2. 模块×模块真实调用边明细

| 调用方模块（Caller） | 被调方模块（Callee） | 耦合介质（Import 调用 / 线程队列 / 子进程 / 共享表） | 契约符号 | 证据锚点（`路径:行号`） |
|---|---|---|---|---|
| `manager.py` | `agent.py` | 同步构造 + `asyncio.to_thread` | `HarnessAgent(config, ...)` | `src/octop_harness/manager.py:160` |
| `manager.py` | `registry.py` | 共享内存字典 | `AgentRegistry.add/remove/list` | `src/octop_harness/manager.py:75`、`src/octop_harness/registry.py:72` |
| `manager.py` | `mcp.py` | 同步函数调用 | `merge_mcp_server_configs` | `src/octop_harness/manager.py:157` |
| `manager.py` | `security/models.py` | 同步函数调用 | `SecurityPolicy.apply_to_config` | `src/octop_harness/manager.py:193` |
| `manager.py` | `observability/` | 日志 handler + callbacks | `setup_logging` / `LangfuseTracer` | `src/octop_harness/manager.py:77`、`src/octop_harness/manager.py:83` |
| `agent.py` | `backends/__init__.py` | 同步函数调用 | `resolve_backend` / `spec_supports_execution` | `src/octop_harness/agent.py:23` |
| `agent.py` | `backends/workspace.py` | 组合（L1 门面） | `BackendWorkspace` | `src/octop_harness/agent.py:25` |
| `agent.py` | `llm/factory.py` | 组合 | `ChatModelFactory` | `src/octop_harness/agent.py:36` |
| `agent.py` | `middleware/*` | 图中间件列表装配 | 约 25 个 Middleware 类 | `src/octop_harness/agent.py:46`–`src/octop_harness/agent.py:63` |
| `agent.py` | `protocols/__init__.py` | 运行时动态解析 | `resolve_protocol` | `src/octop_harness/agent.py:64` |
| `agent.py` | `memory/runtime.py` | 组合 + 后台线程 | `MemoryRuntime` | `src/octop_harness/agent.py:39` |
| `agent.py` | `builtin/tools/*` | 工具函数注册 | `load_web_search_tools` 等 | `src/octop_harness/agent.py:26`–`src/octop_harness/agent.py:33` |
| `agent.py` | `init.py` / `builtin/_sync.py` | 播种调用 | `_seed_workspace` → `sync_builtin_skills_to_backend` | `src/octop_harness/init.py:87` |
| `mcp.py` | `runtime_env.py` | 同步函数调用 | `merge_host_stdio_env` | `src/octop_harness/mcp.py:236` |
| `protocols/__init__.py` | `protocols/{langgraph,mcp,openai}.py` | 模块加载时注册 | `_register_builtins` | `src/octop_harness/protocols/__init__.py:43` |
| `llm/factory.py` | `middleware/turn_model.py` | 同步函数调用 | `resolve_turn_model_ref` | `src/octop_harness/llm/factory.py:142` |
| `llm/factory.py` | `config/__init__.py` | 类型与模型目录 | `ProviderConfig.get_model` | `src/octop_harness/llm/factory.py:211` |
| `config/env.py` | `providers/__init__.py` | 延迟导入 + JSON preset | `load_provider_templates` | `src/octop_harness/config/env.py:55` |
| `cli/*` | `cli/agents/manager.py` | 组合 | `CliAgentManager.runtime` | `src/octop_harness/cli/commands/agent_cmd.py:19` |
| `acp/service.py` | `acp/client.py` / 子进程 | stdio 子进程 + env overlay | `overlay_env(..., protect=True)` | `src/octop_harness/acp/service.py:303` |

## 3. 变更爆炸半径与架构审计（Blast-Radius Audit）

- **高扇入核心底座（改签名必须全仓搜索调用点并跑 `make all`）**：
  1. `src/octop_harness/config/__init__.py` 的 `HarnessAgentConfig`（`src/octop_harness/config/__init__.py:568`）：被 agent / manager / CLI / ACP / 中间件 / 记忆共同读取，新增字段需同步 `to_dict` / `from_dict` 与全部 `_xxx_to_jsonable`。
  2. `src/octop_harness/backends/__init__.py` 的 `resolve_backend`（`src/octop_harness/backends/__init__.py:92`）：13 种 `type` 分支的单一分发点，新增后端必须同时改 `_BUILTIN_TYPES` 与 builder。
  3. `src/octop_harness/request.py` 的 `ChatRequest.to_runnable_config`（`src/octop_harness/request.py:115`）：所有调用路径的 `configurable` 唯一构造处，Ask/Plan 收紧在此生效。
  4. `src/octop_harness/backends/workspace.py` 的 `BackendWorkspace`（`src/octop_harness/backends/workspace.py:361`）：L1 内容 I/O 唯一门面，被 init / 技能 / 媒体 / send_file / 记忆文档检查共用。
- **循环依赖与函数内延迟导入（Lazy Import）记录**：
  - `src/octop_harness/init.py:185` 在 `init_workspace` 内导入 `deepagents.backends.FilesystemBackend` 与 `BackendWorkspace`，避免模块加载即拉起可选依赖。
  - `src/octop_harness/manager.py:71` 在 `__init__` 内导入 `ChatModelFactory`；`src/octop_harness/manager.py:478` 在 `add_provider` 内再次导入。
  - `src/octop_harness/protocols/__init__.py:45` 在 `_register_builtins` 内导入三个协议实现，规避协议类反向引用注册表。
  - `src/octop_harness/config/env.py:54` 在 `_load_template_presets` 内导入 `load_provider_templates`；`src/octop_harness/llm/factory.py:168` 在 `get` 内导入 `ModelAccess`。
  - `src/octop_harness/security/models.py:263` 在 `resolve_interrupt_on` 内导入 `filesystem_guard_block_reason`，因为守卫模块本身依赖 `SecurityPolicy` 展开结果。
  - 可选 SDK（boto3 / psycopg / docker / mss / langfuse / acp）一律调用时导入，`pyproject.toml:176` 用 `per-file-ignores` 豁免 `PLC0415`。
- **内嵌子仓 / 跨进程边界约定**：本仓无 `vendor/` 内嵌引擎；`builtin/skills/` 是随包发布的资源树而非子仓。跨进程边界只有 ACP runner 子进程（`src/octop_harness/acp/service.py:33` 的 `_kill_process_tree`）、MCP stdio 子进程与 Docker/Cube/OpenSandbox 远端沙箱，均通过 `runtime_env.py` 的环境白名单隔离。

## 4. 跨仓依赖矩阵（`repo_deps`）

> **单仓模式**：本工作区仅纳管 `octop-harness` 一个仓库，无仓到仓调用边，因此 `repo_deps` 为空数组，不存在笛卡尔积占位边，也无需跨仓环检测。外部下游依赖（deepagents、LLM 厂商、对象存储、Postgres、MCP 服务、Langfuse 等）全部以「本仓出向调用」形式登记于 [上下游集成总览](../integrations/index.md) 与各 `integrations/downstream/` 专页，不得误写成跨仓边。

- **跨仓环检测结论**：不适用（单仓）。仓内依赖边未发现闭环，唯一双向张力是 `config ↔ middleware`（配置读中间件常量、中间件读配置字段），已通过函数内延迟导入与 `TYPE_CHECKING` 类型擦除化解。

联动修改清单与必跑单测见 [高危雷区与历史陷阱](../operations/pitfalls-and-adr.md) 与 [构建与单测映射](../operations/dev-and-test.md)。

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `module-dep-matrix` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
