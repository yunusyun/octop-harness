---
kind: api-contract
scope: inbound-api
status: draft
origin: generated
source_paths: [src/octop_harness/__init__.py, src/octop_harness/cli/main.py, src/octop_harness/cli/commands/chat.py, src/octop_harness/cli/commands/agent_cmd.py, src/octop_harness/cli/commands/config_cmd.py, src/octop_harness/cli/commands/skill.py, src/octop_harness/cli/commands/init_cmd.py, src/octop_harness/cli/commands/update.py, src/octop_harness/cli/repl/commands.py, src/octop_harness/slash/handlers.py, src/octop_harness/acp/server.py, src/octop_harness/protocols/__init__.py]
symbols: [__all__, cli, _register_commands, RUNTIME_HANDLERS, HarnessACPAgent, resolve_protocol]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 入向接口契约全集（Inbound API / RPC / MCP / CLI Reference）

> **完整性与拆分规则**：本仓是库，无 HTTP/REST 路由与 gRPC Service；入向面由 4 类构成：① `octop-harness` CLI 子命令与 REPL 斜杠命令；② Python SDK 公共导出与 `HarnessAgent` / `HarnessAgentManager` 方法；③ ACP stdio 协议方法；④ MCP/内置工具（由 LLM 按工具名调用）。接口总数 > 20，故本页保留公共约定 + **全量接口路由总表**，逐接口参数字典拆分到 [`api/cli-and-slash.md`](api/cli-and-slash.md) 与 [`api/public-and-acp.md`](api/public-and-acp.md)，两页合计逐项展开，无省略。

本仓协议形态：进程内 Python 调用 + Click CLI + ACP stdio JSON-RPC + MCP stdio/SSE；统一鉴权由宿主负责，库内无登录态；凭据来自 `ProviderConfig.api_key` / 环境变量，绝不写入日志或回显（`src/octop_harness/config/__init__.py:88`）。

## 1. 公共协议、鉴权与响应包络规范

| 维度 | 精确实现规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| CLI 入口 | `[project.scripts] octop-harness = "octop_harness.cli.main:cli"` | `pyproject.toml:100` |
| 凭据提取 | `ProviderConfig.api_key` 或 `api_key_env` 环境变量；`detect_providers_from_env` 自动推导 | `src/octop_harness/config/__init__.py:477`、`src/octop_harness/config/env.py:133` |
| 单次调用权限 | `ChatRequest.allowed_tools` 与配置权限求交集，Ask/Plan 进一步收紧 | `src/octop_harness/request.py:143`、`:187` |
| 标准成功包络 | `call` 返回 `dict`（含 `messages`）；`stream` 产出带 `type` 的事件字典 | `src/octop_harness/agent.py:595`、`:622`、`src/octop_harness/protocols/langgraph.py:68` |
| 标准错误包络 | 工具层返回 `Error: ` 前缀字符串；媒体层抛带 `code`/`category` 的 `MediaGenerationError`；SDK 层抛 `ValueError`/`RuntimeError` | `src/octop_harness/builtin/tools/web_fetch.py:36`、`src/octop_harness/media/errors.py:21` |
| ACP 包络 | `InitializeResponse` / `NewSessionResponse` / `PromptResponse` + `session_update` 增量帧，`field_meta={"octop.agent": ...}` | `src/octop_harness/acp/server.py:161`、`:178`、`:226` |
| 协议注册 | `_PROTOCOL_REGISTRY` 三个内置键 `langgraph` / `openai` / `mcp` | `src/octop_harness/protocols/__init__.py:43`–`:51` |

---

## 2. 全量入向接口路由总表（Master Inbound Inventory）

### 2.1 CLI 子命令（`octop-harness`，全量 17 行含 3 个合并命令行）

