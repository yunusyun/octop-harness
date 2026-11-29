---
kind: component
scope: middleware-pipeline
status: draft
origin: generated
source_paths: [src/octop_harness/middleware/tool_search.py, src/octop_harness/middleware/conversation_mode.py, src/octop_harness/middleware/filesystem_guard.py, src/octop_harness/middleware/model_router.py, src/octop_harness/middleware/pii.py, src/octop_harness/middleware/summarization_limits.py, src/octop_harness/middleware/decision.py]
symbols: [ToolSearchMiddleware, parse_conversation_mode, FilesystemGuardMiddleware, ModelRouterMiddleware, detect_pii, apply_summarization_policy, DecisionMiddleware]
upstream: [architecture/agent-runtime.md, architecture/index.md]
downstream: [contracts/configuration.md, contracts/error-codes.md]
---

# LangGraph 中间件管线（核心引擎 / 条件分发组件）

`src/octop_harness/middleware/` 下有 40+ 个中间件类，由 `HarnessAgent` 在图编译时按列表装配（`src/octop_harness/agent.py:46`–`src/octop_harness/agent.py:63`）。它们按 `before_model` / `wrap_model_call` / `after_model` 钩子改写请求与工具目录，是本仓「策略与业务规则」最密集的一层。

## 1. 请求处理洋葱链（Middleware & Dispatch Call Tree）

```text
graph.astream(request, config) (src/octop_harness/agent.py:622)
  ├─ [1. session] SessionHeaderMiddleware (src/octop_harness/middleware/session_header.py:24)
  │    └─ thread_id_from_request -> 注入 LLM 会话头 (src/octop_harness/llm/session_header.py:59)
  ├─ [2. mode] ConversationModeMiddleware (src/octop_harness/middleware/conversation_mode.py:261)
  │    └─ [if ask/plan] apply_conversation_mode_to_request (src/octop_harness/middleware/conversation_mode.py:200)
  │         └─ 拒绝写工具，只允许 read_file/glob/grep 白名单 (extra_read_tools:100)
  ├─ [3. tools filter] ToolsFilterMiddleware + SkillFilterMiddleware (src/octop_harness/middleware/tools_filter.py:34, src/octop_harness/middleware/skill_filter.py:207)
  ├─ [4. progressive] ToolSearchMiddleware (src/octop_harness/middleware/tool_search.py:126) / NativeToolSearchMiddleware
  │    └─ deferred_tools 只暴露 name+description，召回后替换引用 (src/octop_harness/middleware/tool_search.py:98)
  ├─ [5. router] ModelRouterMiddleware (src/octop_harness/middleware/model_router.py:35) -> ChatModelFactory.get
  ├─ [6. settings] ModelSettingsMiddleware (src/octop_harness/middleware/model_settings.py:68) + ModelRetryMiddleware (src/octop_harness/middleware/model_retry.py:9)
  ├─ [7. safety] FilesystemGuardMiddleware (src/octop_harness/middleware/filesystem_guard.py:473) + PIIMiddleware
  ├─ [8. HITL] ToolGuardMiddleware (src/octop_harness/middleware/tool_guard.py:26) + interrupt_on 决策
  ├─ [9. after_model] MemoryMiddleware (src/octop_harness/middleware/memory.py:336) + FileCaptureMiddleware (src/octop_harness/middleware/file_capture.py:56)
  └─ [10. emit] LangGraphProtocol 产出 AgentEventType 事件
```

## 2. 中间件分组与执行特征表

