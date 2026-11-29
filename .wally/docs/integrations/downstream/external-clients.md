---
kind: downstream-contract
scope: external-clients
status: draft
origin: generated
source_paths: [src/octop_harness/observability/langfuse.py, src/octop_harness/builtin/tools/web_fetch.py, src/octop_harness/builtin/tools/browser_use.py, src/octop_harness/builtin/tools/desktop_screenshot.py, src/octop_harness/builtin/tools/acp_runner.py, src/octop_harness/builtin/tools/ask_user.py, src/octop_harness/builtin/tools/current_time.py, src/octop_harness/builtin/tools/env_file.py]
symbols: [LangfuseTracer, LangfuseConfig, web_fetch, browser_use, desktop_screenshot, build_acp_runner_tool, ask_user_question, CurrentTimeTool, build_env_file_tools]
upstream: [integrations/index.md, contracts/api-reference.md]
downstream: []
---

# 下游出向接口契约：可观测 / 浏览器 / 抓取 / 桌面 / ACP runner 等外部客户端

本页汇总不构成「大下游系统」但确有出向 HTTP / SDK 调用的 8 类客户端：Langfuse 追踪、网页抓取、浏览器自动化、桌面截图、ACP runner、ask_user、当前时间、env_file。它们的共同特点是**失败返回 `Error: ` 文本或 fail-soft**，不终止 Agent 流。

## 1. 封装定位与连接契约总表

| 客户端 | 业务封装文件 | 底层传输 / SDK | 端点 / 依赖 | 成功判定 | 锚点 |
|---|---|---|---|---|---|
| Langfuse 追踪 | `observability/langfuse.py` | `langfuse.Langfuse` + `CallbackHandler` | `host`、`public_key`、`secret_key` | `LangfuseConfig.configured` 三者均非空 | `src/octop_harness/observability/langfuse.py:17`、`:26` |
| 网页抓取 | `builtin/tools/web_fetch.py` | `httpx` + `validate_agent_fetch_url` | 任意 http/https URL | 2xx 且 body ≤ `_MAX_BYTES` | `src/octop_harness/builtin/tools/web_fetch.py:18`、`:50` |
| 浏览器自动化 | `builtin/tools/browser_use.py` | `octop-browser` SDK | 可选 `[desktop]` 之外的核心依赖 | 返回结构化 dict | `src/octop_harness/builtin/tools/browser_use.py:414` |
| 桌面截图 | `builtin/tools/desktop_screenshot.py` | `mss` / ImageMagick / macOS `screencapture` | `DISPLAY` 环境变量 | 产出 PNG 并落到工作区 | `src/octop_harness/builtin/tools/desktop_screenshot.py:288`、`:114` |
| ACP runner | `builtin/tools/acp_runner.py` | `ACPService` stdio 子进程 | `default_acp_runners` 白名单 | action 合法且 runner 可用 | `src/octop_harness/builtin/tools/acp_runner.py:25`、`:167` |
| 人工问答 | `builtin/tools/ask_user.py` | 图内 HITL interrupt | `ask_user_enabled` | `respond` 决策返回 | `src/octop_harness/builtin/tools/ask_user.py:99` |
| 当前时间 | `builtin/tools/current_time.py` | `zoneinfo` | IANA 时区名 | 返回格式化时间串 | `src/octop_harness/builtin/tools/current_time.py:60` |
| env_file 工具 | `builtin/tools/env_file.py` | `BackendWorkspace` | 工作区 `.env` | 解析/序列化成功 | `src/octop_harness/builtin/tools/env_file.py:65` |

## 2. 本仓上游调用方反查表

