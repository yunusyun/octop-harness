---
kind: downstream-contract
scope: llm-providers
status: draft
origin: generated
source_paths: [src/octop_harness/llm/factory.py, src/octop_harness/llm/session_header.py, src/octop_harness/llm/http_timeout.py, src/octop_harness/decision/client.py, src/octop_harness/config/env.py, src/octop_harness/providers/provider_template.json]
symbols: [ChatModelFactory, _build_openai, _build_anthropic, _build_bedrock, _stamp_session_header, build_decision_body, HttpDecisionClient, detect_providers_from_env]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：LLM 服务商与决策打分服务

`ChatModelFactory` 把 `<provider_id>/<model_id>` 解析成缓存的 `BaseChatModel`（`src/octop_harness/llm/factory.py:59`）；三档协议分别落到 `ChatOpenAI` / `ChatAnthropic` / `ChatBedrockConverse`。另有 OpenRouter 风格的 `HttpDecisionClient` 用于工具裁剪打分（`src/octop_harness/decision/client.py:131`）。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_harness/llm/factory.py` | 参数字典组装与模型实例缓存层 |
| 底层传输底座 | `langchain_openai.ChatOpenAI` / `langchain_anthropic.ChatAnthropic` / `langchain_aws.ChatBedrockConverse` / `httpx` | `src/octop_harness/llm/factory.py:285`、`:1018`、`:1050` |
| provider 事实源 | `src/octop_harness/providers/provider_template.json` 的 41 条 preset（README 称 17 条可编辑，以 JSON 实测为准） | `src/octop_harness/providers/__init__.py:165` |
| 环境变量自动探测 | `detect_providers_from_env()` → `(providers_list, default_model_ref)` | `src/octop_harness/config/env.py:133` |
| 缓存键 | `model_ref` 或 `(model_ref, max_retries)`；记忆用 `max_retries=0` 隔离实例 | `src/octop_harness/llm/factory.py:203` |
| 超时策略 | `LLM_HTTP_TIMEOUT`（connect / read），Anthropic 用 `timeout` float，Bedrock 用 botocore `Config` | `src/octop_harness/llm/http_timeout.py:1`、`src/octop_harness/llm/factory.py:1039`、`:1064` |
| 公共成功判定 | SDK 正常返回 `AIMessage`；失败由 `ModelRetryMiddleware` 按策略重试后抛出 | `src/octop_harness/middleware/model_retry.py:9` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点 |
|---|---|---|---|
| `ChatModelFactory.get` / `get_chat_model` | `ModelRouterMiddleware` | `WF-03` 对话模型路由 | `src/octop_harness/middleware/model_router.py:35` |
| `get_chat_model(ref, max_retries=0)` | `HarnessAgentLLMClient` 辅助记忆模型 | `WF-04` 记忆蒸馏 | `src/octop_harness/memory/llm_client.py:57` |
| `build_chat_model` | 单测/外部工具直调 | 验证 | `src/octop_harness/llm/factory.py:257` |
| `HttpDecisionClient.score` | `DecisionMiddleware` | 工具裁剪打分 | `src/octop_harness/middleware/decision.py:334` |
| `detect_providers_from_env` | CLI `load_config` 注入凭据 | `WF-01` 配置加载 | `src/octop_harness/cli/config/loader.py:83` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 幂等 / 重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `_build_openai(provider, model, max_retries=None)` | `ChatOpenAI(**kwargs)` | 建实例 | `max_retries` 显式传入 | `src/octop_harness/llm/factory.py:283` |
| 2 | `_build_anthropic(provider, model, max_retries=None)` | `ChatAnthropic(**kwargs)` | 建实例 | 同上 | `src/octop_harness/llm/factory.py:1016` |
| 3 | `_build_bedrock(provider, model, max_retries=None)` | `ChatBedrockConverse(**kwargs)` | 建实例 | `retries.total_max_attempts = max_retries + 1` | `src/octop_harness/llm/factory.py:1048` |
| 4 | `ChatModelFactory.get(model_ref, get_protocol=...)` | `ModelAccess` 句柄 | 读 | 缓存命中直接返回 | `src/octop_harness/llm/factory.py:161` |
| 5 | `HttpDecisionClient.score(state, statements, strict=False)` | `POST {endpoint}` | 写（打分） | `_request_budget_s` 总预算内重试 | `src/octop_harness/decision/client.py:148` |
| 6 | `HttpDecisionClient.score_async(...)` | `POST {endpoint}`（异步） | 写 | 同预算 | `src/octop_harness/decision/client.py:165` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `_build_openai` → `ChatOpenAI`（`src/octop_harness/llm/factory.py:283-330`）

| 下游 kwargs 键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | — | `model.id` | `:294` |
| `base_url` | `str` | 必填 | — | `provider.base_url` | `:295` |
| `api_key` | `str` | 必填 | — | `provider.api_key`（不回显、不写日志） | `:296` |
| `stream_usage` | `bool` | 必填 | `provider.stream_usage` | 自定义 base_url 时 langchain 默认关闭，这里显式开启 | `:300` |
| `max_retries` | `int` | `if max_retries is not None` | 不传该键 | 直传（记忆侧为 0） | `:302`–`:303` |
| `use_responses_api` | `bool` | 必填 | `is_codex or model.api_mode == "responses"` | `_is_codex_base_url` 判 `chatgpt.com/backend-api/codex` | `:305`–`:308`、`:273` |
| `output_version` | `str` | `if use_responses_api` | 不传该键 | `"responses/v1"` | `:309`–`:310` |
| `store` / `streaming` / `use_previous_response_id` / `include` | `bool`/`list` | `if is_codex` | 不传该键 | `store=False`、`streaming=True`、`include=["reasoning.encrypted_content"]` | `:311`–`:321` |
| `default_headers` | `dict[str,str]` | `if provider.headers` | 不传该键 | `dict(provider.headers)` | `:322`–`:323` |
| `http_client` / `http_async_client` | `httpx.Client` | `if provider.session_header` | 不传该键 | `session_http_clients(provider.session_header)` 专用 client | `:325`–`:329` |

### 4.2 `_build_anthropic` → `ChatAnthropic`（`src/octop_harness/llm/factory.py:1016-1045`）

| 下游 kwargs 键路径 | 类型 | 必填条件 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` / `api_key` | `str` | 必填 | — | `model.id` / `provider.api_key` | `:1025`–`:1026` |
| `max_retries` | `int` | `if max_retries is not None` | 不传该键 | 直传 | `:1028`–`:1029` |
| `base_url` | `str` | `if provider.base_url` | 不传该键 | 代理/中转地址 | `:1031`–`:1032` |
| `default_headers` | `dict` | `if provider.headers` | 不传该键 | 复制 | `:1033`–`:1034` |
| `thinking` | `dict` | `if model.thinking is True` | 不传该键 | `{"type": "adaptive"}` | `:1036`–`:1037` |
| `timeout` | `float` | 必填 | `LLM_HTTP_TIMEOUT.read` | 统一超时 | `:1039` |

