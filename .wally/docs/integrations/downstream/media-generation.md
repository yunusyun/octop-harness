---
kind: downstream-contract
scope: media-generation
status: draft
origin: generated
source_paths: [src/octop_harness/media/providers/volcengine.py, src/octop_harness/media/providers/dashscope.py, src/octop_harness/media/providers/minimax.py, src/octop_harness/media/http.py, src/octop_harness/media/models.py, src/octop_harness/config/__init__.py]
symbols: [VolcengineMediaProvider, DashScopeMediaProvider, MiniMaxMediaProvider, BearerJsonMediaProvider, classified_provider_error, MediaGenerationError, MediaProviderConfig]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：媒体生成（Volcengine Ark / DashScope / MiniMax）

`media/providers/` 三家适配器把 `ImageGenerationRequest` / `VideoGenerationRequest` 翻译成各家 HTTP 请求字典，统一经 `BearerJsonMediaProvider._request_json` 发送（`src/octop_harness/media/http.py:17`）。图片多为同步返回 base64/URL，视频均为「提交任务 → 轮询 → 下载」三段式。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 三家默认 base_url | Volcengine `https://ark.cn-beijing.volces.com/api/v3`；DashScope `https://dashscope.aliyuncs.com/api/v1`；MiniMax `https://api.minimax.cn` | `src/octop_harness/config/__init__.py:55`–`:74` |
| 默认凭据环境变量 | `ARK_API_KEY` / `DASHSCOPE_API_KEY` / `MINIMAX_API_KEY` | `src/octop_harness/config/__init__.py:57`、`:63`、`:69` |
| 默认模型 | 图片 `doubao-seedream-5-0-lite-260128` / `wan2.7-image-pro` / `image-01`；视频 `doubao-seedance-2-0-mini-260615` / `wan3.0-video-prime` / `MiniMax-H3` | `src/octop_harness/config/__init__.py:59`–`:73` |
| 公共鉴权头 | `{"Authorization": "Bearer {api_key}", "Content-Type": "application/json"}` | `src/octop_harness/media/http.py:89` |
| 公共传输方法 | `_request_json(client, method, path, json=..., headers=..., provider_task_id=...)` | `src/octop_harness/media/http.py:20` |
| 超时与轮询 | `request_timeout_seconds=120.0`、`video_poll_interval_seconds=5.0`、`video_timeout_seconds=600.0` | `src/octop_harness/config/__init__.py:96`–`:98` |
| 成功判定 | `response.is_error == False` 且 `response.json()` 为 dict；业务错误由 `provider_payload_error` 分类 | `src/octop_harness/media/http.py:65`–`:76` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点 |
|---|---|---|---|
| `MediaManager.submit_image` / `submit_video` | `build_media_generation_tools` 构造的 `generate_image` / `generate_video` 工具 | `WF-03` 对话与工具执行 | `src/octop_harness/builtin/tools/media_generation.py:244` |
| `create_media_provider` / `create_media_manager` | `MediaGenerationConfig` 解析后的运行时装配 | 图装配 | `src/octop_harness/media/registry.py:22`、`:34` |
| `_request_json` | 三个 provider 的 `_submit_image` / `_submit_video` / `_poll_task` / `_cancel_task` | 全部出向 HTTP | `src/octop_harness/media/http.py:20` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 `METHOD Path` | 读写类型 | 幂等 / 重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `VolcengineMediaProvider._submit_image` | `POST /images/generations` | 写（生成） | 禁自动重试（由 MediaManager 控制） | `src/octop_harness/media/providers/volcengine.py:40` |
| 2 | `VolcengineMediaProvider._submit_video` | `POST /contents/generations/tasks` | 写（建任务） | 同上 | `src/octop_harness/media/providers/volcengine.py:89` |
| 3 | `VolcengineMediaProvider._poll_task` | `GET /contents/generations/tasks/{task_id}` | 读（轮询） | 间隔 5s、总 600s | `src/octop_harness/media/providers/volcengine.py:119` |
| 4 | `VolcengineMediaProvider._cancel_task` | `DELETE /contents/generations/tasks/{task_id}` | 写（取消） | 异常静默返回 | `src/octop_harness/media/providers/volcengine.py:151` |
| 5 | `DashScopeMediaProvider._submit_image` | `POST /services/aigc/multimodal-generation/generation` 或 `/services/aigc/text2image/image-synthesis` | 写 | 同上 | `src/octop_harness/media/providers/dashscope.py:44` |
| 6 | `DashScopeMediaProvider._submit_video` | `POST /services/aigc/video-generation/video-synthesis` | 写 | 同上 | `src/octop_harness/media/providers/dashscope.py:106` |
| 7 | `DashScopeMediaProvider._poll_task` | `GET /tasks/{task_id}` | 读 | 同上 | `src/octop_harness/media/providers/dashscope.py:162` |
| 8 | `MiniMaxMediaProvider._submit_image` | `POST /v1/image_generation` | 写 | 同上 | `src/octop_harness/media/providers/minimax.py:40` |
| 9 | `MiniMaxMediaProvider._submit_video` | `POST /v2/video_generation` | 写 | 同上 | `src/octop_harness/media/providers/minimax.py:81` |
| 10 | `MiniMaxMediaProvider._poll_task` | `GET /v2/query/video_generation/{task_id}` | 读 | 同上 | `src/octop_harness/media/providers/minimax.py:117` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 Volcengine Ark 图片（`src/octop_harness/media/providers/volcengine.py:40-87`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | `self.image_model` | 配置 `image_model` | `:46` |
| `prompt` | `str` | 必填 | — | `request.prompt` | `:47` |
| `response_format` | `str` | 必填 | `"b64_json"` | 常量 | `:48` |
| `watermark` | `bool` | 必填 | — | `request.watermark` | `:49` |
| `sequential_image_generation` | `str` | 必填 | `count > 1` 时 `"auto"`，否则 `"disabled"` | 条件字面量 | `:50` |
| `image` | `list[str]` | `if request.reference_images` | 不传该键 | `list(request.reference_images)` | `:52`–`:53` |
| `size` | `str` | `if _seedream_image_size(...)` 非空 | 不传该键 | Seedream 5 且像素 < 3686400 时强制升为 `"2K"` | `:54`–`:56`、`:161` |
| `seed` | `int` | `if request.seed is not None` | 不传该键 | 直传 | `:57`–`:58` |
| `sequential_image_generation_options.max_images` | `int` | `if count > 1` | 不传该键 | `request.count` | `:59`–`:60` |

