---
kind: error-dict
scope: error-codes
status: draft
origin: generated
source_paths: [src/octop_harness/backends/storage_errors.py, src/octop_harness/media/http.py, src/octop_harness/media/errors.py, src/octop_harness/acp/models.py, src/octop_harness/backends/cube_sandbox.py, src/octop_harness/middleware/memory.py, src/octop_harness/request.py]
symbols: [ClassifiedStorageError, classify_storage_error, classified_provider_error, MediaGenerationError, ACPErrors, _env_flag, normalize_allowed_tools]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [operations/runbook-and-observability.md, operations/pitfalls-and-adr.md]
---

# 错误码、异常传播与降级标识字典

全量归档本仓真实存在的异常类、`message_key`、分类 `code`、下游错误翻译与 `degraded` 字面量。本仓**没有数字型业务错误码体系**：SDK 层抛 Python 异常，工具层返回 `Error: ` 前缀文本，媒体层用 `code`/`category` 分类，存储层用 `probe_*` 字符串键。

## 1. 异常捕获与协议状态映射规则

| 边界位置（`路径:行号`） | 捕获的内部异常类型 | 映射后的对外结构 | 是否阻断 |
|---|---|---|---|
| `src/octop_harness/agent.py:851`、`:853` | `ValueError("thread_id must not be empty")` / `("messages must not be empty")` | 抛出到 SDK 调用方 | 阻断本次调用 |
| `src/octop_harness/request.py:99`、`:178`、`:222`、`:244` | `TypeError` / `ValueError` | 抛出到 SDK 调用方 | 阻断图输入构造 |
| `src/octop_harness/mcp.py:248`、`:254` | `DEFENSIVE_OP_ERRORS` / `BaseExceptionGroup` | `logger.warning` 后跳过该 server | 不阻断其余工具 |
| `src/octop_harness/media/http.py:65`、`:301` | `httpx` 超时/请求错误/非 2xx | `MediaGenerationError`（含 `code`/`remediation`/`model_instruction`） | 阻断该次生成，模型可见 |
| `src/octop_harness/backends/storage_errors.py:170` | boto3/COS/OSS/OBS/psycopg 异常 | `ClassifiedStorageError(message, message_key, code)` | 由调用方决定是否降级 |
| `src/octop_harness/builtin/tools/web_fetch.py:36` | HTTP 非 2xx / 超大响应 / `httpx` 异常 | `Error: ` 纯文本返回给模型 | 不阻断，模型自行决断 |
| `src/octop_harness/acp/server.py:220` | `ASYNC_DEFENSIVE_OP_ERRORS` | `_report_prompt_error` + `field_meta={"octop.error": True}` | 结束该次 prompt |
| `src/octop_harness/middleware/memory.py:17` | 记忆 IO / RPC 异常 | WARNING 级日志 | **不阻断**（fail-soft） |

## 2. 对外接口与领域层错误全表