### 4.3 `_build_bedrock` → `ChatBedrockConverse`（`src/octop_harness/llm/factory.py:1048-1073`）

| 下游 kwargs 键路径 | 类型 | 必填条件 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | — | `model.id` | `:1060` |
| `additional_model_request_fields` | `dict` | `if provider.headers` | 不传该键 | `dict(provider.headers)` | `:1061`–`:1062` |
| `config.connect_timeout` | `float` | 必填 | `LLM_HTTP_TIMEOUT.connect or 5.0` | botocore Config | `:1065` |
| `config.read_timeout` | `float` | 必填 | `LLM_HTTP_TIMEOUT.read or 600.0` | botocore Config | `:1066` |
| `config.retries.total_max_attempts` | `int` | `if max_retries is not None` | 不传该键 | `max_retries + 1` | `:1068`–`:1069` |

### 4.4 `HttpDecisionClient` → 决策打分服务（`src/octop_harness/decision/client.py:67`、`src/octop_harness/decision/client.py:148`）

#### A. 发往下游的组装字典表

| 下游字典键路径 | 类型 | 必填条件 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `state` | `str` | 必填 | — | `score(state=...)` 入参 | `:68` |
| `questions` | `dict` | 必填 | — | `{item_id: {...}}` | `:69` |
| `questions.{id}.type` | `str` | 必填 | `"noul"` | 常量 | `:71` |
| `questions.{id}.instructions` | `str` | 必填 | — | `statements` 的文本 | `:72` |
| `questions.{id}.criteria` | `dict` | 必填 | — | `_criteria(text)`：含中文用 `{"true":"适用","false":"不适用"}`，否则英文 `Yes/No` | `:60`、`:73` |
| `model` | `str` | `if model` 非空 | 不传该键 | `_model` 字段 | `:79`–`:80` |
| `Authorization`（header） | `str` | `if api_key` | — | `_headers()` 注入 | `:157` |

