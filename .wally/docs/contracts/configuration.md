---
kind: config-dict
scope: configuration
status: draft
origin: generated
source_paths: [src/octop_harness/config/env.py, src/octop_harness/config/__init__.py, src/octop_harness/middleware/memory.py, src/octop_harness/middleware/checkpoint_backup.py, src/octop_harness/middleware/summarization_limits.py, src/octop_harness/protocols/langgraph.py, src/octop_harness/backends/cube_sandbox.py, src/octop_harness/providers/provider_template.json, src/octop_harness/runtime_env.py, Makefile, .github/workflows/release.yml]
symbols: [detect_providers_from_env, HarnessAgentConfig, checkpoint_retention_policy, checkpoint_backup_policy_from_env, summary_fallback_keep, _parse_durability, _parse_backup_mode, load_provider_templates, is_protected_env_key]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, contracts/error-codes.md]
---

# 配置项、环境变量与动态开关全集

全仓 100% 扫描 `os.environ` / `os.getenv` / `api_key_env` 得到的 57 个具名环境变量、1 组动态命名模式、配置 dataclass 字段与运行时策略开关；配置键、默认值与覆盖优先级全部取源码字面。

## 1. 配置覆盖优先级链

`单次请求显式参数（ChatRequest.configurable）` > `进程环境变量（os.getenv / api_key_env）` > `config.json 持久化配置` > `代码硬编码默认值`。解析入口：`src/octop_harness/config/env.py:133`（环境变量→providers）、`src/octop_harness/cli/config/loader.py:13`（文件+注入）、`src/octop_harness/request.py:115`（请求级覆盖）。

## 2. 进程环境变量全集（100% 扫描 `getenv` / `environ`）

### 2.1 Provider / 模型凭据与端点（`config/env.py`、`config/__init__.py`）

| 环境变量名 | 类型 | 代码默认值 | 必填 | 控制行为 | 读取锚点 |
|---|---|---|---|---|---|
| `OPENAI_API_KEY` | `str` | `""` | 否 | OpenAI 回退 provider 的凭据 | `src/octop_harness/config/env.py:90` |
| `OPENAI_BASE_URL` | `str` | `https://api.openai.com/v1` | 否 | OpenAI 回退端点 | `src/octop_harness/config/env.py:93` |
| `OPENAI_MODEL_NAME` | `str` | 无 | 否 | 与 `HARNESS_DEFAULT_MODEL` 二选一，拼成 `openai/{name}` | `src/octop_harness/config/env.py:118` |
| `HARNESS_DEFAULT_MODEL` | `str` | 无 | 否 | 全局默认模型引用 | `src/octop_harness/config/env.py:116` |
| `HARNESS_PROVIDER_<NAME>_API_KEY` | `str` | 无 | 否 | 正则 `^HARNESS_PROVIDER_([A-Z0-9]+)_API_KEY$` 动态发现 provider | `src/octop_harness/config/env.py:13`、`:71`–`:75` |
| `HARNESS_PROVIDER_<NAME>_BASE_URL` | `str` | `""`（回退 preset.base_url） | 否 | 该 provider 端点 | `src/octop_harness/config/env.py:77` |
| `HARNESS_PROVIDER_<NAME>_PROTOCOL` | `str` | `"openai"` | 否 | 只允许 `openai`/`anthropic`/`bedrock` | `src/octop_harness/config/env.py:78`、`:40` |
| `ARK_API_KEY` / `DASHSCOPE_API_KEY` / `MINIMAX_API_KEY` | `str` | 无 | 媒体生成时必填 | 三家媒体 provider 默认 `api_key_env` | `src/octop_harness/config/__init__.py:57`、`:63`、`:69` |
| `MediaProviderConfig.api_key_env` | `str` | 按 provider 默认 | 否 | 可由宿主覆盖为任意环境变量名 | `src/octop_harness/config/__init__.py:89`、`:126` |

