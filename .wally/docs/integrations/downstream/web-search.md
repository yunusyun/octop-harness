---
kind: downstream-contract
scope: web-search
status: draft
origin: generated
source_paths: [src/octop_harness/builtin/tools/web_search/_registry.py, src/octop_harness/builtin/tools/web_search/deepseek.py, src/octop_harness/builtin/tools/web_search/yuanbao.py, src/octop_harness/builtin/tools/web_search/you.py, src/octop_harness/builtin/tools/web_search/searchfree.py, src/octop_harness/builtin/tools/web_search/tavily.py, src/octop_harness/builtin/tools/web_search/brave.py, src/octop_harness/builtin/tools/web_search/google.py, src/octop_harness/builtin/tools/web_search/kimi.py]
symbols: [load_web_search_tools, WEB_SEARCH_PROVIDERS, deepseek_search, yuanbao_search, you_search, searchfree_search, tavily_search, brave_search, google_search, kimi_search]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：联网搜索（8 家适配）

`builtin/tools/web_search/` 把 8 家检索/问答服务封装成 LangChain `@tool`，由 `_registry.py` 的 `WEB_SEARCH_PROVIDERS` 按环境变量或策略装载（`src/octop_harness/builtin/tools/web_search/_registry.py:92`）。工具统一返回**模型可见的字符串**：成功为 JSON 数组字符串，失败为 `Error: ` 前缀纯文本，不抛异常。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装目录 | `src/octop_harness/builtin/tools/web_search/` | 8 个 adapter + 1 个 registry |
| 底层传输底座 | `httpx.AsyncClient`（6 家直连）/ `langchain_tavily` / `langchain_community` / `openai` SDK | `src/octop_harness/builtin/tools/web_search/deepseek.py:69`、`src/octop_harness/builtin/tools/web_search/tavily.py:43`、`src/octop_harness/builtin/tools/web_search/brave.py:38`、`src/octop_harness/builtin/tools/web_search/kimi.py:37` |
| 装载策略 | `False`=不装载；`True`/`"auto"`=按环境变量齐全度装载；`"all"`=无条件全装；`Iterable[str]`=显式列表 | `src/octop_harness/builtin/tools/web_search/_registry.py:123`–`src/octop_harness/builtin/tools/web_search/_registry.py:162` |
| 公共成功判定 | `response.status_code < 400` 且 `response.json()` 可解析且含预期结果键 | `src/octop_harness/builtin/tools/web_search/deepseek.py:81`、`src/octop_harness/builtin/tools/web_search/yuanbao.py:118` |
| 公共请求信封 | 各 adapter 独立 JSON body + `Authorization: Bearer {api_key}`（或 SDK 内部信封） | `src/octop_harness/builtin/tools/web_search/deepseek.py:72`、`src/octop_harness/builtin/tools/web_search/yuanbao.py:169` |
| 默认超时 | `DEFAULT_TIMEOUT = 30.0`（DeepSeek/Yuanbao/SearchFree/You 环境变量可覆盖） | `src/octop_harness/builtin/tools/web_search/deepseek.py:12`、`src/octop_harness/builtin/tools/web_search/searchfree.py:20`、`src/octop_harness/builtin/tools/web_search/you.py:18` |
| 零配置兜底 | `searchfree` 的 required env 为空元组，`auto` 策略下永远可用 | `src/octop_harness/builtin/tools/web_search/_registry.py:101` |
| `you` 的 auto 门槛 | `_AUTO_REQUIRED_ENV = {"you": ("YDC_API_KEY",)}` | `src/octop_harness/builtin/tools/web_search/_registry.py:110` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装/装载点 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点 |
|---|---|---|---|
| `load_web_search_tools` | `HarnessAgent` 图装配 | 工具目录构建 | `src/octop_harness/agent.py:33` |
| `WEB_SEARCH_PROVIDERS` | `load_web_search_tools` 按策略迭代 | 配置 `web_search_tools` | `src/octop_harness/builtin/tools/web_search/_registry.py:134` |
| 各 `@tool` 函数 | DeepAgents ToolNode（LLM 按真实名调用） | `WF-03` 对话与工具执行 | `src/octop_harness/protocols/langgraph.py:178` |

