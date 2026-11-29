---
kind: api-contract
scope: public-and-acp
status: draft
origin: generated
source_paths: [src/octop_harness/__init__.py, src/octop_harness/agent.py, src/octop_harness/manager.py, src/octop_harness/request.py, src/octop_harness/acp/server.py, src/octop_harness/protocols/__init__.py, src/octop_harness/mcp_client.py, src/octop_harness/builtin/tools/ask_user.py]
symbols: [__all__, _LAZY_EXPORTS, HarnessAgent, HarnessAgentManager, ChatRequest, HarnessACPAgent, resolve_protocol, ManagedMCPClient, AskUserQuestionArgs]
upstream: [contracts/api-reference.md, architecture/agent-runtime.md]
downstream: [contracts/error-codes.md, integrations/downstream/mcp-servers.md]
---

# Python SDK 公共接口与 ACP 协议逐项契约

展开 [入向接口总表](../api-reference.md) 第 2.3 / 2.4 节：24 个 `__all__` 导出、`HarnessAgent` 43 个公共方法、`HarnessAgentManager` 22 个公共方法、协议注册函数、6 个 ACP 方法与内置工具清单。

## 1. 公共协议约定

| 维度 | 规则 | 锚点 |
|---|---|---|
| 懒加载 | `__getattr__` 查 `_LAZY_EXPORTS` 表，未命中抛 `AttributeError` | `src/octop_harness/__init__.py:32`、`:53` |
| 构造 | `HarnessAgentConfig` 为 frozen dataclass，字段变更需 `dataclasses.replace` | `src/octop_harness/config/__init__.py:568` |
| 调用归一 | `ChatRequest.coerce` 接受 `ChatRequest` / `str` / `dict` | `src/octop_harness/request.py:89` |
| 生命周期 | `close()` / `aclose()` 或 `with` / `async with` | `src/octop_harness/agent.py:1187`、`:1216` |

## 2. `__all__` 24 个公共导出（`src/octop_harness/__init__.py:61-85`）

| 序号 | 导出符号 | 实际来源模块 | 类别 | 锚点 |
|---|---|---|---|---|
| 1 | `AgentEntry` | `octop_harness.manager` | 注册表记录 | `src/octop_harness/__init__.py:34` |
| 2 | `AgentEventType` | `protocols.langgraph` | 事件枚举 | `:48` |
| 3 | `ChatProtocol` | `octop_harness.protocols` | 协议基类 | `:45` |
| 4 | `ChatRequest` | `octop_harness.request` | 请求对象 | `:16` |
| 5 | `HarnessAgent` | `octop_harness.agent` | 图门面 | `:38` |
| 6 | `HarnessAgentConfig` | `octop_harness.config` | 配置 | `:10` |
| 7 | `HarnessAgentManager` | `octop_harness.manager` | 注册表宿主 | `:35` |
| 8 | `InitResult` | `octop_harness.init` | 播种结果 | `:39` |
| 9 | `ManagedMCPClient` | `octop_harness.mcp_client` | 有状态 MCP | `:33` |
| 10 | `MediaGenerationConfig` | `octop_harness.config` | 媒体配置 | `:11` |
| 11 | `MediaProviderConfig` | `octop_harness.config` | 媒体 provider | `:12` |
| 12 | `ModelConfig` | `octop_harness.config` | 模型配置 | `:13` |
| 13 | `ModelPreset` | `octop_harness.providers` | preset 模型 | `:36` |
| 14 | `ProviderConfig` | `octop_harness.config` | provider 配置 | `:14` |
| 15 | `ProviderPreset` | `octop_harness.providers` | preset provider | `:37` |
| 16 | `SecurityPolicy` | `security.models` | 安全策略 | `:49` |
| 17 | `__version__` | `_version` | 包版本 | `:8` |
| 18 | `current_log_file` | `observability.logging` | 日志 | `:41` |
| 19 | `default_log_dir` | `observability.logging` | 日志 | `:42` |
| 20 | `init_workspace` | `octop_harness.init` | 播种函数 | `:40` |
| 21 | `register_protocol` | `octop_harness.protocols` | 注册 | `:46` |
| 22 | `resolve_protocol` | `octop_harness.protocols` | 解析 | `:47` |
| 23 | `setup_logging` | `observability.logging` | 日志 | `:43` |
| 24 | `teardown_logging` | `observability.logging` | 日志 | `:44` |