`providers/provider_template.json` 中 41 条 preset 的 `api_key_env` 全集（省略空值项）：`TENCENT_CODING_PLAN_API_KEY`、`TENCENT_TOKENHUB_API_KEY`、`TENCENT_TOKEN_PLAN_API_KEY`、`TENCENT_TOKEN_PLAN_ENTERPRISE_API_KEY`、`TENCENT_HY_TOKEN_PLAN_API_KEY`、`TENCENT_HAI_API_KEY`、`DEEPSEEK_API_KEY`、`MIMO_API_KEY`、`MODELSCOPE_API_KEY`、`OPENAI_API_KEY`、`ANTHROPIC_API_KEY`、`GEMINI_API_KEY`、`GROQ_API_KEY`、`OPENROUTER_API_KEY`、`MOONSHOT_API_KEY`、`MINIMAX_API_KEY`、`IFLYTEK_ASTRON_TOKEN_PLAN_API_KEY`、`OPENCODE_API_KEY`、`SILICON_API_KEY`、`VOLCES_API_KEY`、`ZHIPU_API_KEY`（`src/octop_harness/config/env.py:99` 逐 preset 读取）。

### 2.2 联网搜索（`builtin/tools/web_search/`）

| 环境变量名 | 默认值 | 控制行为 | 读取锚点 |
|---|---|---|---|
| `TAVILY_API_KEY` | 无 | Tavily 工具可用 | `src/octop_harness/builtin/tools/web_search/tavily.py:38` |
| `BRAVE_API_KEY` | 无 | Brave 工具可用 | `src/octop_harness/builtin/tools/web_search/brave.py:33` |
| `DEEPSEEK_API_KEY` | 无 | DeepSeek Search 工具可用 | `src/octop_harness/builtin/tools/web_search/deepseek.py:47` |
| `GOOGLE_API_KEY` / `GOOGLE_CSE_ID` | 无 | Google CSE 需两者齐全 | `src/octop_harness/builtin/tools/web_search/google.py:33`–`:34` |
| `MOONSHOT_API_KEY` | 无 | Kimi 合成答案工具 | `src/octop_harness/builtin/tools/web_search/kimi.py:32` |
| `TENCENTCLOUD_WSA_APIKEY` | 无 | Yuanbao SearchPro | `src/octop_harness/builtin/tools/web_search/yuanbao.py:158` |
| `YDC_API_KEY` | 无 | You.com 带 KEY 端点并进入 `auto` 策略 | `src/octop_harness/builtin/tools/web_search/you.py:69`、`src/octop_harness/builtin/tools/web_search/_registry.py:110` |
| `YOU_SEARCH_TIMEOUT` | `30` | You.com 超时秒数 | `src/octop_harness/builtin/tools/web_search/you.py:18` |
| `SEARCHFREE_TIMEOUT` | `30` | SearchFree 超时秒数 | `src/octop_harness/builtin/tools/web_search/searchfree.py:20` |
| `SEARCHFREE_ENDPOINT` | `https://searchfree.site/api/search` | SearchFree 端点覆盖 | `src/octop_harness/builtin/tools/web_search/searchfree.py:21` |

### 2.3 检查点、记忆与摘要（`middleware/`、`protocols/`）

| 环境变量名 | 默认值 | 允许取值 / 行为 | 读取锚点 |
|---|---|---|---|
| `OCTOP_CHECKPOINT_RETENTION` | 开（`_env_flag(default=True)`） | `0/false/off/no` 关闭保留 | `src/octop_harness/middleware/memory.py:170` |
| `OCTOP_CHECKPOINT_KEEP_LAST` | `20`（`_DEFAULT_CHECKPOINT_KEEP_LAST`） | 正整数，覆盖保留条数 | `src/octop_harness/middleware/memory.py:134`、`:172`、`:174` |
| `OCTOP_CHECKPOINT_KEEP_DAYS` | 无 | 正整数，按天保留 | `src/octop_harness/middleware/memory.py:173` |
| `OCTOP_CHECKPOINT_VACUUM` | 关 | 开启且可回收 ≥32MB 时增量 vacuum | `src/octop_harness/middleware/memory.py:189`、`:281` |
| `OCTOP_CHECKPOINT_BACKUP_BEFORE_PRUNE` | `first` | `first`/`always`/`off`；legacy `1`/`true`/`on`/`yes` 等价 `always` | `src/octop_harness/middleware/checkpoint_backup.py:24`、`:49`、`:76` |
| `OCTOP_CHECKPOINT_BACKUP_KEEP_DAYS` | `7` | `0` 表示永久保留 | `src/octop_harness/middleware/checkpoint_backup.py:25`、`:61`、`:77` |
| `OCTOP_CHECKPOINT_DURABILITY` | `exit` | LangGraph `durability` 模式 | `src/octop_harness/protocols/langgraph.py:22`、`:191` |
| `OCTOP_SUMMARY_FALLBACK_KEEP` | `20` | 摘要兜底保留消息数；非法值 WARNING 后回默认 | `src/octop_harness/middleware/summarization_limits.py:36`、`:39`、`:45` |