返回解包：`payload["error"]` 非空 → `provider_payload_error`（`:63`）；`payload["data"]` 必须为非空 list（`:66`）；每行 `b64_json` 走 base64 解码（`validate=True`）或 `url` 走远端下载，产出 `RemoteArtifact(data/url, "image/png", "png")`（`:70`–`:84`）。

### 4.2 Volcengine Ark 视频（`src/octop_harness/media/providers/volcengine.py:89-149`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | `self.video_model` | 配置 | `:102` |
| `content` | `list[dict]` | 必填 | — | 首元素 `{"type":"text","text": request.prompt}`；首帧/尾帧/参考图由 `_image_content` 生成 `{"type":"image_url","image_url":{"url":...},"role":...}` | `:94`–`:99`、`:172` |
| `duration` | `int` | 必填 | — | `request.duration` | `:104` |
| `ratio` | `str` | 必填 | — | `request.aspect_ratio` | `:105` |
| `resolution` | `str` | 必填 | — | `request.resolution` | `:106` |
| `generate_audio` | `bool` | 必填 | — | `request.generate_audio` | `:107` |
| `watermark` | `bool` | 必填 | — | `request.watermark` | `:108` |
| `output_format` | `str` | 必填 | `"mp4"` | 常量 | `:109` |
| `seed` | `int` | `if request.seed is not None` | 不传该键 | 直传 | `:111`–`:112` |