| 分组 | 代表中间件（`路径:行号`） | 精确职责 | 关键条件 / 阈值 | 失败行为 |
|---|---|---|---|---|
| 会话与请求 | `SessionHeaderMiddleware` (`src/octop_harness/middleware/session_header.py:24`)、`ContextUsageMiddleware` (`src/octop_harness/context_usage.py:90`) | 注入 thread_id 会话头、记录 token 用量 | `provider.session_header` 非空才装专用 httpx client | fail-soft，记录 WARNING |
| 对话模式 | `ConversationModeMiddleware` (`src/octop_harness/middleware/conversation_mode.py:261`) | Ask/Plan/Craft 模式收紧工具 | `parse_conversation_mode` (`src/octop_harness/middleware/conversation_mode.py:79`) 只接受 3 值；Ask/Plan 清空 skills/MCP | 返回 `_blocked_message` (`src/octop_harness/middleware/conversation_mode.py:218`) |
| 工具目录 | `ToolsFilterMiddleware` (`src/octop_harness/middleware/tools_filter.py:34`)、`SkillFilterMiddleware` (`src/octop_harness/middleware/skill_filter.py:207`)、`TaskToolLastMiddleware` (`src/octop_harness/middleware/tool_order.py:36`) | 隐藏禁用工具、把 `task` 移到末尾以复用 provider 前缀缓存 | `tools_disabled` / `skills_disabled` 为 frozenset，可热更新 | 工具调用被拒绝并回可读错误 |
| 渐进加载 | `ToolSearchMiddleware` (`src/octop_harness/middleware/tool_search.py:126`)、`ClientToolSearchMiddleware` (`src/octop_harness/middleware/client_tool_search.py:11`)、`NativeToolSearchMiddleware` (`src/octop_harness/middleware/native_tool_search.py:8`) | 按 `client` / `native` / `eager` 模式延迟工具 schema | `ToolSearchInput` (`src/octop_harness/middleware/tool_search.py:49`)；`_search_score` (`src/octop_harness/middleware/tool_search.py:112`) 做词法打分 | 未召回的 deferred 工具调用返回缺参提示 |
| 模型与重试 | `ModelRouterMiddleware` (`src/octop_harness/middleware/model_router.py:35`)、`ModelSettingsMiddleware` (`src/octop_harness/middleware/model_settings.py:68`)、`ModelRetryMiddleware` (`src/octop_harness/middleware/model_retry.py:9`)、`ModelRefusalMiddleware` (`src/octop_harness/middleware/model_refusal.py:13`) | 按轮次选模型、应用 max_tokens、保留上游重试策略、透传拒答 | 多模态请求走 `pick_multimodal_model_ref`（`src/octop_harness/middleware/model_router.py:95`） | 模型失败重试后抛出，不写合成回复 |
| 安全守卫 | `FilesystemGuardMiddleware` (`src/octop_harness/middleware/filesystem_guard.py:473`)、`ToolGuardMiddleware` (`src/octop_harness/middleware/tool_guard.py:26`) | 路径越界与危险 shell 参数拦截 | `filesystem_guard_block_reason` (`src/octop_harness/middleware/filesystem_guard.py:421`)、`_check_fs_permission` (`src/octop_harness/middleware/filesystem_guard.py:345`) | 返回 `Error: permission denied...` (`src/octop_harness/middleware/filesystem_guard.py:446`) |
| PII | `detect_pii` (`src/octop_harness/middleware/pii.py:157`) | 检测 provider API key、中国大陆手机号、18 位身份证 | `_valid_resident_id` (`src/octop_harness/middleware/pii.py:137`) 校验省份码/1900-2099/校验位 | 按 `pii_strategy` mask/block/redact/hash |
| 记忆与捕获 | `MemoryMiddleware` (`src/octop_harness/middleware/memory.py:336`)、`MemoryRecallMiddleware` 相关 (`src/octop_harness/middleware/memory_recall.py:24`)、`FileCaptureMiddleware` (`src/octop_harness/middleware/file_capture.py:56`) | 召回快照、L0 捕获、文件变更记录 | `_PHASE_PERCENT` (`src/octop_harness/middleware/memory.py:97`) = idle 0 / queued 8 / pruning 32 / compacting 68 / done 100 | 全部 fail-soft，IO 错误只 WARNING（`src/octop_harness/middleware/memory.py:17`） |
| 摘要与决策 | `apply_summarization_policy` (`src/octop_harness/middleware/summarization_limits.py:228`)、`DecisionMiddleware` (`src/octop_harness/middleware/decision.py:334`) | 上下文溢出兜底、问题式工具裁剪 | `OCTOP_SUMMARY_FALLBACK_KEEP` 默认 20（`src/octop_harness/middleware/summarization_limits.py:39`）；`DecisionConfig.threshold` 0~1（`src/octop_harness/decision/config.py:44`） | 摘要失败保留最近消息尾部，不写残块 |
| MCP/媒体 | `MCPToolMiddleware` (`src/octop_harness/middleware/mcp_tools.py:23`)、`McpToolErrorMiddleware` (`src/octop_harness/middleware/mcp_tool_error.py:119`)、`MediaOffloadMiddleware` (`src/octop_harness/middleware/media_offload.py:117`) | MCP 工具注入、错误文本软化、内联媒体卸载到工作区 | `min_bytes` 必须为正（`src/octop_harness/middleware/media_offload.py:141`） | 单工具失败软化后交模型决策 |

