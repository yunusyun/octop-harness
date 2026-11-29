---
kind: workflow
scope: business-index
status: draft
origin: generated
source_paths: [src/octop_harness/agent.py, src/octop_harness/manager.py, src/octop_harness/init.py, src/octop_harness/middleware/memory.py, src/octop_harness/acp/server.py, .github/workflows/release.yml]
symbols: [HarnessAgentManager.create_agent, HarnessAgent.stream, init_workspace, MemoryMiddleware, HarnessACPAgent.prompt]
upstream: [INDEX.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, contracts/api-reference.md]
---

# 业务能力与核心流程总清单

全量归档本库 6 条对外业务用例与后台自动化闭环流程（`WF-*`），建立「业务场景 ↔ 触发入口 ↔ 下游扇出 ↔ 数据模型」的结构化索引；本仓是库，流程触发者是宿主/CLI/ACP 而非定时器。

## 1. 全量业务流程路由总表（Complete Workflow Inventory）

| 流程 ID | 业务域 | 流程名称 | 触发入口（`路径:行号`） | 串联模块与外部下游链 | 变更的核心实体/状态 | 专页路径 |
|---|---|---|---|---|---|---|
| `WF-01` | `DOM-04` | 工作区初始化与资源播种 | `octop-harness init` (`src/octop_harness/cli/commands/init_cmd.py:64`) | `init_workspace` → `BackendWorkspace` → `sync_builtin_skills_to_backend` → `config.json` | 模板/技能从无到已创建，或跳过 | [`workflow-workspace-init.md`](workflow-workspace-init.md) |
| `WF-02` | `DOM-01` | Agent 创建与图装配 | `HarnessAgentManager.create_agent` (`src/octop_harness/manager.py:249`) | `generate_agent_id` → `merge_mcp_server_configs` → `SecurityPolicy.apply_to_config` → `resolve_backend` → `create_deep_agent` | `AgentEntry` 注册 / 移除 / 重建 | [`workflow-agent-chat.md`](workflow-agent-chat.md) |
| `WF-03` | `DOM-02` | 单次对话 / 流式生成 / HITL 恢复 | `call` (`src/octop_harness/agent.py:595`)、`stream` (`:622`)、`resume_hitl` (`:686`) | `ChatRequest` → 中间件 → `ChatModelFactory` → 工具/下游 → checkpointer → `LangGraphProtocol` | `thread_id` 检查点续跑、`hitl_required` 中断 | [`workflow-agent-chat.md`](workflow-agent-chat.md) |
| `WF-04` | `DOM-03` | 记忆捕获、蒸馏与召回 | `MemoryMiddleware.after_model` (`src/octop_harness/middleware/memory.py:336`) | `capture_turn` → 后台线程池 → 辅助模型蒸馏 → `memory_search/get` → 召回快照 | L0 → L2/L3；`idle/queued/pruning/compacting/done` | [`workflow-memory-distillation.md`](workflow-memory-distillation.md) |
| `WF-05` | `DOM-02` | ACP 外部会话驱动 | `HarnessACPAgent.prompt` (`src/octop_harness/acp/server.py:188`) | ACP 协议解析 → `manager.stream` → `_chunk_to_updates` → `session_update` | ACP session 新建/加载/关闭 | [`../contracts/api/public-and-acp.md`](../contracts/api/public-and-acp.md) |
| `WF-06` | `DOM-01` | 打包与 PyPI 发布 | `.github/workflows/release.yml:8` 的 `v*` tag | `make test` → `make build` → `pypa/gh-action-pypi-publish` → GitHub Release → sync develop | 源码 → wheel/sdist → 已发布 tag | [`../operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md) |

## 2. 业务域 ↔ 接口组 ↔ 错误码 ↔ 配置键交叉速查

| 业务域 | 入向接口前缀 | 调用的外部下游封装 | 专属错误/降级标识 | 核心控制配置键 |
|---|---|---|---|---|
| `DOM-01` 装配 | `HarnessAgentManager.*` / `octop-harness agent *`（见 [`api-reference.md`](../contracts/api-reference.md)） | [`deepagents-core`](../integrations/downstream/deepagents-core.md) | `Unknown provider` / `Unknown backend type` / `invalid postgres identifier`（见 [`error-codes.md`](../contracts/error-codes.md)） | `providers`、`backend`、`workspace_dir`（见 [`configuration.md`](../contracts/configuration.md)） |
| `DOM-02` 对话 | `call` / `stream` / `stream_events` / `resume_hitl` / ACP `prompt` / CLI `chat` | [`llm-providers`](../integrations/downstream/llm-providers.md)、[`web-search`](../integrations/downstream/web-search.md)、[`mcp-servers`](../integrations/downstream/mcp-servers.md) | `Error: ...` 工具错误串、`hitl_required`、`credential_invalid` | `default_model`、`allowed_tools`、`conversation_mode`、`peer_invoke_mode` |
| `DOM-03` 记忆 | `aget_history` / `aappend_messages` / `acompact_conversation` / `end_session` | [`external-clients`](../integrations/downstream/external-clients.md)（辅助模型）、octop-memory | `MemoryMiddleware.end_session degraded`（`src/octop_harness/middleware/memory.py:655`） | `OCTOP_CHECKPOINT_RETENTION`、`OCTOP_CHECKPOINT_BACKUP_BEFORE_PRUNE`、`memory_*` 系列 |
| `DOM-04` 工作区 | `octop-harness init` / `init_workspace` / `HarnessAgent.init_workspace` | [`object-storage`](../integrations/downstream/object-storage.md)、[`postgres`](../integrations/downstream/postgres.md) | `workspace_dir must be an absolute path`（`src/octop_harness/init.py:191`） | `language`、`overwrite`、`system_files_path` |
| `DOM-01` 发布 | `v*` tag / `workflow_dispatch` | PyPI / GitHub Release | 发版 job 失败即不 publish | `PYPI_API_TOKEN`（`.github/workflows/release.yml:69`）、`PYPI_REPO`（`Makefile:19`） |

## 3. 流程与数据模型交叉引用

- `WF-01/02` 写 `HarnessAgentConfig` / `ProviderConfig` / `ModelConfig` / `AgentEntry`，字段字典见 [核心实体](domain-models/core-entities.md)。
- `WF-03` 读写 `ChatRequest`、`RunnableConfig.configurable`、checkpoint 行，见 [领域模型总览](domain-models/index.md)。
- `WF-04` 写 `memory.sqlite`、`checkpoints.sqlite`、每日 JSONL 与 `RecallCandidate` 快照，Writer/Reader 归属见 [领域模型总览](domain-models/index.md)。
- 完整入向接口与逐接口参数字典见 [入向接口参考](../contracts/api-reference.md)；业务红线与触发角色见 [业务架构全景](../overview/business-architecture.md)。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/init.py` | `InitResult:43` | 本页契约表与调用树 |

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `business-index` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