返回解包：`created["id"]` 必须非空字符串，否则抛 `MediaGenerationError`（`:114`–`:116`）；轮询 `payload["status"]` 为 `succeeded` 时取 `content.video_url` 或 `content.file_url`（`:130`–`:139`），`failed`/`cancelled` 时 `generation_cancelled` 等错误码（`:140`–`:148`）。

### 4.3 DashScope Wan 图片/视频（`src/octop_harness/media/providers/dashscope.py:44-202`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | `self.image_model` / `video_model` | 配置 | `:66`、`:148` |
| `input.messages[0].role` | `str` | 多模态图片路径 | `"user"` | 常量 | `:70` |
| `input.messages[0].content[]` | `list[dict]` | 多模态图片 | — | 参考图 `{"image": url}` + 末尾 `{"text": request.prompt}` | `:63`–`:64` |
| `input.prompt` | `str` | 文生图路径 | — | `request.prompt` | `:93` |
| `parameters.n` | `int` | 必填 | `request.count` | 直传 | `:50` |
| `parameters.watermark` | `bool` | 必填 | `request.watermark` | 直传 | `:51` |
| `parameters.size` | `str` | `if request.size` | 不传该键 | `"X"`/`"x"` 替换为 `"*"` | `:53`–`:54` |
| `parameters.seed` | `int` | `if seed is not None` | 不传该键 | 直传 | `:55`–`:56` |
| `parameters.resolution` | `str` | 视频必填 | `request.resolution.upper()` | 大写化 | `:112` |
| `parameters.ratio` | `str` | 视频必填 | `request.aspect_ratio`；有首帧时 `"adaptive"` | 条件覆盖 | `:113`、`:124` |
| `parameters.duration` | `int` | 视频必填 | `request.duration` | 直传 | `:114` |
| `parameters.audio` | `bool` | `wan3.0-video` 分支 | — | `request.generate_audio` | `:125` |
| `input.media[]` | `list[dict]` | wan3.0 / wan2.7-i2v / wan2.7-r2v 分支 | — | `{"type":"first_frame"|"last_frame"|"reference_image","url":...}` | `:259`–`:274` |
| `X-DashScope-Async`（header） | `str` | 异步提交 | `"enable"` | 常量 | `:22`、`:101` |

返回解包：`output.task_id`（`_dashscope_task_id`，`:205`）；轮询读 `output.task_status`，`SUCCEEDED` 时视频取 `output.video_url`，图片取 `output.results[].url` 或 `output.choices[].message.content[].image`（`:181`–`:195`、`:224`、`:245`）；`FAILED`/`CANCELED`/`UNKNOWN` 抛错（`:196`–`:201`）。

### 4.4 MiniMax image-01 / H3（`src/octop_harness/media/providers/minimax.py:40-168`）

| 下游字典键路径 | 类型 | 必填条件 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | `self.image_model` / `video_model` | 配置 | `:46`、`:101` |
| `prompt` | `str` | 图片必填 | — | `request.prompt` | `:47` |
| `response_format` | `str` | 图片必填 | `"base64"` | 常量 | `:48` |
| `n` | `int` | 图片必填 | `request.count` | 直传 | `:49` |
| `prompt_optimizer` | `bool` | 图片必填 | `False` | 常量 | `:50` |
| `aigc_watermark` | `bool` | 必填 | `request.watermark` | 直传 | `:51`、`:106` |
| `subject_reference[].type` / `.image_file` | `str` | `if reference_images` | 不传该键 | 固定 `"character"` + 每张图 URL | `:53`–`:56` |
| `width` / `height` | `int` | `size` 匹配 `^(\d+)[xX](\d+)$` | 不传该键 | 正则分组转 int | `:57`–`:61` |
| `aspect_ratio` | `str` | `size` 在 `_IMAGE_RATIOS` 集合 | 不传该键 | 8 种比例之一 | `:62`–`:63` |
| `seed` | `int` | `if seed is not None` | 不传该键 | 直传 | `:66`–`:67` |
| `content[]` | `list[dict]` | 视频必填 | — | 文本块 + `_image_content` 图像块 | `:93`–`:98`、`:171` |
| `resolution` | `str` | 视频必填 | — | `_minimax_resolution` 归一为 `768P` / `2K` / `480P` | `:103`、`:175` |
| `duration` / `ratio` | `int` / `str` | 视频必填 | — | `ratio` 在有首尾帧时改为 `"adaptive"` | `:104`–`:105`、`:99` |