## 3. 核心源码文件与符号表

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `src/octop_harness/middleware/tool_search.py:126` | `ToolSearchMiddleware`、`_make_eager` (`:98`)、`_loaded_names` (`:84`) | 线程级已加载工具集合，`_thread_key` (`:65`) 按 thread 隔离 |
| `src/octop_harness/middleware/conversation_mode.py:200` | `apply_conversation_mode_to_request`、`allowed_tool_names` (`:107`) | 模式到工具白名单的唯一映射表 |
| `src/octop_harness/middleware/filesystem_guard.py:421` | `filesystem_guard_block_reason`、`rewrite_legacy_windows_fs_path` (`:96`) | 统一判定路径是否越界；Windows 旧路径重写 |
| `src/octop_harness/middleware/memory_recall.py:24` | `RecallCandidate`、`get_recall_candidates` (`:136`) | 只读元组暴露给宿主中间件，`None` 表示召回禁用 |
| `src/octop_harness/middleware/runtime.py:12` | `runtime_config`、`current_configurable` (`:54`) | 兼容 LangGraph v0.6+ 不再暴露 `runtime.config` 的差异 |
| `src/octop_harness/middleware/checkpoint_backup.py:74` | `checkpoint_backup_policy_from_env`、`prepare_checkpoint_backup` (`:204`) | 修剪前备份策略与 marker 幂等 |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/middleware/model_router.py` | `ModelRouterMiddleware:35` | 本页契约表与调用树 |
| `src/octop_harness/middleware/pii.py` | `_valid_resident_id:137` | 本页契约表与调用树 |
| `src/octop_harness/middleware/summarization_limits.py` | `summary_fallback_keep:33` | 本页契约表与调用树 |
| `src/octop_harness/middleware/decision.py` | `DecisionDispatchSnapshot:46` | 本页契约表与调用树 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **新增中间件**：先写 `src/octop_harness/middleware/<name>.py` 并导出类，再在 `src/octop_harness/agent.py:46`–`:63` 的装配列表中按 before_model / after_model 顺序插入；顺序错误会让工具过滤晚于工具搜索而失效。
2. **改 Ask/Plan 规则**：同时核对 `src/octop_harness/middleware/conversation_mode.py:100` 白名单、`src/octop_harness/request.py:187` 配置收紧与 `src/octop_harness/security/models.py:248` 的 `resolve_interrupt_on` 的 `when` 谓词。
3. **改工具名规范化**：`src/octop_harness/mcp.py:56` 的 `sanitize_llm_tool_name` 与各中间件的 `_tool_name` 私有实现必须保持一致，否则白名单比对漏判。
4. **必跑单测**：`pytest tests/test_conversation_mode_middleware.py tests/test_tool_order_middleware.py tests/test_tools_filter.py tests/test_filesystem_guard.py tests/test_memory_middleware.py`，全量门禁 `make all`。
5. 配置键与环境变量的完整默认值见 [配置手册](../contracts/configuration.md)，中间件产出的错误文本见 [错误码字典](../contracts/error-codes.md)。