| 本仓封装点 | 上游调用模块与函数 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `LangfuseTracer.enrich_request` | `HarnessAgentManager._enrich_request` | `WF-03` 对话 | `src/octop_harness/manager.py:355` |
| `LangfuseTracer.callbacks` | `HarnessAgentManager._register_agent` → `set_langfuse_callbacks` | `WF-02` 装配 | `src/octop_harness/manager.py:180` |
| `web_fetch` / `browser_use` | `HarnessAgent` 内置工具注册 | `WF-03` 工具执行 | `src/octop_harness/agent.py:26` |
| `build_desktop_screenshot_tool` / `build_env_file_tools` / `build_acp_runner_tool` | `HarnessAgent` 工具装配 | `WF-03` 工具执行 | `src/octop_harness/agent.py:29`–`:30` |
| `ask_user_question` | `HarnessAgent` 工具装配（受 `ask_user_enabled` 控制） | HITL 协作 | `src/octop_harness/agent.py:27` |

## 3. 逐客户端请求字典与响应解包契约（Full Dict Schemas）

### 3.1 Langfuse（`src/octop_harness/observability/langfuse.py:30-105`）

| 字典键 | 类型 | 必填 | 默认值 | 值来源与转换逻辑 | 锚点 |
|---|---|---|---|---|---|
| `enabled` / `public_key` / `host` / `secret_key` | `bool`/`str` | `configured` 时四者有效 | `False` / `""` | `configured` = `enabled and public_key.strip() and host.strip() and secret_key.strip()` | `:17`–`:27` |
| `langfuse_user_id` | `str` | 注入 | — | `str(request.user or "")` | `:68` |
| `langfuse_session_id` | `str` | 注入 | — | `str(request.thread_id or "")` | `:69` |
| `agent_id` | `str` | 注入 | — | `str(request.agent_id or "")` | `:70` |
| `source` | `str` | 注入 | `"unknown"` | `str(request.source or "unknown")` | `:71` |
| `Langfuse(...)` 连接 kwargs | `dict` | 是 | — | `secret_key`、`public_key`、`host.rstrip("/")` | `:99`–`:103` |
| `CallbackHandler(public_key=...)` | — | 是 | — | 仅 `public_key` | `:58` |
| 指纹 | `str` | 内部 | — | `f"{public_key}:{host}:{secret_key}"`，变化时 `_shutdown_client` 重建 | `:86`–`:89`、`:39`–`:47` |

### 3.2 网页抓取（`builtin/tools/web_fetch.py`）

| 字典/条件 | 精确规则 | 锚点 |
|---|---|---|
| URL 校验 | `validate_agent_fetch_url` 要求 http/https 且 IP 非保留地址（`src/octop_harness/security/ssrf.py:42`） | `src/octop_harness/builtin/tools/web_fetch.py:69` |
| 响应体上限 | `_MAX_BYTES` 超限返回 `"Error: web_fetch response is {len} bytes, exceeding the {cap}-byte cap."` | `:42` |
| 非 2xx | `"Error: HTTP {status_code} {reason_phrase} for {url}"` | `:38` |
| 异常 | `"Error: {exc}"` / `"Error: {type(exc).__name__}: {exc}"` | `:76`、`:82` |

### 3.3 浏览器自动化（`builtin/tools/browser_use.py`）

| 工具参数 / 校验 | 精确规则 | 锚点 |
|---|---|---|
| `navigate` | 必须给完整 `url` | `:381` |
| `click` | 需 `ref`（来自 dom_tree）或 `selector` | `:383` |
| `type` | 需 `text` | `:385` |
| `eval_js` | 需 `expression` | `:387` |
| 其他 action | 需 `tab_id`（来自 list_tabs） | `:389` |
| `profile` | 1–64 位字母/数字/`_`/`-` | `:402` |
| 截图路径 | 不得含 `..` | `:409` |
| 缺依赖 | `"Error: browser_use requires the 'octop-browser' package. "` | `:88` |

### 3.4 桌面截图、ACP runner、ask_user、时间、env_file