返回解包：`payload["base_resp"]["status_code"]` 非 `{None,0,"0"}` 抛错（`:70`–`:72`）；`payload["data"]["image_base64"]` / `["image_urls"]`（`:151`–`:168`）；视频提交读 `payload["task_id"]`（`:109`）；轮询读 `payload["task"]["status"]` 与 `task.content.url`（`:128`–`:138`）。

### 4.5 统一错误分类（`src/octop_harness/media/http.py:190-298`）

| 下游错误特征 | 本仓 `MediaGenerationError.code` | `category` / `remediation` | 行号 |
|---|---|---|---|
| HTTP 401 或 `invalid api key`/`unauthorized`/`1004`/`2049` | `credential_invalid` | `authentication` / `configure_credentials` | `:200`–`:214` |
| HTTP 422 或 `unsafe`/`safety`/`moderation`/`1026` | `content_rejected` | `safety` / `adjust_prompt` | `:215`–`:238` |
| HTTP 429 或 `rate limit`/`1002` | `rate_limited` | `rate_limit` / `retry_later` | `:239`–`:252` |
| HTTP 402 或 `insufficient`/`balance`/`quota`/`1008` | `quota_exhausted` | `quota` / `check_billing` | `:253`–`:264` |
| HTTP 403/404 或 `model not found`/`not activated` | `model_access_required` / `model_not_found` | `authorization` / `configure_model` | `:265`–`:278` |
| HTTP >= 500 | `provider_unavailable` | `retry_later` | `:279`–`:291` |
| `httpx.TimeoutException` | `provider_timeout` | `retry_later`，`model_instruction` 禁止模型手工重试 | `:40`–`:52` |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/media/providers/volcengine.py` | `VolcengineMediaProvider:28` | 本页契约表与调用树 |
| `src/octop_harness/media/providers/dashscope.py` | `DashScopeMediaProvider:32` | 本页契约表与调用树 |
| `src/octop_harness/media/providers/minimax.py` | `MiniMaxMediaProvider:28` | 本页契约表与调用树 |
| `src/octop_harness/media/models.py` | `ImageGenerationRequest:15` | 本页契约表与调用树 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增 provider**：实现 `MediaGenerationProvider`（`src/octop_harness/media/base.py:28`）子类 → 在 `src/octop_harness/media/registry.py:22` 的 `create_media_provider` 增加分支 → 扩展 `src/octop_harness/config/__init__.py:51` 的 `MediaProviderName` 字面量与 `_MEDIA_PROVIDER_DEFAULTS`（`:55`）→ 补 `tests/test_media_generation.py`。
- **改请求字典键**：必须同步本文第 4 节对应表、`src/octop_harness/media/models.py:15` 的 `ImageGenerationRequest` / `:27` 的 `VideoGenerationRequest`、`src/octop_harness/builtin/tools/media_generation.py:43` 的 `GenerateImageInput` / `:83` 的 `GenerateVideoInput` 以及 [参数组装映射](../topology-and-mapping.md)。
- **特殊协议陷阱**：DashScope 异步提交必须带 `X-DashScope-Async: enable` header；`size` 分隔符用 `*` 而非 `x`；MiniMax 的 `resolution` 大写且仅支持有限枚举；Volcengine Seedream 5 图片尺寸低于 3686400 像素会被强制升到 `2K`（`src/octop_harness/media/providers/volcengine.py:24`）；所有超时错误都带「不要手工重试」的 `model_instruction`，避免重复生成计费。
- **必跑单测**：`pytest tests/test_media_generation.py tests/test_media_tools.py tests/test_media_offload_middleware.py`；错误分类断言见 [错误码字典](../../contracts/error-codes.md)。
