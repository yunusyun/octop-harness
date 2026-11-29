---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [src/octop_harness/request.py, src/octop_harness/builtin/tools/media_generation.py, src/octop_harness/media/models.py, src/octop_harness/mcp.py, src/octop_harness/llm/session_header.py, src/octop_harness/middleware/conversation_mode.py]
symbols: [ChatRequest.to_runnable_config, GenerateImageInput, GenerateVideoInput, ImageGenerationRequest, VideoGenerationRequest, aload_mcp_tools, _stamp_session_header, apply_conversation_mode_to_request]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/media-generation.md, integrations/downstream/web-search.md, integrations/downstream/llm-providers.md]
---

# 上下游参数组装与字段映射矩阵

专为「上游加字段透传/转换给下游、下游返回字段回填给上游」需求设计：精确追踪字段在 `ChatRequest` → `configurable` → 工具入参 DTO → 下游请求字典之间的变形规则，所有键名取源码字面。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| 上游入口 | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| `HarnessAgentManager.stream/call` | `_prepare_request` (`src/octop_harness/manager.py:358`) | `ChatRequest.coerce` → `_enrich_request`（Langfuse metadata）→ `to_runnable_config` | `agent_id` 为空时补注册表 ID；异常向上抛不吞 |
| `ChatRequest` → `configurable` | `to_runnable_config` (`src/octop_harness/request.py:115`) | `_assign_if_not_none` 注入 6 键 → `mcp_servers` / `skills` / `conversation_mode` → `allowed_tools` 求交集 → `_restrict_ask_plan_config` | Ask/Plan 命中时强制 `skills=[]`、`mcp_servers=[]`、pop `mcp_use_default`；`configurable` 显式值优先，但收紧不可绕过 |
| `generate_image` / `generate_video` 工具 | `build_media_generation_tools` (`src/octop_harness/builtin/tools/media_generation.py:244`) | `GenerateImageInput` → `ImageGenerationRequest` → `MediaManager.submit` → provider `_submit_image` | `_request_error` (`:186`) 把校验/异常转成模型可见的 error envelope，不终止流 |
| MCP 配置 → 工具目录 | `aload_mcp_tools` (`src/octop_harness/mcp.py:198`) | 逐 server：`allowed_tools` / `tool_arg_aliases` 剥离 → `merge_host_stdio_env` → `MultiServerMCPClient.get_tools()` → `_postprocess_mcp_tools` | 单 server 抛 `DEFENSIVE_OP_ERRORS` 或 `BaseExceptionGroup` 只 WARNING，继续下一个 |
| LLM 请求头 | `_stamp_session_header` (`src/octop_harness/llm/session_header.py:59`) | `current_session_id` → 专用 `httpx` client 注入 header | `provider.session_header` 为空则不装专用 client（用 langchain 共享 client） |

## 2. 核心场景入向 → 出向字段级映射矩阵（Field-Level Mapping）

### 场景 A：`ChatRequest` → LangGraph `RunnableConfig.configurable`

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `messages` (`str`/`list[dict]`/`list[BaseMessage]`) | `normalize_messages` 转 `list[BaseMessage]`，`role` 经 `_ROLE_TO_MESSAGE` 映射 (`:199`) | LangGraph 图输入 | `{"messages": [...]}` | `src/octop_harness/request.py:107` |
| `thread_id` (`str`/`None`) | `None` → `uuid4().hex` (`:79`) | checkpoint / 会话头 | `configurable.thread_id` | `src/octop_harness/request.py:125` |
| `user` / `source` / `model` / `agent_id` | `_assign_if_not_none` 仅非空才写入 (`:168`) | 日志 / 模型路由 / Langfuse | 同名 `configurable` 键 | `src/octop_harness/request.py:126` |
| `mcp_servers` (`list[str]`/`None`) | `None` 不写；非空复制为 list | MCP 工具过滤 | `configurable.mcp_servers` | `src/octop_harness/request.py:135` |
| `mcp_use_default` (`bool`) | `True` 才写 | `mcp_default_servers` 解析 | `configurable.mcp_use_default` | `src/octop_harness/request.py:133` |
| `skills` (`list[str]`/`None`) | 非空复制；`[]` 表示禁用全部 | `SkillFilterMiddleware` | `configurable.skills` | `src/octop_harness/request.py:137` |
| `conversation_mode` (`str`/`None`) | `parse_conversation_mode` 归一为 `ask`/`plan`/`craft` (`:140`) | `ConversationModeMiddleware` | `configurable.conversation_mode` | `src/octop_harness/request.py:139` |
| `allowed_tools` (`list[str]`/`None`) | `normalize_allowed_tools` 去空去重 (`:174`)；与 `configurable.allowed_tools` 求交集 (`:143`) | 工具目录过滤 | `configurable.allowed_tools` | `src/octop_harness/request.py:143` |
| `metadata` / `callbacks` / `recursion_limit` | 非空才写 | Langfuse / 图递归限制 | `config["metadata"]` / `config["callbacks"]` / `config["recursion_limit"]` | `src/octop_harness/request.py:153` |