## 3. 封装方法总清单

| 序号 | 工具函数签名 | 下游目标命令字 / `METHOD Path` | 必需环境变量 | 超时 / 重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `tavily_search(query, max_results=5, search_depth="basic", include_answer=True)` | SDK `TavilySearch.ainvoke({"query": query})` | `TAVILY_API_KEY` | SDK 默认 | `src/octop_harness/builtin/tools/web_search/tavily.py:17` |
| 2 | `brave_search(query, count=5)` | SDK `BraveSearch.run(query)`（线程池卸载） | `BRAVE_API_KEY` | SDK 默认 | `src/octop_harness/builtin/tools/web_search/brave.py:18` |
| 3 | `deepseek_search(query, count=5, need_content=False, ori_question=None)` | `POST https://api.deepseek.com/v1/tools/search` | `DEEPSEEK_API_KEY` | 30s，无重试 | `src/octop_harness/builtin/tools/web_search/deepseek.py:26` |
| 4 | `google_search(query, num_results=5)` | SDK `GoogleSearchAPIWrapper.results(query, num_results)` | `GOOGLE_API_KEY` + `GOOGLE_CSE_ID` | SDK 默认 | `src/octop_harness/builtin/tools/web_search/google.py:18` |
| 5 | `kimi_search(query)` | SDK `chat.completions.create(model="moonshot-v1-128k", ...)` | `MOONSHOT_API_KEY` | SDK 默认 | `src/octop_harness/builtin/tools/web_search/kimi.py:18` |
| 6 | `yuanbao_search(query, max_results=10)` | `POST https://api.wsa.cloud.tencent.com/SearchPro` | `TENCENTCLOUD_WSA_APIKEY` | 30s，无重试 | `src/octop_harness/builtin/tools/web_search/yuanbao.py:142` |
| 7 | `searchfree_search(query, max_results=5, search_depth="basic")` | `POST https://searchfree.site/api/search` | 无 | `SEARCHFREE_TIMEOUT` 默认 30s | `src/octop_harness/builtin/tools/web_search/searchfree.py:28` |
| 8 | `you_search(query, max_results=5)` | `GET api.you.com/v1/agents/search` 或 `POST ydc-index.io/v1/search` | 无（`YDC_API_KEY` 提升额度） | `YOU_SEARCH_TIMEOUT` 默认 30s | `src/octop_harness/builtin/tools/web_search/you.py:53` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 DeepSeek Search（`src/octop_harness/builtin/tools/web_search/deepseek.py:26-91`）

#### A. 发往下游的组装字典表

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `query` | `str` | 必填 | — | `query.strip()`；空或 >128 字符直接返回错误串 | `:51`、`:58` |
| `count` | `int` | 必填 | `5` | 校验 `1 <= count <= 50` | `:54`、`:59` |
| `need_content` | `bool` | 必填 | `False` | 工具入参直传 | `:60` |
| `ori_question` | `str` | `if ori_question is not None` | 不传该键 | `strip()` 后校验 1..128 字符 | `:62`–`:66` |
| `Authorization`（header） | `str` | 必填 | `Bearer {api_key}` | `os.getenv("DEEPSEEK_API_KEY")` | `:73` |
| `Content-Type`（header） | `str` | 必填 | `application/json` | 常量 | `:74` |

#### B. 下游返回字典与解包规则

| 下游返回键路径 | 类型 | 提取 / 判空兜底规则 | 解包行号 |
|---|---|---|---|
| `results` | `list` | `body.get("results")`；非 list → `"Error: DeepSeek Search returned an invalid response."`；空 → `"No results found."` | `:88`–`:91` |
| 结果数组元素 | `dict` | 整体 `json.dumps(results, ensure_ascii=False)` 交模型 | `:91` |

#### C. 错误码拦截与翻译