### 2.4 沙箱、桌面与运行时环境

| 环境变量名 | 默认值 | 控制行为 | 读取锚点 |
|---|---|---|---|
| `CUBE_API_URL` / `E2B_API_URL` | 无（依次回退） | CubeSandbox 端点 | `src/octop_harness/backends/cube_sandbox.py:115` |
| `CUBE_PROXY_NODE_IP` | 无 | 原生 SDK 隧道代理 IP | `src/octop_harness/backends/cube_sandbox.py:121` |
| `OCTOP_CUBESANDBOX_LOCK_DSN` | 无 | 托管 CubeSandbox 跨主机锁 DSN，缺失抛 `ValueError` | `src/octop_harness/backends/cube_sandbox.py:144`–`:146` |
| `DISPLAY` | 无 | Linux 虚拟显示判定 | `src/octop_harness/builtin/tools/desktop_screenshot.py:114` |
| `LOCALAPPDATA` | `~/AppData/Local` | Windows 日志目录解析 | `src/octop_harness/runtime_env.py:159` |
| `is_protected_env_key` 白名单 | — | 合并环境时保护宿主敏感键不外泄 | `src/octop_harness/runtime_env.py:63` |

### 2.5 内置技能脚本与发布流程

| 环境变量名 | 默认值 | 控制行为 | 读取锚点 |
|---|---|---|---|
| `GITHUB_TOKEN` / `GH_TOKEN` | 无 | watchers 技能拉 GitHub | `src/octop_harness/builtin/skills/en/watchers/scripts/watch_github.py:102` |
| `WATCHER_STATE_DIR` | 无 | watchers 状态目录覆盖 | `src/octop_harness/builtin/skills/en/watchers/scripts/_watermark.py:33` |
| `HARNESS_WORKSPACE_DIR` | `os.getcwd()` | watchers 工作区定位 | `src/octop_harness/builtin/skills/en/watchers/scripts/_watermark.py:37` |
| `API_BASE_URL` / `API_TOKEN` / `API_TIMEOUT_SECONDS` | `https://api.example.com` / 无 / `20` | fastmcp 示例模板 | `src/octop_harness/builtin/skills/en/fastmcp/templates/api_wrapper.py:11`–`:13` |
| `SQLITE_PATH` / `SQLITE_MAX_ROWS` | `./app.db` / `200` | fastmcp 数据库示例 | `src/octop_harness/builtin/skills/en/fastmcp/templates/database_server.py:12`–`:13` |
| `PYPI_TOKEN` / `PYPI_REPO` | 空 / `pypi` | `make publish` 上传凭据与仓库 | `Makefile:19`–`:20` |
| `PYPI_API_TOKEN` | secret | Release workflow 发布 | `.github/workflows/release.yml:69` |
| `SKIP_PRECOMMIT` | 未设置 | 设为 `1` 跳过 pre-commit（紧急用） | `Makefile:139` |

## 3. 动态运行时 / 单实例策略开关表

