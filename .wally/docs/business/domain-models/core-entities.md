---
kind: domain-model
scope: core-entities
status: draft
origin: generated
source_paths: [src/octop_harness/config/__init__.py, src/octop_harness/request.py, src/octop_harness/registry.py, src/octop_harness/media/models.py, src/octop_harness/protocols/langgraph.py, src/octop_harness/teams/inbox.py]
symbols: [HarnessAgentConfig, ProviderConfig, ModelConfig, MediaProviderConfig, ChatRequest, AgentEntry, AgentEventType, MediaJob, InboxMessage]
upstream: [business/index.md, business/domain-models/index.md]
downstream: [architecture/index.md, contracts/configuration.md]
---

# 核心实体字段字典（配置 / 请求 / 注册 / 事件 / 媒体任务）

逐字段列出本仓对外可见的 dataclass、StrEnum 与工具 DTO，字段名、类型、默认值与枚举集合全部取自源码定义；未定义字段一律不推测。

## 1. `HarnessAgentConfig` 关键字段（`src/octop_harness/config/__init__.py:568`）

| 字段 | 类型 | 默认值 | 枚举/约束 | 锚点 |
|---|---|---|---|---|
| `name` | `str` | `"octop-harness"` | — | `:576` |
| `workspace_dir` | `str \| Path` | `Path.cwd().absolute()` | 绝对路径 | `:591` |
| `system_files_path` | `str` | `""` | 工作区相对前缀（如 `.octop`） | `:597` |
| `skills_disabled` / `tools_disabled` | `frozenset[str]` | `frozenset()` | 可热更新 | `:600`、`:602` |
| `subagents_auto_load` / `task_tool_last` | `bool` | `True` / `True` | — | `:604`、`:607` |
| `backend` | `Any` | `None` | 13 种 type / dict / 实例 | `:616` |
| `explicit_virtual_paths` | `bool` | `False` | Windows 子树专家用 | `:620` |
| `protocol` | `str` | `"langgraph"` | 注册表键 | `:623` |
| `providers` | `list[ProviderConfig]` | `[]` | 缺 provider 构造 Agent 抛错 | `:626` |
| `default_model` / `multimodal_model` | `str \| None` | `None` | `<provider>/<model>` | `:627`–`:628` |
| `checkpointer` | `Any` | `None` | `None` → SqliteSaver；`False` 禁用 | `:637` |
| `bootstrap_enabled` / `bootstrap_file` / `bootstrap_marker` | `bool` / 路径 | `False` / `None` / `None` | 默认 `BOOTSTRAP.md` / `.bootstrapped` | `:648`–`:650` |
| `log_dir` / `log_agent_id` / `log_level` / `log_max_bytes` / `log_backup_count` | `InitVar` | `None` / `None` / `None` / 10MB / 5 | **接受但不使用**（宿主兼容） | `:654`–`:658` |
| `session_log_enabled` / `session_log_max_bytes` / `session_log_dir` | `bool`/`int`/path | `True` / 常量 / `None` | `None` → `{workspace}/sessions` | `:661`–`:663` |
| `model_retry_enabled` / `_max_retries` / `_initial_delay` / `_max_delay` | `bool`/`int`/`float` | `True` / `2` / `1.0` / `60.0` | 指数退避上限 60s | `:666`–`:669` |
| `pii_enabled` / `pii_strategy` / `pii_surfaces` | `bool`/`Literal`/`tuple` | `True` / `"mask"` / 三面 | `block`/`redact`/`mask`/`hash` | `:675`–`:682` |
| `tool_guard_enabled` / `tool_guard_mode` / `tool_guard_rules_dir` | `bool`/`Literal`/path | `True` / `"block"` / `None` | `block`/`warn`/`require_approval` | `:685`–`:687` |
| `ask_user_enabled` | `bool` | `True` | 无人值守 Agent 应关 | `:694` |
| `team_enabled` / `team_peers` / `peer_invoke_mode` | `bool`/`tuple`/`Literal` | `True` / `None` / `"both"` | `sync`/`async`/`both` | `:701`–`:713` |
| `decision` | `DecisionConfig \| None` | `None` | `None`/禁用则不挂中间件 | `:717` |
| `deferred_tools` / `defer_mcp_tools` | `frozenset[str]`/`bool` | `frozenset()` / `False` | — | `:723`、`:725` |
| `memory_recall_inject_enabled` | `bool` | 配置默认 | 关掉自动召回但保留工具与精确重放 | `README.md:143` |

## 2. `ProviderConfig` / `ModelConfig` / `MediaProviderConfig`

| 实体.字段 | 类型 | 默认值 | 枚举/约束 | 锚点 |
|---|---|---|---|---|
| `ProviderConfig.id` | `str` | **必填** | 路由主键 | `src/octop_harness/config/__init__.py:475` |
| `ProviderConfig.base_url` / `api_key` | `str` | 必填 | 密钥 `repr=False` | `:476`–`:477` |
| `ProviderConfig.protocol` | `ProtocolName` | `"openai"` | `openai`/`anthropic`/`bedrock`（`:49`） | `:479` |
| `ProviderConfig.headers` / `session_header` | `dict`/`str\|None` | `{}`/`None` | 会话头注入专用 client | `:480`、`:483` |
| `ProviderConfig.models` | `list[ModelConfig]` | `[]` | — | `:484` |
| `ModelConfig.id` | `str` | 必填 | 空串抛 `ValueError` | `:360`、`:375` |
| `ModelConfig.input` | `list[InputModality]` | `["text"]` | `text`/`image`/`audio`/`video`（`:50`） | `:363` |
| `ModelConfig.thinking` | `bool \| None` | `None` | `None` 不下发；`True` 显式开 | `:364` |
| `ModelConfig.max_input_tokens` / `context_window` / `max_output_tokens` | `int` | `0` / `0` / `0` | 必须非负；两个窗口字段互相回退 | `:365`–`:367`、`:390`–`:393` |
| `ModelConfig.api_mode` / `api_fallback` | `Literal` | `"chat_completions"` / `"none"` | fallback 仅允许 `responses` + 非 native_tool_search | `:368`–`:369`、`:386`–`:389` |
| `MediaProviderConfig.id` | `str` | 必填 | 路由键 | `:86`、`:101` |
| `MediaProviderConfig.provider` | `MediaProviderName` | `"volcengine"` | `volcengine`/`dashscope`/`minimax`（`:51`） | `:87` |
| `MediaProviderConfig.api_key` / `api_key_env` | `str` | `""` / `""` | `api_key` 带 `repr=False` | `:88`–`:89` |
| `MediaProviderConfig.request_timeout_seconds` / `video_poll_interval_seconds` / `video_timeout_seconds` | `float` | `120.0` / `5.0` / `600.0` | 必须为正 | `:96`–`:98`、`:119`–`:124` |