> 上表 24 行即 `__all__` 数组全部元素（`src/octop_harness/__init__.py:61`–`:85`），其中 17 项经 `_LAZY_EXPORTS`（`:32`–`:50`）按模块名延迟导入，`ChatRequest` / 配置类 / `__version__` 等 7 项为模块顶层直接导入。

## 3. `HarnessAgent` 43 个公共方法（`src/octop_harness/agent.py:138`）

| 分类 | 方法（定义行号） | 关键入参 / 出参 |
|---|---|---|
| 属性 | `config:267`、`agent_id:271`、`graph:276`、`backend:281`、`workspace:286`、`memory:291`、`memory_maintenance_status:295`、`checkpointer:378`、`protocol:397`、`model_factory:402`、`is_bootstrapped:411` | 只读 property |
| 文件变更 | `pop_file_changes:302`、`discard_file_changes:324`、`discard_all_file_changes:339` | 返回/清空捕获的文件变更 |
| MCP 热更新 | `append_mcp_tools:420`、`replace_mcp_tools:432`、`inject_mcp_tools:438` | 工具列表注入 |
| 初始化 | `init_workspace:442`、`get_protocol:468`、`set_skills_disabled:477`、`set_tools_disabled:489`、`reload_subagents:500`、`list_skill_summaries:504`、`list_subagent_summaries:514` | `InitResult`、摘要列表 |
| 取消与模型 | `cancel:525`、`get_thread_model:530`、`set_thread_model:533`、`clear_thread_model:536` | `thread_id` / `model` |
| 核心调用 | `call:595`、`stream:622`、`resume_hitl:686`、`stream_events:729` | `ChatRequest` → `dict` / 事件流 |
| 历史与状态 | `aget_history:754`、`aappend_messages:833`、`adelete_thread:873`、`aget_context_usage:919`、`acompact_conversation:957`、`end_session:1112` | `thread_id`、`limit`、`before` |
| 资源 | `close:1187`、`aclose:1216`、`set_langfuse_callbacks:1520`、`checkpoint_activity:386` | 生命周期与活动租约 |

## 4. `HarnessAgentManager` 22 个公共方法（`src/octop_harness/manager.py:46`）

| 分类 | 方法（定义行号） | 关键入参 / 出参 |
|---|---|---|
| 属性 | `team:102`、`shared_factory:107`、`shared_mcp_configs:111` | 只读 property |
| 策略 | `set_security_policy:114`、`rebuild_all_agents:118`、`set_langfuse:195` | `SecurityPolicy` / `LangfuseConfig` |
| 生命周期 | `close:215`、`aclose:224`、`__enter__:233`、`__exit__:236`、`__aenter__:239`、`__aexit__:242` | 幂等销毁 |
| CRUD | `create_agent:249`、`get_agent:267`、`remove_agent:270`、`acreate_agent:274`、`aremove_agent:293`、`arebuild_agent:307`、`list_agents:338` | `config` / `agent_id` / `metadata` / `tags` |
| 调用 | `stream:388`、`call:400`、`get_history:413`、`get_context_usage:424`、`cancel:434`、`resume_hitl:455` | `ChatRequest` / `thread_id` / `decisions` |
| 线程模型 | `get_thread_model:440`、`set_thread_model:445`、`clear_thread_model:450` | `agent_id` / `thread_id` / `model` |
| Provider | `add_provider:476`、`remove_provider:486`、`list_provider_templates:493` | `ProviderConfig` / `provider_id` |

## 5. 协议注册函数（`protocols/__init__.py`）

| 函数 | 入参 | 出参 / 错误 | 锚点 |
|---|---|---|---|
| `register_protocol(name, cls)` | `name: str`、`cls: type[ChatProtocol]` | 写 `_PROTOCOL_REGISTRY` | `:12` |
| `resolve_protocol(name, graph)` | `name`、`graph` | 实例化 `cls(graph=graph)`；未知名抛 `ValueError` 并列出合法集合 | `:22`–`:40` |
| `_register_builtins()` | 无 | 注册 `langgraph` / `openai` / `mcp` 三个键，模块加载时自动执行 | `:43`–`:55` |

## 6. ACP stdio 方法与内置工具