#### B. 下游返回 → 上游回填映射

| 下游返回键路径 | 判空 / 转换逻辑 | 回填目标字段路径 | 解包源码锚点 |
|---|---|---|---|
| LLM `response.choices[0].message` | `message.content or "No answer returned."` | Kimi 搜索工具返回文本 | `src/octop_harness/builtin/tools/web_search/kimi.py:52` |
| `response.json()["results"]` | 非 list 判为 invalid；空返回 `"No results found."` | DeepSeek 搜索工具返回 JSON 数组字符串 | `src/octop_harness/builtin/tools/web_search/deepseek.py:88` |
| `Response.Pages[]` | `_slim` 把 `passage`→`snippet`、`content`→`snippet` (`:88`) | Yuanbao 搜索结果 `{title,url,site,date,score,snippet}` | `src/octop_harness/builtin/tools/web_search/yuanbao.py:88` |
| `answers` (决策服务) | `parse_probabilities` 读 `noul`/`probability`/`p_yes`/`yes` (`:90`) | `id -> P(yes)` 打分字典 | `src/octop_harness/decision/client.py:105` |

### 场景 B：`generate_image` 工具入参 → 三家媒体下游请求字典

| 上游入参字段路径 | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径 | 组装源码锚点 |
|---|---|---|---|---|
| `GenerateImageInput.prompt` | `prompt` 必须非空（`src/octop_harness/media/artifacts.py:36`） | Volcengine `_submit_image` / DashScope / MiniMax | `prompt` / `input.prompt` / `input.messages[].content[].text` | `src/octop_harness/media/providers/volcengine.py:47`、`src/octop_harness/media/providers/dashscope.py:93`、`src/octop_harness/media/providers/minimax.py:47` |
| `count`（1..4） | `src/octop_harness/media/artifacts.py:38` 校验 | Volcengine / DashScope / MiniMax | `sequential_image_generation` + `sequential_image_generation_options.max_images` / `parameters.n` / `n` | `src/octop_harness/media/providers/volcengine.py:50`、`:60`；`src/octop_harness/media/providers/dashscope.py:50`；`src/octop_harness/media/providers/minimax.py:49` |
| `size` | `WIDTHxHEIGHT` → MiniMax `width`/`height`，DashScope 把 `x` 换成 `*` | 三家 | `size` / `parameters.size` / `width`、`height`、`aspect_ratio` | `src/octop_harness/media/providers/volcengine.py:54`；`src/octop_harness/media/providers/dashscope.py:54`；`src/octop_harness/media/providers/minimax.py:58` |
| `watermark` | 布尔直传 | 三家 | `watermark` / `parameters.watermark` / `aigc_watermark` | `src/octop_harness/media/providers/volcengine.py:49`；`src/octop_harness/media/providers/dashscope.py:51`；`src/octop_harness/media/providers/minimax.py:51` |
| `reference_images` | Volcengine `image` 列表；DashScope `content[].image`；MiniMax `subject_reference[].image_file` | 三家 | `image` / `input.messages[].content[]` / `subject_reference` | `src/octop_harness/media/providers/volcengine.py:53`；`src/octop_harness/media/providers/dashscope.py:63`；`src/octop_harness/media/providers/minimax.py:54` |
| `seed` | 非空才写 | 三家 | `seed` / `parameters.seed` / `seed` | `src/octop_harness/media/providers/volcengine.py:57`；`src/octop_harness/media/providers/dashscope.py:55`；`src/octop_harness/media/providers/minimax.py:66` |
| 视频 `duration` | 4..15 秒（`src/octop_harness/media/artifacts.py:47`）；MiniMax-H3-Max 要求 5..15（`:91`） | Volcengine / DashScope / MiniMax | `duration` / `parameters.duration` / `duration` | `src/octop_harness/media/providers/volcengine.py:104`；`src/octop_harness/media/providers/dashscope.py:114`；`src/octop_harness/media/providers/minimax.py:104` |
| 视频 `first_frame` / `last_frame` / `reference_images` | `_image_content` 包成 `{"type": "image_url", "image_url": {"url": ...}, "role": ...}` | 三家视频 | `content[]` / `input.media[]` / `content[]` | `src/octop_harness/media/providers/volcengine.py:172`；`src/octop_harness/media/providers/dashscope.py:259`；`src/octop_harness/media/providers/minimax.py:171` |