| 分组 | 协议 / 方法 | 精确命令 | 执行模式 | Handler 符号与源码锚点 | 下游落点 |
|---|---|---|---|---|---|
| root | CLI | `octop-harness`（无子命令） | 同步 → 落到 chat | `cli` (`src/octop_harness/cli/main.py:22`) | `ctx.invoke(chat)` (`:28`) |
| root | CLI | `octop-harness --version` | 同步 | `@click.version_option` (`:20`) | `__version__` |
| init | CLI | `octop-harness init` | 同步 | `init` (`src/octop_harness/cli/commands/init_cmd.py:64`) | `init_workspace` |
| chat | CLI | `octop-harness chat` | 异步 REPL | `chat` (`src/octop_harness/cli/commands/chat.py:20`) | `repl.run` |
| chat | CLI | `octop-harness chat -p/--prompt` | 一次性异步 | `_run_one_shot` (`:71`) | `HarnessAgent.call` |
| chat | CLI | `octop-harness chat --model` | 一次性/REPL | `chat` (`:17`) | `ChatRequest.model` |
| chat | CLI | `octop-harness chat --session` | REPL | `chat` (`:18`) | 会话恢复 |
| chat | CLI | `octop-harness chat --agent` | REPL | `chat` (`:19`) | `CliAgentManager` |
| agent | CLI | `octop-harness agent list` | 同步 | `agent_list` (`src/octop_harness/cli/commands/agent_cmd.py:30`) | `mgr.list()` |
| agent | CLI | `octop-harness agent create NAME` | 同步 | `agent_create` (`:62`) | `mgr.create(profile)` |
| agent | CLI | `octop-harness agent remove NAME` | 同步 | `agent_remove` (`:99`) | `mgr.remove(name)` |
| agent | CLI | `octop-harness agent show NAME` | 同步 | `agent_show` (`:116`) | `mgr.resolve(name)` |
| agent | CLI | `octop-harness agent set-default NAME` | 同步 | `agent_set_default` (`:135`) | `mgr.set_default` |
| config | CLI | `octop-harness config list` / `get KEY` / `set KEY VAL` | 同步 | `config_list` / `config_get` / `config_set` (`src/octop_harness/cli/commands/config_cmd.py:24`/`:50`/`:64`) | `config.json` |
| config | CLI | `octop-harness config provider list` / `add` / `remove NAME` | 同步/交互 | `provider_list` / `provider_add` / `provider_remove` (`:100`/`:124`/`:152`) | `config.json` providers |
| skill | CLI | `octop-harness skill list` / `install SRC` / `remove NAME` | 同步 | `skill_list` / `skill_install` / `skill_remove` (`src/octop_harness/cli/commands/skill.py:26`/`:49`/`:70`) | `.octop-harness/skills/` |
| update | CLI | `octop-harness update` | 同步 | `update` (`src/octop_harness/cli/commands/update.py:16`) | 版本检查 |

### 2.2 REPL 本地命令与运行时斜杠命令（共 13 条）

| 分组 | 命令 | 执行模式 | Handler 符号与源码锚点 | 下游落点 |
|---|---|---|---|---|
| REPL | `/help` | 同步文本 | `cmd_help` (`src/octop_harness/cli/repl/commands.py:61`) | 命令表 |
| REPL | `/exit` | 同步退出 | `cmd_exit` (`:93`) | REPL 循环 |
| REPL | `/new` | 同步 | `cmd_new` (`:99`) | 新 thread |
| REPL | `/clear` | 同步 | `cmd_clear` (`:109`) | 清屏 |
| REPL | `/config` | 同步 | `cmd_config` (`:115`) | `load_config` |
| REPL | `/agent` | 同步 | `cmd_agent` (`:228`) | `CliAgentManager` |
| REPL | `/env set\|get\|list\|unset\|reload KEY [VAL]` | 同步 | `cmd_env` (`:274`) | `os.environ` (`:296`/`:309`/`:350`) |
| runtime | `/stop` | 同步 | `handle_stop` (`src/octop_harness/slash/handlers.py:24`) | `cancel_stream` |
| runtime | `/cancel` | 同步（别名） | `RUNTIME_HANDLERS` (`src/octop_harness/slash/handlers.py:106`) | 同上 |
| runtime | `/model [NAME\|reset]` | 同步 | `handle_model` (`:39`) | `get/set/clear_thread_model` |
| runtime | `/models` | 同步（别名） | `RUNTIME_HANDLERS` (`:110`) | 同上 |
| runtime | `/skills [list]` | 同步 | `handle_skills` (`:70`) | `list_skill_summaries` |
| runtime | `/compact` | 异步 | `force_compact_thread` (`src/octop_harness/compaction.py:314`) | 摘要 + offload |

### 2.3 ACP stdio 协议方法（共 6 条）

| 分组 | 方法 | 执行模式 | Handler 符号与源码锚点 | 下游落点 |
|---|---|---|---|---|
| ACP | `initialize` | 同步响应 | `HarnessACPAgent.initialize` (`src/octop_harness/acp/server.py:151`) | `InitializeResponse` |
| ACP | `session/new` | 同步响应 | `new_session` (`:171`) | `_sessions[session_id]` |
| ACP | `session/load` | 同步响应 | `load_session` (`:180`) | `_sessions[session_id]` |
| ACP | `session/prompt` | 异步流式 | `prompt` (`:188`) | `harness.stream` → `session_update` |
| ACP | `session/cancel` | 同步 | `cancel` (`:236`) | `asyncio.Event.set()` |
| ACP | `session/close` | 同步 | `close_session` (`:228`) | 清理会话与取消事件 |

### 2.4 Python SDK 与工具组（逐项展开见分组页）