| 所属配置域 | 配置键 | 类型 | 默认值 | 允许取值范围 | 生效时机 | 锚点 |
|---|---|---|---|---|---|---|
| `HarnessAgentConfig` | `protocol` | `str` | `"langgraph"` | `langgraph`/`openai`/`mcp` | 图编译 | `src/octop_harness/config/__init__.py:623` |
| `HarnessAgentConfig` | `memory_recall_inject_enabled` | `bool` | 开 | `True/False` | 关闭自动召回但保留工具 | `README.md:143` |
| `HarnessAgentConfig` | `summarization_trigger` / `_keep` / `_trim_tokens` | `str`/`str`/`int` | deepagents 默认 85% / 10% | — | 上下文溢出前 | `README.md:170`–`:177` |
| `HarnessAgentConfig` | `summarization_enabled` | `bool` | `True` | `False` 关自动触发但中间件仍装 | 图编译 | `README.md:174` |
| `HarnessAgentConfig` | `manual_document_policy` | `str` | `"auto"` | `auto`/`user`/`agent` | 系统提示编译 | `README.md:104`–`:107` |
| `HarnessAgentConfig` | `memory_extract_max_tokens` | `int` | `2048` | — | 候选/情节抽取预算 | `README.md:161` |
| `HarnessAgentConfig` | `memory_aux_light_timeout_s` / `heavy_timeout_s` | `float` | 内置 | `30`–`3600` | 每请求超时 | `README.md:162` |
| `HarnessAgentConfig` | `memory_aux_max_retries` / `retry_backoff_s` | `int`/`float` | `2` / `1` | `0`–`10` / 上限 `60` | 仅 transient HTTP | `README.md:163`–`:165` |
| `HarnessAgentConfig` | `memory_aux_thinking` | `str` | `"auto"` | `auto`/`off`/`on` | Qwen3/QwQ 模型 | `README.md:179` |
| `HarnessAgentConfig` | `peer_invoke_mode` | `Literal` | `"both"` | `sync`/`async`/`both` | team 工具挂载 | `src/octop_harness/config/__init__.py:713` |
| `HarnessAgentConfig` | `tool_search_mode` | `str` | `"client"` | `client`/`native`/`eager` | 渐进工具加载 | `README.md:371` |
| `HarnessAgentConfig` | `web_search_tools` | `bool`/`str`/`Iterable[str]` | `False` | `True`/`auto`/`all`/显式列表 | 工具目录构建 | `src/octop_harness/builtin/tools/web_search/_registry.py:123` |
| `HarnessAgentConfig` | `ask_user_enabled` | `bool` | `True` | 无人值守关 | 图编译 | `src/octop_harness/config/__init__.py:694` |
| `SecurityPolicy` | `pii_strategy` / `pii_enabled` | `str`/`bool` | `"mask"` / `True` | `block`/`redact`/`mask`/`hash` | `apply_to_config` | `src/octop_harness/security/models.py:76` |
| `SecurityPolicy` | `tool_guard_mode` | `str` | `"warn"` | `block`/`warn`/`require_approval` | `apply_to_config` | `src/octop_harness/security/models.py:97` |
| `SecurityPolicy` | `skill_scan.mode` | `str` | `"warn"` | `off`/`warn`/`block` | 技能安装 | `src/octop_harness/security/models.py:89` |
| `config.json`（CLI） | `cli.theme` / `cli.stream` | `str`/`bool` | `"dark"` / `True` | — | REPL 启动 | `src/octop_harness/cli/commands/init_cmd.py:123` |

## 4. 下游服务端点与凭据安全规则

| 下游目标 | 地址/模型配置来源 | 凭据存储与脱敏规则 | 未配置时的默认回退行为 | 锚点 |
|---|---|---|---|---|
| LLM provider | `ProviderConfig.base_url` / preset JSON | `api_key` 带 `repr=False`；`agent show` 掩码；PII 中间件默认 mask | `detect_providers_from_env` 自动推导；无 provider 构造 Agent 抛 `ValueError` | `src/octop_harness/config/__init__.py:88`、`src/octop_harness/cli/commands/agent_cmd.py:125`、`src/octop_harness/agent.py:1440` |
| 媒体生成 | `_MEDIA_PROVIDER_DEFAULTS`（`src/octop_harness/config/__init__.py:55`） | `resolve_api_key()` 抛错但不回显值 | 抛 `credential_missing` 分类错误 | `src/octop_harness/config/__init__.py:126`、`src/octop_harness/media/http.py:83` |
| 对象存储 / Postgres | spec dict 字段 | 异常信息不回显密码（`src/octop_harness/backends/postgres.py:62`） | 缺可选 SDK → 带安装提示的 ImportError | `src/octop_harness/backends/postgres.py:89`、`src/octop_harness/backends/__init__.py:533` |
| 联网搜索 | 内置常量端点 + `SEARCHFREE_ENDPOINT` 覆盖 | 工具返回 `Error: ` 文本不含密钥 | `searchfree` 零配置兜底 | `src/octop_harness/builtin/tools/web_search/searchfree.py:21`、`src/octop_harness/builtin/tools/web_search/_registry.py:101` |
| Langfuse | `LangfuseConfig.host/public_key/secret_key` | 指纹只用于比较，不写日志 | `configured=False` 时不挂 callbacks | `src/octop_harness/observability/langfuse.py:26`、`:86` |

环境变量到 provider 的转换规则见 [LLM 服务商下游](../integrations/downstream/llm-providers.md)，构建与发布命令见 [部署与运行时](../operations/deployment-and-runtime.md)。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/providers/provider_template.json` | `文件级配置（.json）` | 本页契约表与调用树 |

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `configuration` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