| 错误码 / 异常 / 字面量 | 产出位置（`路径:行号`） | 精确触发条件 | 处置动作 |
|---|---|---|---|
| `Unknown backend type {type!r}; expected one of [...]` | `src/octop_harness/backends/__init__.py:148` | spec 的 `type` 不在 13 个 `_BUILTIN_TYPES` | 改用合法 type |
| `Backend spec dict must include a 'type' key` | `src/octop_harness/backends/__init__.py:134` | dict spec 缺 `type` | 补 `type` |
| `Unknown protocol {name!r}. Available: ...` | `src/octop_harness/protocols/__init__.py:38` | `resolve_protocol` 未注册名 | 用 `langgraph`/`openai`/`mcp` |
| `Unknown provider {provider_key!r} in model ref` | `src/octop_harness/llm/factory.py:210` | `<provider>/<model>` 的 provider 未配置 | 补 `ProviderConfig` |
| `Model {ref!r} not found or disabled` | `src/octop_harness/llm/factory.py:213` | 模型未启用 | 设 `ModelConfig.enabled=True` |
| `Unsupported provider protocol: ...` | `src/octop_harness/llm/factory.py:254` | 非三档协议 | 改 `protocol` |
| `OpenAI native_tool_search requires api_mode='responses'` | `src/octop_harness/llm/factory.py:307` | native 工具搜索 + 非 Responses | 改 `api_mode` |
| `allowed_tools must be a list of non-empty tool names or None` | `src/octop_harness/request.py:178`、`:182` | 类型/元素非法 | 传字符串列表或 None |
| `messages list must not be empty` / `unknown role` / `missing required 'role' key` | `src/octop_harness/request.py:222`、`:244`、`:247` | 消息归一化失败 | 用合法 role |
| `Agent '{id}' already exists in the registry.` | `src/octop_harness/registry.py:74` | 重复 `agent_id` | 换 ID |
| `Failed to generate a unique 6-character agent_id` | `src/octop_harness/registry.py:26` | 100 次冲突 | 清理注册表 |
| `workspace_dir must be an absolute path` | `src/octop_harness/init.py:191` | 相对路径播种 | 传绝对路径 |
| `mcp_default_servers references unknown server(s): ...` | `src/octop_harness/mcp.py:50` | 默认 server 未配置 | 补 `mcp_server_configs` |
| `Managed CubeSandbox requires OCTOP_CUBESANDBOX_LOCK_DSN or lock_dsn` | `src/octop_harness/backends/cube_sandbox.py:146` | 托管沙箱缺 DSN | 配锁库 |
| `sdk must be 'cubesandbox' or 'e2b'` / `octop_scope must be 'agent' or 'user'` | `src/octop_harness/backends/cube_sandbox.py:29`、`:85` | 非法枚举 | 用合法值 |
| `invalid postgres identifier: ...` | `src/octop_harness/backends/postgres.py:144` | schema/table 不匹配标识符正则 | 用 `[A-Za-z_][A-Za-z0-9_]*` |
| `invalid postgres connection_string` | `src/octop_harness/backends/postgres.py:89`、`:96`、`:126` | URI 解析失败（不回显密码） | 修 DSN |
| `MediaGenerationConfig.base_url must be an HTTP(S) URL` | `src/octop_harness/config/__init__.py:208` | 非 http(s) | 改 URL |
| `Media generation requires api_key or environment variable ...` | `src/octop_harness/config/__init__.py:132` | 缺媒体凭据 | 配 `api_key_env` |
| `ACPError` 族：`ACPConfigurationError` / `ACPTransportError` / `ACPProtocolError` / `ACPSessionError` | `src/octop_harness/acp/models.py:52`–`:64` | ACP 配置/传输/协议/会话异常 | 按类型排查 runner |
| `Session not found: {acp_session_id}` | `src/octop_harness/acp/service.py:148` | 未知 ACP 会话 | 重新 new_session |
| `Unknown ACP runner: {runner}` | `src/octop_harness/acp/service.py:217` | runner 不在白名单 | 查 `default_acp_runners` |
| `Unsupported ACP extension method: {method}` (`RequestError -32601`) | `src/octop_harness/acp/client.py:164` | 未知扩展方法 | 用已实现方法 |
| `Error: No provider configured.` | `src/octop_harness/cli/commands/chat.py:32` | CLI 一次性提问无 provider | 跑 `config provider add` |
| `Error: permission denied for {operation} on {path}` | `src/octop_harness/middleware/filesystem_guard.py:446` | 路径越界 | 改路径或权限规则 |
| `Error: skill {slug!r} is disabled...` | `src/octop_harness/middleware/skill_filter.py:171` | 访问禁用技能 | 启用技能 |

## 3. 下游错误码 → 本仓错误翻译矩阵（Downstream Error Translation）

| 下游系统 | 下游原始错误 / HTTP | 本仓拦截位置 | 翻译结果 |
|---|---|---|---|
| 对象存储 | `NoSuchBucket` / `NoSuchKey` / `AccessDenied` / `InvalidAccessKeyId` / `SignatureDoesNotMatch` / `NotImplemented` / `RequestTimeout` 等 20 项 | `src/octop_harness/backends/storage_errors.py:24` | `probe_no_such_bucket` / `probe_no_such_key` / `probe_access_denied` / `probe_invalid_credentials` / `probe_signature_mismatch` / `probe_s3_incompatible` / `probe_timeout` |
| 对象存储 | `password authentication failed` / `connection refused` / `database does not exist` | `src/octop_harness/backends/storage_errors.py:92`–`:100` | `probe_invalid_credentials` / `probe_connection_failed` / `probe_database_missing` |
| 媒体三家 | HTTP 401 / `invalid api key` / `1004` / `2049` | `src/octop_harness/media/http.py:200` | `credential_invalid`（`authentication`/`configure_credentials`） |
| 媒体三家 | HTTP 422 / `unsafe` / `moderation` / `1026` | `src/octop_harness/media/http.py:215` | `content_rejected`（`safety`/`adjust_prompt`） |
| 媒体三家 | HTTP 429 / `rate limit` / `1002` | `src/octop_harness/media/http.py:239` | `rate_limited`（`retry_later`） |
| 媒体三家 | HTTP 402 / `insufficient` / `quota` / `1008` | `src/octop_harness/media/http.py:253` | `quota_exhausted`（`check_billing`） |
| 媒体三家 | HTTP 403/404 / `model not found` | `src/octop_harness/media/http.py:265` | `model_access_required` / `model_not_found` |
| 媒体三家 | HTTP >= 500 / `httpx.TimeoutException` / 非 JSON / 下载失败 | `src/octop_harness/media/http.py:279`、`:40`、`:70`、`:137` | `provider_unavailable` / `provider_timeout` / `provider_response_invalid` / `download_failed` |
| Yuanbao SearchPro | `UnauthorizedOperation` / `AuthFailure` / `ResourceNotFound` / `ResourceUnavailable` / `RequestLimitExceeded` | `src/octop_harness/builtin/tools/web_search/yuanbao.py:34`–`:39` | 5 条固定 `Error: ` 文本 |
| DeepSeek Search | HTTP 401 / 402 / 429 | `src/octop_harness/builtin/tools/web_search/deepseek.py:15`–`:22` | 认证失败 / 余额不足 / 限流 |
| You.com | HTTP 401/402/403/429 + `Retry-After` | `src/octop_harness/builtin/tools/web_search/you.py:23`、`:82`–`:90` | `Error: you.com ...` 含免费额度提示 |
| 决策服务 | `invalid response` / 非 2xx | `src/octop_harness/decision/client.py:53`、`:160` | `{}` 或 strict 模式抛错 |