#### B. 下游返回 → 工作区产物映射

| 下游返回键路径 | 判空 / 兜底 / 转换规则 | 回填目标字段路径 | 解包源码锚点 |
|---|---|---|---|
| `data[].b64_json` / `data[].url` | base64 解码或 URL 下载，`detect_media` 嗅探真实 mime/扩展 | `RemoteArtifact(data/url, media_type, extension)` | `src/octop_harness/media/providers/volcengine.py:74`；`src/octop_harness/media/http.py:345` |
| `output.choices[].message.content[].image` / `output.results[].url` | 两种形态择一 | DashScope 图片产物 | `src/octop_harness/media/providers/dashscope.py:224`、`:245` |
| `data.image_base64[]` / `data.image_urls[]` | 均兼容 | MiniMax 图片产物 | `src/octop_harness/media/providers/minimax.py:151` |
| `id` / `task_id` / `output.task_id` | 缺失抛 `MediaGenerationError` | `ProviderTask(task_id, kind, model)` | `src/octop_harness/media/providers/volcengine.py:114`；`src/octop_harness/media/providers/dashscope.py:205`；`src/octop_harness/media/providers/minimax.py:109` |
| `content.video_url` / `file_url` / `output.video_url` / `task.content.url` | 轮询成功后取下载 URL | `RemoteArtifact(url, "video/mp4", "mp4")` | `src/octop_harness/media/providers/volcengine.py:135`；`src/octop_harness/media/providers/dashscope.py:185`；`src/octop_harness/media/providers/minimax.py:134` |

## 3. 通用字典拼装模式与共变修改清单（Co-Change Checklist）

- **公共信封构造器**：`ChatRequest.to_runnable_config`（`src/octop_harness/request.py:115`）固定产出 `{"configurable": {...}}` + 可选 `metadata` / `callbacks` / `recursion_limit`；`BearerJsonMediaProvider._auth_headers`（`src/octop_harness/media/http.py:78`）固定产出 `{"Authorization": "Bearer ...", "Content-Type": "application/json"}`。
- **公共 MCP 连接字典**：`aload_mcp_tools` 在 `src/octop_harness/mcp.py:232` 剥离 `allowed_tools` / `tool_arg_aliases` 两个本仓元键，stdio 时把 `env` 换成 `merge_host_stdio_env` 的白名单合并结果，其余键原样透传给 `MultiServerMCPClient`。
- **新增透传字段标准改动链**：
  1. 入向 Schema 新增字段与校验：`src/octop_harness/request.py:59` 的字段表 + `coerce` (`:89`)；
  2. 中间转换提取并映射键名：`to_runnable_config` (`:115`)；Ask/Plan 收紧复核 `_restrict_ask_plan_config` (`:187`)；
  3. 下游封装写入请求 dict：对应 `integrations/downstream/` 专页（如 [媒体生成](downstream/media-generation.md)）；
  4. 需要回显时更新工具结果序列化：`src/octop_harness/builtin/tools/media_generation.py:205` 的 `_media_result_payload`；
  5. 更新下游 Mock 夹具并跑 `pytest tests/test_request.py tests/test_media_tools.py tests/test_mcp.py`。
- 完整入向接口清单见 [入向接口参考](../contracts/api-reference.md)，扇出拓扑见 [上下游集成总览](index.md)。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/media/models.py` | `ImageGenerationRequest:15` | 本页契约表与调用树 |
| `src/octop_harness/middleware/conversation_mode.py` | `parse_conversation_mode:79` | 本页契约表与调用树 |

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `inbound-to-outbound-mapping` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