#### B. 下游返回字典与解包规则

| 下游返回键路径 | 类型 | 提取 / 判空兜底规则 | 解包行号 |
|---|---|---|---|
| `answers` | `dict/list` | `parse_probabilities(payload)` 只读 `answers` | `:105` |
| 每行 `noul` / `probability` / `p_yes` / `yes` | `float` | 依次 fallback；`answer` 为 dict 时再取一次 | `:90`–`:103` |
| `response.raise_for_status()` | — | 非 2xx 抛异常，由 `_run` 在预算内重试或 strict 模式抛出 | `:160` |

### 4.5 返回与错误翻译

| 下游条件 | 本仓行为 | 源码锚点 |
|---|---|---|
| `Unknown provider {provider_key!r}` | `ValueError`，模型引用无法解析 | `src/octop_harness/llm/factory.py:210` |
| `Model {ref!r} not found or disabled` | `ValueError`，未启用模型被请求 | `src/octop_harness/llm/factory.py:213` |
| `Unsupported provider protocol` | `ValueError`，协议不在 `openai/anthropic/bedrock` | `src/octop_harness/llm/factory.py:254` |
| OpenAI `native_tool_search` 且非 Responses | `ValueError("OpenAI native_tool_search requires api_mode='responses'")` | `src/octop_harness/llm/factory.py:307` |
| Responses 端点/模型不支持 | `_is_responses_api_unsupported_error` 判定后 `api_fallback="chat_completions"` 降级，仅在未流式输出前生效 | `src/octop_harness/llm/factory.py:397`、`:413` |
| 认证/限流/超时/服务端错误 | **不**走 fallback，向上抛出由重试中间件处理 | `src/octop_harness/llm/factory.py:413` 注释约束 |
| 决策服务 `invalid response` | 返回 `{}` 或 strict 模式抛错 | `src/octop_harness/decision/client.py:53` |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/llm/session_header.py` | `current_session_id:30` | 本页契约表与调用树 |
| `src/octop_harness/llm/http_timeout.py` | `模块级常量` | 本页契约表与调用树 |
| `src/octop_harness/config/env.py` | `_model_config_from_preset:16` | 本页契约表与调用树 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增 provider 协议**：改 `src/octop_harness/llm/factory.py:247` 的 `_build` 三分支 + `src/octop_harness/config/__init__.py:49` 的 `ProtocolName` 字面量 + `src/octop_harness/config/env.py:40` 的 `valid_protocols` 白名单 + `pyproject.toml:32` 的可选依赖，并补 `tests/test_model_factory.py`。
- **改 kwargs 键**：同步本文第 4 节、`src/octop_harness/llm/session_header.py:59` 的会话头注入与 `tests/test_session_header.py`；`provider.headers` 与 `session_header` 会同时影响 `default_headers` 和专用 httpx client，二者冲突时以专用 client 的 hook 为准。
- **改 preset**：只改 `src/octop_harness/providers/provider_template.json`，禁止在 Python 中硬编码（`AGENTS.md` §8）；`api_key_env` 为空表示无需凭据（如 `ollama`）。
- **特殊协议陷阱**：Codex 端点强制 `store=False` + `include=["reasoning.encrypted_content"]` 且必须流式；`api_fallback` 只用于明确的「不支持端点/模型」错误，绝不掩盖鉴权与限流；`reasoning_content` 需通过 `_get_reasoning_aware_chat_openai`（`src/octop_harness/llm/factory.py:654`）回传，否则 DeepSeek 思考模型下一轮 400。
- **必跑单测**：`pytest tests/test_model_factory.py tests/test_session_header.py tests/test_model_router.py tests/test_decision_middleware.py tests/test_config/test_env.py`；错误码全集见 [错误码字典](../../contracts/error-codes.md)，环境变量与 preset 来源见 [配置手册](../../contracts/configuration.md)，字段从入向请求到模型 kwargs 的变形见 [参数组装映射](../topology-and-mapping.md)。