| 客户端 | 请求/参数字典 | 返回 / 错误 | 锚点 |
|---|---|---|---|
| 桌面截图 | `DISPLAY`（Linux 虚拟显示判定）；`_run_capture` 选择 mss / ImageMagick / screencapture | 失败 `"Error: {exc}"`；`screencapture timed out` | `src/octop_harness/builtin/tools/desktop_screenshot.py:114`、`:268`、`:338` |
| ACP runner `action` | 只能是 `list` / `status` / `start` / `message` / `respond` / `close`；`runner` 与 `message` 非空；`max_runtime` 必须为正数 | `"Error: action must be one of: ..."`、`"Error: runner is empty."`、`"Error: max_runtime must be greater than 0."` | `src/octop_harness/builtin/tools/acp_runner.py:145`、`:147`、`:150`、`:161`–`:163` |
| ACP runner 可用性 | `_enabled_runners` 按配置过滤；未配置/禁用/不可用各有独立错误串 | `"Error: runner '{name}' is not configured."` 等 | `src/octop_harness/builtin/tools/acp_runner.py:167`、`:197`、`:199`、`:233` |
| ask_user | `AskOption` / `AskQuestion` / `AskUserQuestionArgs`（`src/octop_harness/builtin/tools/ask_user.py:38`、`:54`、`:87`） | `respond`-only HITL 决策 | `src/octop_harness/builtin/tools/ask_user.py:99` |
| 当前时间 | IANA 时区名；`Unknown timezone` 返回 `Error: ` 文本不抛异常 | 格式化时间串 | `src/octop_harness/builtin/tools/current_time.py:84`、`:90` |
| env_file | `_parse_env_line` / `_serialize_env`；`_sanitize_env_file` 过滤非法行 | `_ok` / `_err` 结构 | `src/octop_harness/builtin/tools/env_file.py:22`、`:45`、`:60` |

## 4. 错误翻译与 fail-soft 边界

| 客户端 | 失败处理 | 锚点 |
|---|---|---|
| Langfuse | `flush()`/`_shutdown_client()` 用 `contextlib.suppress(Exception)` 静默，追踪失败绝不影响主对话 | `src/octop_harness/observability/langfuse.py:79`、`:108` |
| `web_fetch` / `browser_use` / 截图 | 返回 `Error: ` 文本，模型可见并自行决断 | `src/octop_harness/builtin/tools/web_fetch.py:36`、`src/octop_harness/builtin/tools/browser_use.py:96` |
| ACP runner | 子进程异常转 `Error: {exc}` | `src/octop_harness/builtin/tools/acp_runner.py:79` |
| 记忆/日志 | `fail-soft`：IO 错误只 WARNING | `src/octop_harness/middleware/memory.py:17` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **改 Langfuse metadata 键**：同步 `src/octop_harness/observability/langfuse.py:66` 的 4 个键、`tests/test_observability/test_langfuse.py` 与宿主追踪看板字段；`_fingerprint_for` 变化会重建 client，新增凭据字段必须纳入指纹否则热更新不生效。
- **新增内置工具**：在 `builtin/tools/` 写构建函数 → 在 `src/octop_harness/agent.py:26`–`:33` 注册 → 需要延迟加载时加入 `deferred_tools`；工具返回统一用 `Error: ` 文本而非抛异常（除非属于媒体生成错误分类体系）。
- **特殊协议陷阱**：`web_fetch` 必须先过 SSRF 校验，禁止直接 `httpx.get(user_url)`；`DISPLAY` 为空时 Linux 截图走虚拟显示判定；ACP runner 的 `respond` 必须回传精确 option id（与 [MCP/ACP 契约](mcp-servers.md) 一致）；`env_file` 工具写的是**工作区 `.env`**，凭据不得回显或写日志。
- **必跑单测**：`pytest tests/test_observability/test_langfuse.py tests/test_ssrf_web_fetch.py tests/test_browser_use.py tests/test_builtin_tools.py tests/test_ask_user_tool.py tests/test_current_time.py`；全量 `make all`。
- 错误文本全表见 [错误码字典](../../contracts/error-codes.md)，配置项见 [配置手册](../../contracts/configuration.md)。