| 分组 | 数量 | 完整枚举位置 | 权威锚点 |
|---|---|---|---|
| `__all__` 公共导出 | 24 | [`api/public-and-acp.md`](api/public-and-acp.md) 第 2 节逐项表 | `src/octop_harness/__init__.py:61` |
| `HarnessAgent` 公共方法 | 43 | [`api/public-and-acp.md`](api/public-and-acp.md) 第 3 节逐项表 | `src/octop_harness/agent.py:138` |
| `HarnessAgentManager` 公共方法 | 22 | [`api/public-and-acp.md`](api/public-and-acp.md) 第 4 节逐项表 | `src/octop_harness/manager.py:46` |
| `resolve_protocol` / `register_protocol` | 2 | [`api/public-and-acp.md`](api/public-and-acp.md) 第 5 节 | `src/octop_harness/protocols/__init__.py:12`、`:22` |
| 内置 LLM 工具（web_fetch/browser_use/current_time/desktop_screenshot/send_file_to_user/ask_user_question/generate_image/generate_video/env_file/memory/acp_runner/team） | 12 组 | [`api/public-and-acp.md`](api/public-and-acp.md) 第 6 节 | `src/octop_harness/builtin/tools/` |
| 联网搜索工具 | 8 | [`integrations/downstream/web-search.md`](../integrations/downstream/web-search.md) 第 3 节 | `src/octop_harness/builtin/tools/web_search/_registry.py:92` |
| MCP 有状态客户端方法 | 4 | [`integrations/downstream/mcp-servers.md`](../integrations/downstream/mcp-servers.md) 第 3.2 节 | `src/octop_harness/mcp_client.py:13` |

---

## 3. 逐接口入参/出参精确契约（Endpoint Schemas）

> 总数 > 20，逐接口参数字典已按分组拆页；本页保留 3 个代表性端点的完整契约样例，**每一项**均在分组页逐条展开（含入参字典、出参结构与错误分支），逐条列全不做空泛省略。

### `[CLI] octop-harness init` — 初始化 Harness home

- **入口与编排链**：`src/octop_harness/cli/commands/init_cmd.py:64` (`init`) → `src/octop_harness/init.py:142` (`init_workspace`)。
- **入参字典**：`--path`（可选路径）、`--scope`（`global`/`project`，默认 `global`）、`--language`（`en`/`zh`，默认 `en`）、`--overwrite`（flag，默认 `False`）（`src/octop_harness/cli/commands/init_cmd.py:38`–`:63`）。
- **出参结构**：终端文本 + `~/.octop-harness/config.json`；`InitResult` 含 `templates_created/skipped/overwritten`、`skills_synced`、`agents_created/skipped/overwritten`（`src/octop_harness/init.py:43`）。
- **错误分支**：`DEFENSIVE_OP_ERRORS` → `click.Abort()`（`src/octop_harness/cli/commands/init_cmd.py:98`）；相对 `workspace_dir` → `ValueError`（`src/octop_harness/init.py:191`）。

### `[Python] HarnessAgentManager.stream(agent_id, request)` — 流式对话

- **入口与编排链**：`src/octop_harness/manager.py:388` → `_prepare_request` (`:358`) → `HarnessAgent.stream` (`src/octop_harness/agent.py:622`)。
- **入参字典**：`agent_id: str`、`request: ChatRequest`（字段见 [`api/public-and-acp.md`](api/public-and-acp.md)）、`**kwargs`。
- **出参结构**：`AsyncGenerator[dict]`；`type` 取 `AgentEventType` 9 值（`src/octop_harness/protocols/langgraph.py:68`）。
- **错误分支**：`thread_id`/`messages` 空 → `ValueError`（`src/octop_harness/agent.py:851`/`:853`）；模型失败重试后抛出；`cancel` 置 Event 中止流。

### `[ACP] session/prompt` — 外部会话提示

- **入口与编排链**：`src/octop_harness/acp/server.py:188` → `_extract_prompt_text` (`:52`) → `harness.stream` (`:209`) → `_chunk_to_updates` (`:72`)。
- **入参字典**：`prompt`（content blocks，仅取 `text`）、`session_id`（作为 `thread_id`）、`source="acp"`、`agent_id`（可选）（`:201`–`:206`）。
- **出参结构**：`PromptResponse(stop_reason="end_turn")` + 若干 `session_update` 增量帧。
- **错误分支**：空 prompt 直接 `end_turn`（`:193`）；`ASYNC_DEFENSIVE_OP_ERRORS` → `_report_prompt_error` 且 `field_meta={"octop.error": True}`（`:220`、`:242`）。

公共协议与字段映射见 [参数组装映射](../integrations/topology-and-mapping.md)，错误码见 [错误码字典](error-codes.md)。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/cli/commands/chat.py` | `chat:20` | 本页契约表与调用树 |
| `src/octop_harness/cli/commands/agent_cmd.py` | `_get_manager:19` | 本页契约表与调用树 |
| `src/octop_harness/cli/commands/config_cmd.py` | `config:19` | 本页契约表与调用树 |
| `src/octop_harness/cli/commands/skill.py` | `_skills_dir:15` | 本页契约表与调用树 |
| `src/octop_harness/cli/commands/init_cmd.py` | `init:64` | 本页契约表与调用树 |
| `src/octop_harness/cli/commands/update.py` | `update:16` | 本页契约表与调用树 |
| `src/octop_harness/cli/repl/commands.py` | `register:26` | 本页契约表与调用树 |
| `src/octop_harness/slash/handlers.py` | `handle_stop:24` | 本页契约表与调用树 |

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `inbound-api` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