| 方法 / 工具 | 入参字典 | 出参 | 锚点 |
|---|---|---|---|
| `initialize(protocol_version, client_capabilities, client_info)` | 协议版本与客户端信息 | `InitializeResponse(agent_capabilities=load_session=True, agent_info=Implementation(name="octop"))` | `src/octop_harness/acp/server.py:151` |
| `new_session(cwd)` | `cwd` | `NewSessionResponse(session_id=uuid4().hex, field_meta={"octop.agent": agent_id})` | `:171` |
| `load_session(cwd, session_id)` | `cwd`、`session_id` | `LoadSessionResponse` | `:180` |
| `prompt(prompt, session_id)` | content blocks + `session_id` | `PromptResponse(stop_reason="end_turn")` + `session_update` 帧 | `:188` |
| `cancel(session_id)` | `session_id` | `Event.set()` | `:236` |
| `close_session(session_id)` | `session_id` | `CloseSessionResponse()` | `:228` |
| `ManagedMCPClient.get_tools/call_tool/list_resources/read_resource` | 见 [MCP 契约](../../integrations/downstream/mcp-servers.md) 第 3.2 节 | 原始 MCP 结果 | `src/octop_harness/mcp_client.py:13` |
| `ask_user_question` | `AskUserQuestionArgs`（`src/octop_harness/builtin/tools/ask_user.py:87`） | `respond`-only HITL 决策 | `src/octop_harness/builtin/tools/ask_user.py:99` |
| `web_fetch` / `browser_use` / `current_time` / `desktop_screenshot` / `send_file_to_user` | 见 [外部客户端契约](../../integrations/downstream/external-clients.md) 第 3 节 | `Error: ` 文本或结构化 dict | `builtin/tools/` |
| `generate_image` / `generate_video` | `GenerateImageInput` / `GenerateVideoInput`（`src/octop_harness/builtin/tools/media_generation.py:43`、`:83`） | 媒体产物路径 | `:244` |
| 8 个搜索工具 | 见 [联网搜索契约](../../integrations/downstream/web-search.md) 第 3 节 | JSON 数组字符串 | `src/octop_harness/builtin/tools/web_search/_registry.py:92` |
| team 工具 `agent_list` / `ask_agent` | `AskAgentInput` / `AskAgentSyncInput` / `AskAgentAsyncInput`（`src/octop_harness/teams/tools.py:32`、`:53`、`:62`） | `_ok` / `_err` 结构 | `src/octop_harness/teams/tools.py:140` |
| `memory_save` / `memory_search` / `memory_get` | `content` / `topic` / `kind`（`src/octop_harness/builtin/tools/memory_tools.py:115`） | 记忆结果 | `:115` |
| `env_file` 读写工具 | `key` / `value` | `_ok` / `_err` | `src/octop_harness/builtin/tools/env_file.py:65` |
| `acp_runner` | `action` / `runner` / `message` / `max_runtime`（`src/octop_harness/builtin/tools/acp_runner.py:137`） | 状态文本 | `:25` |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/manager.py` | `HarnessAgentManager:46` | 本页契约表与调用树 |
| `src/octop_harness/acp/server.py` | `_StreamTracker:18` | 本页契约表与调用树 |
| `src/octop_harness/protocols/__init__.py` | `register_protocol:12` | 本页契约表与调用树 |
| `src/octop_harness/mcp_client.py` | `ManagedMCPClient:13` | 本页契约表与调用树 |
| `src/octop_harness/builtin/tools/ask_user.py` | `AskOption:38` | 本页契约表与调用树 |

## 7. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增公共导出**：必须同时写入 `__all__`（`src/octop_harness/__init__.py:61`）、`_LAZY_EXPORTS`（`:32`）、`TYPE_CHECKING` 类型导入块（`:18`）、`README.md` 与 `tests/test_version.py`；漏 `__all__` 会导致 IDE 检索不到，漏 `_LAZY_EXPORTS` 会 `AttributeError`。
- **改 `HarnessAgent` 方法签名**：同步 `manager.py` 的委托方法、`tests/test_agent.py` 与 [对话主流程](../../business/workflow-agent-chat.md)；`resume_hitl` 的 request 上下文是进程内按 thread 隔离（`src/octop_harness/agent.py:686`），宿主必须授权 resume 调用方。
- **改 ACP 方法**：同步 `src/octop_harness/acp/server.py:72` 的 `_chunk_to_updates`、`src/octop_harness/acp/managed.py:494` 的托管图、`tests/test_acp_*.py`。
- **必跑单测**：`pytest tests/test_agent.py tests/test_manager.py tests/test_request.py tests/test_acp_server.py tests/test_protocols/ tests/test_builtin_tools.py`。