## 4. 后台异步任务失败与优雅降级标识表（`degraded` / `reason` Literals）

| 标识字符串字面量 | 产出位置（`路径:行号`） | 触发条件 | 系统自动兜底行为 |
|---|---|---|---|
| `MemoryMiddleware.end_session(%s) degraded: %s` | `src/octop_harness/middleware/memory.py:655` | 会话结束的记忆维护失败 | 只 WARNING，不抛，不写残缺记忆 |
| `ignoring invalid OCTOP_SUMMARY_FALLBACK_KEEP=%r` | `src/octop_harness/middleware/summarization_limits.py:45` | 环境变量值非法 | 回退默认 `20` |
| `ignoring invalid %s=%r` | `src/octop_harness/middleware/memory.py:155` | `OCTOP_CHECKPOINT_KEEP_*` 非正整数 | 视为未设置 |
| `Failed to load MCP tools from %s` | `src/octop_harness/agent.py:1412` | MCP server 加载异常 | 其余工具照常注册 |
| `Failed to sync built-in skills to %s; agent will continue without them.` | `src/octop_harness/builtin/_sync.py:105` | 技能同步失败 | Agent 无技能继续运行 |
| `Built-in resources language %r not found in %s; falling back to 'en'` | `src/octop_harness/builtin/templates.py:135` | 请求语言资源缺失 | 回退英文资源 |
| `Command timed out after {seconds}s`（`exit_code=124`） | `src/octop_harness/backends/cube_sandbox.py:244` | 沙箱命令超时 | 返回超时响应，不重试 |
| `Error: ...`（工具统一前缀） | `src/octop_harness/builtin/tools/web_fetch.py:36` 等 | 下游不可用 | 模型可见文本，Agent 流不终止 |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/media/errors.py` | `MediaGenerationError:21` | 本页契约表与调用树 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增存储错误码**：必须成对修改 `src/octop_harness/backends/storage_errors.py:24` 的 `_CODE_KEYS`、`:49` 的 `_FRIENDLY`、`:74` 的 `_PHRASE_KEYS` 三张表，并补 `tests/test_storage_errors.py`；只加映射不加文案会返回未本地化的键名。
- **新增媒体错误分类**：同步 `src/octop_harness/media/http.py:190` 的 `classified_provider_error` 分支、`src/octop_harness/media/errors.py:21` 的 `MediaGenerationError` 字段、`src/octop_harness/builtin/tools/media_generation.py:134` 的 `_tool_error_formatter` 与 `tests/test_media_generation.py`；`model_instruction` 必须明确告知模型是否可重试。
- **改工具 `Error: ` 文案**：同步 [联网搜索下游](../integrations/downstream/web-search.md)、[外部客户端下游](../integrations/downstream/external-clients.md)、[CLI 与斜杠命令](api/cli-and-slash.md) 与对应 Mock 断言；文案是模型可见契约，不可随意简写。
- **必跑单测**：`pytest tests/test_storage_errors.py tests/test_media_generation.py tests/test_web_search_tools.py tests/test_acp_models.py tests/test_request.py tests/test_memory_middleware.py`。
- 症状到根因的定位顺序见 [排障 Runbook](../operations/runbook-and-observability.md)，错误对应的源码陷阱见 [高危雷区](../operations/pitfalls-and-adr.md)。