| 下游条件 | 本仓返回值 | 行号 |
|---|---|---|
| 缺少 `DEEPSEEK_API_KEY` | `"Error: DEEPSEEK_API_KEY environment variable is not set."` | `:49` |
| HTTP 401 / 402 / 429 | 认证失败 / 余额不足 / 限流三条固定文案（`_http_error`） | `:15`–`:22` |
| `httpx.HTTPError` | `"Error: DeepSeek Search request failed: {exc}"` | `:79` |

### 4.2 Yuanbao SearchPro（`src/octop_harness/builtin/tools/web_search/yuanbao.py:142-174`）

#### A. 发往下游的组装字典表

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `Query` | `str` | 必填 | — | `strip()`；UTF-8 字节数上限 `_QUERY_MAX_BYTES = 1500` | `:107`–`:110`、`:170` |
| `Cnt` | `int` | 必填 | `10` | `_snap_cnt` 把请求数向上吸附到 `(10,20,30,40,50)` | `:22`、`:25`、`:170` |
| `Authorization`（header） | `str` | 必填 | `Bearer {api_key}` | `TENCENTCLOUD_WSA_APIKEY` | `:169` |

#### B. 下游返回字典与解包规则

| 下游返回键路径 | 类型 | 提取 / 判空兜底规则 | 解包行号 |
|---|---|---|---|
| `Response.Error.Code` | `str` | `_known_ERRORS` 映射 5 类业务码；未知则拼 `Code: Message` | `:34`–`:63` |
| `Response.Pages` | `list[str|dict]` | 字符串元素先 `json.loads`，非 dict 跳过 | `:66`–`:85` |
| `Response.Msg` | `str` | 作为无结果时的提示 `hint` | `:71` |
| 页字段 `title/url/passage/site/date/score/content` | `any` | `_slim` 映射为 `{title,url,snippet,site,date,score}`，`content` 兜底 `snippet` | `:88`–`:103` |

#### C. 错误码拦截与翻译

| 下游错误码 / 条件 | 本仓返回值 | 行号 |
|---|---|---|
| `UnauthorizedOperation` / `AuthFailure` | 认证失败，检查 `TENCENTCLOUD_WSA_APIKEY` | `:35`–`:36` |
| `ResourceNotFound` / `ResourceUnavailable` / `RequestLimitExceeded` | 未开通 / 欠费不可用 / 限流 | `:37`–`:39` |
| HTTP 401/403、>=400、非 JSON | 固定错误串 | `:119`–`:126` |

### 4.3 You.com（`src/octop_harness/builtin/tools/web_search/you.py:53-98`）与 SearchFree（`src/octop_harness/builtin/tools/web_search/searchfree.py:28-74`）

| 方法 | 请求字典 / 参数（含条件分支） | 返回解包键 | 锚点 |
|---|---|---|---|
| `you_search` 免费通道 | `GET` params `{"query": query, "count": count}`；headers `{"User-Agent": "youdotcom-integration/tencentcloud-octop-harness", "Accept": "application/json"}` | `results.web[]` → `{title, url, description, snippets, page_age?}` | `:70`、`:77`、`:30`–`:49` |
| `you_search` 带 KEY | `POST` json `{"query": query, "count": count}`；headers 追加 `X-API-Key`；端点 `https://ydc-index.io/v1/search` | 同上，`_web_hits` 截断到 `count` | `:74`–`:75`、`:97` |
| `you_search` 429 | 读取 `Retry-After` 响应头拼提示；免费额度提示 100 次/天 | 返回错误串 | `:82`–`:87` |
| `searchfree_search` | `POST` json `{"query": query, "max_results": max_results, "search_depth": search_depth}`；端点可被 `SEARCHFREE_ENDPOINT` 覆盖 | `{"results": [...]}` 扁平化；否则原样返回 body | `:49`–`:53`、`:71`–`:74` |

### 4.4 SDK 型适配器（Tavily / Brave / Google / Kimi）