## 3. `ChatRequest` / `AgentEntry` / 事件与任务枚举

| 实体.字段 / 枚举 | 类型 | 默认值 | 约束 | 锚点 |
|---|---|---|---|---|
| `ChatRequest.messages` | `str \| list[dict] \| list[BaseMessage]` | 必填 | 空 list 抛 `ValueError` | `src/octop_harness/request.py:59`、`:222` |
| `ChatRequest.thread_id` | `str \| None` | `uuid4().hex` | `_auto_thread_id` 标记自动生成 | `src/octop_harness/request.py:60`、`:79`–`:82` |
| `ChatRequest.user` / `source` / `model` / `agent_id` | `str \| None` | `None` | 注入 `configurable` | `:61`–`:68` |
| `ChatRequest.mcp_servers` / `skills` | `list[str] \| None` | `None` | `None` 不写；`[]` 禁用 | `:64`、`:66` |
| `ChatRequest.mcp_use_default` | `bool` | `False` | Ask/Plan 时移除 | `:65`、`:196` |
| `ChatRequest.conversation_mode` | `str \| None` | `None` | `ask`/`plan`/`craft` | `:67`、`:140` |
| `ChatRequest.allowed_tools` / `callbacks` / `metadata` / `configurable` | `list`/`dict` | `None` | 去空去重、求交集 | `:69`–`:73` |
| `ChatRequest.recursion_limit` | `int \| None` | `None` | 覆盖 LangGraph 递归上限 | `:72` |
| `AgentEntry.agent_id` / `agent` / `config` / `metadata` / `tags` / `created_at` | `str`/对象/`dict`/`list`/`datetime` | 必填 | `created_at=datetime.now(tz=UTC)` | `src/octop_harness/registry.py:30`–`:48`、`src/octop_harness/manager.py:181` |
| `AgentEventType` | `StrEnum` | — | 9 值：`token`/`reasoning`/`tool_call_chunk`/`tool_result`/`state_update`/`state_snapshot`/`custom`/`hitl_required`/`usage` | `src/octop_harness/protocols/langgraph.py:68` |
| `MediaJob` / `MediaSubmission` / `ProviderTask` | dataclass | — | `MediaSubmission` 的 `artifacts` 与 `task` 互斥且必须有其一 | `src/octop_harness/media/models.py:138`、`:76`、`:66`、`:84` |
| `InboxMessage` / `PeerResult` | dataclass | — | `max_concurrency` 至少 1 | `src/octop_harness/teams/inbox.py:37`、`:55`、`:80` |

## 4. 字段增删改共变清单（Schema Change Playbook）

- `HarnessAgentConfig` 是 frozen dataclass：新增字段必须同步 `to_dict` / `from_dict`（`src/octop_harness/config/__init__.py:1298` 起）、`_path_dirs_to_jsonable`（`:1438`）、`_subagents_to_jsonable`（`:1456`）、`_acp_runners_to_jsonable`（`:1494`）、`_web_search_tools_to_jsonable`（`:1508`）等帮助函数，漏改会在 `replace()` 或配置序列化时丢字段。
- `ProviderConfig.id` 无默认值且是首个位置参数：手写 `ProviderConfig(base_url=..., api_key=...)` 必须补 `id=`；旧 dict 格式由 `from_dict` 兼容（`AGENTS.md` §8）。
- 新增 `ChatRequest` 字段：同步 `coerce`（`src/octop_harness/request.py:89`）、`to_runnable_config`（`:115`）、`_restrict_ask_plan_config`（`:187`）与 [入向接口参考](../../contracts/api-reference.md)。
- 新增 `AgentEventType` 值：同步 [ACP 服务](../../architecture/acp-server.md) 的 `_chunk_to_updates` 分支与 CLI `StreamEventHandler`，否则新事件在终端被静默丢弃。
- 必跑单测：`pytest tests/test_config/ tests/test_request.py tests/test_registry.py tests/test_protocols/test_langgraph.py tests/test_media_generation.py`；字段语义与术语对照见 [术语表](../../overview/glossary.md)。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/config/__init__.py` | `MediaProviderConfig:78` | 本页契约表与调用树 |
| `src/octop_harness/request.py` | `ChatRequest:28` | 本页契约表与调用树 |
| `src/octop_harness/registry.py` | `generate_agent_id:20` | 本页契约表与调用树 |
| `src/octop_harness/media/models.py` | `ImageGenerationRequest:15` | 本页契约表与调用树 |
| `src/octop_harness/protocols/langgraph.py` | `_parse_durability:27` | 本页契约表与调用树 |
| `src/octop_harness/teams/inbox.py` | `InboxMessage:37` | 本页契约表与调用树 |

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `core-entities` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