| 方法 | 组装的 SDK 参数字典 | 返回解包 | 锚点 |
|---|---|---|---|
| `tavily_search` | `TavilySearch(max_results, search_depth, include_answer, api_key)` + `ainvoke({"query": query})` | `str` 直接返回；否则 `json.dumps(result, ensure_ascii=False)` | `src/octop_harness/builtin/tools/web_search/tavily.py:51`–`:60` |
| `brave_search` | `BraveSearch.from_api_key(api_key=..., search_kwargs={"count": count})` + `run(query)` | 同上 | `src/octop_harness/builtin/tools/web_search/brave.py:46`–`:53` |
| `google_search` | `GoogleSearchAPIWrapper(google_api_key, google_cse_id, k=num_results)` + `results(query, num_results=...)` | 空 → `"No results found."` | `src/octop_harness/builtin/tools/web_search/google.py:49`–`:60` |
| `kimi_search` | `AsyncOpenAI(api_key=..., base_url="https://api.moonshot.cn/v1")`；`chat.completions.create(model="moonshot-v1-128k", messages=[{"role":"user","content":query}], tools=[{"type":"web_search"}], temperature=0.3)` | `choices[0].message.content or "No answer returned."` | `src/octop_harness/builtin/tools/web_search/kimi.py:41`–`:53` |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/builtin/tools/web_search/deepseek.py` | `_http_error:15` | 本页契约表与调用树 |
| `src/octop_harness/builtin/tools/web_search/yuanbao.py` | `_snap_cnt:25` | 本页契约表与调用树 |
| `src/octop_harness/builtin/tools/web_search/you.py` | `_web_hits:30` | 本页契约表与调用树 |
| `src/octop_harness/builtin/tools/web_search/searchfree.py` | `searchfree_search:28` | 本页契约表与调用树 |
| `src/octop_harness/builtin/tools/web_search/tavily.py` | `tavily_search:17` | 本页契约表与调用树 |
| `src/octop_harness/builtin/tools/web_search/brave.py` | `brave_search:18` | 本页契约表与调用树 |
| `src/octop_harness/builtin/tools/web_search/google.py` | `google_search:18` | 本页契约表与调用树 |
| `src/octop_harness/builtin/tools/web_search/kimi.py` | `kimi_search:18` | 本页契约表与调用树 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增搜索 provider**：在 `src/octop_harness/builtin/tools/web_search/` 写 `@tool` 模块，在 `src/octop_harness/builtin/tools/web_search/_registry.py:92` 的 `WEB_SEARCH_PROVIDERS` 注册 `(required_env_tuple, lazy_loader)`，如需 auto 门槛补 `_AUTO_REQUIRED_ENV`（`:110`）；缺注册则 `load_web_search_tools` 的显式列表分支会抛 `ValueError`（`:145`）。
- **改请求字典键**：同步本文第 4 节表格、`tests/test_web_search_tools.py` 的 Mock 断言与 [错误码字典](../../contracts/error-codes.md) 的 `Error: ` 文案清单；Yuanbao 的 `Cnt` 只允许 10/20/30/40/50，擅自改 `_CNT_CHOICES` 会被下游拒绝。
- **特殊协议陷阱**：Kimi 的 `{"type": "web_search"}` 是 Moonshot 私有扩展，非 OpenAI 标准 schema，源码用 `cast(Any, ...)` 绕过 mypy（`src/octop_harness/builtin/tools/web_search/kimi.py:45`）；DeepSeek `ori_question` 与 `query` 都有 128 字符上限；SearchFree 是第三方公共端点，源码注释明确要求遵守 fair-use，不得作为唯一生产搜索后端（`src/octop_harness/builtin/tools/web_search/searchfree.py:8`）。
- **必跑单测**：`pytest tests/test_web_search_tools.py`；策略校验用例覆盖 `auto` / `all` / 显式列表 / 缺环境变量的 `RuntimeError`（`src/octop_harness/builtin/tools/web_search/_registry.py:156`）。
- **关联文档**：8 家适配器在全局拓扑中的位置见 [上下游集成总览](../index.md)，凭据类环境变量全集见 [配置手册](../../contracts/configuration.md)，工具名到字典键的映射见 [参数组装映射](../topology-and-mapping.md)。
