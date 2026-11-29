---
kind: operations
scope: pitfalls-and-adr
status: draft
origin: generated
source_paths: [src/octop_harness/middleware/bootstrap.py, src/octop_harness/backends/s3_backend.py, src/octop_harness/middleware/peer.py, src/octop_harness/middleware/model_router.py, src/octop_harness/llm/invoke_helpers.py, src/octop_harness/config/__init__.py, src/octop_harness/memory/llm_client.py, src/octop_harness/subagents/loader.py, src/octop_harness/backends/obs_backend.py, src/octop_harness/agent.py]
symbols: [bootstrap_marker_exists, S3CompatBackend, S3CompatConfig, TeamMiddleware, _content_has_non_text, _supports_openai_response_format, _patched_summarization_factory, rewrite_legacy_windows_fs_path]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/boundary.md, operations/dev-and-test.md]
---

# 关键架构决策（ADR）、修改高危雷区与存量死路径警示

汇总决定本仓代码结构的硬性设计权衡、修改时极易误踩的隐式耦合，以及**源码中仍存在但主链路已不再挂载/仅作历史兼容**的函数与别名——防止 Agent 搜到同名符号后改错地方，导致改动在运行态完全不生效。

## 1. 核心架构决策与不可违背的工程约束（Key ADRs）

| 编号 | 决策主题 | 核心实现机制与源码锚点 | Agent 修改时必须遵守的硬约束 |
|---|---|---|---|
| `ADR-01` | 库而非应用 | `README.md:68`、`AGENTS.md` §2；`pyproject.toml:32` 核心依赖零可选包 | 禁止新增 HTTP server、cron 守护、UI、登录、向量持久化；宿主应用负责组装 |
| `ADR-02` | L1 内容 I/O 唯一门面 | `BackendWorkspace`（`src/octop_harness/backends/workspace.py:361`）；禁止 `Path(workspace_dir).read_text()` 旁路 | 模板/技能/媒体/send_file 内容一律走 `agent.workspace`；checkpoint/记忆库/日志是显式例外（`src/octop_harness/agent.py:165`） |
| `ADR-03` | 分层单向依赖 | L0 `backends/utils.py` → L1 `workspace.py` → L2 中间件/工具 → L3 `agent.py`（`AGENTS.md` §5） | 反向 import 禁止；配置解析不做 I/O |
| `ADR-04` | 冻结配置 + 序列化对称 | `HarnessAgentConfig` frozen（`src/octop_harness/config/__init__.py:568`），`to_dict`/`from_dict` 与 `_xxx_to_jsonable`（`:1298`–`:1508`） | 新增字段必须同步全部序列化帮助函数；`ProviderConfig.id` 无默认值（`:475`） |
| `ADR-05` | 零依赖优先 + 可选 SDK 懒加载 | `pyproject.toml:176` 的 `PLC0415` per-file-ignore；`src/octop_harness/init.py:185`、`src/octop_harness/config/env.py:54` 等函数内导入 | 禁止在模块顶层 import `mss`/`boto3`/`psycopg`/`langfuse`/`acp`；缺包要给带安装提示的错误 |
| `ADR-06` | provider preset 单一事实源 | `providers/provider_template.json` 41 条 + `load_provider_templates`（`src/octop_harness/providers/__init__.py:165`） | 禁止在 Python 里硬编码新 provider；CLI 注册表 `_build_registry`（`src/octop_harness/cli/providers/registry.py:12`）只读 JSON |
| `ADR-07` | deepagents 版本契约 | `pyproject.toml:36` 固定 `>=0.7.35,<0.8`；`RefusalPassthroughMiddleware`（`src/octop_harness/middleware/model_refusal.py:13`）替换 ModelRefusal 槽位 | 升级 deepagents 必须验证 SkillsMiddleware 与 refusal 槽位行为 |
| `ADR-08` | 单进程内存注册表 | `HarnessAgentManager`（`src/octop_harness/manager.py:47`），跨进程协调留 MQ 扩展点 | 不要共享一个 manager 跨进程；`team_enabled` 在独立 `HarnessAgent` 下是空操作 |
| `ADR-09` | 用户编辑神圣 | `src/octop_harness/init.py:149` 默认 `overwrite=False`；`src/octop_harness/cli/commands/init_cmd.py:106` 配置存在即不覆盖 | 只有显式 `--overwrite` 才能刷新模板/技能/配置 |
| `ADR-10` | 检查点保留需全运行时协同 | `checkpoint_activity`（`src/octop_harness/memory/checkpoint_activity.py:23`）；PostgreSQL 表跨主机共享（`README.md:397`） | 启用协调保留前，所有共享该 thread 的运行时都要接入活动租约 |

## 2. 修改高危雷区与隐式耦合表（Danger Zones & Hidden Couplings）

| 高危源码位置（`路径:行号`） | 涉及符号 | 隐蔽陷阱机制 | 安全修改标准动作 |
|---|---|---|---|
| `src/octop_harness/cli/commands/config_cmd.py:87` | `config_set` | **全量覆盖写**：读出的 `data` 字典整体 `json.dumps` 回写；只传新增项会清空存量配置 | 先读取完整存量合并后再写 |
| `src/octop_harness/cli/commands/provider_add` (`src/octop_harness/cli/commands/config_cmd.py:138`) | `providers[name] = {...}` | 同名 provider 被整体替换，`models` 只保留一个 `model_id` | 先读已有 provider 合并模型列表 |
| `src/octop_harness/config/__init__.py:1442` 起 | `_path_dirs_to_jsonable` 等 | 配置指纹/序列化依赖固定字段集合，新增字段未加入会静默丢弃 | 新增字段同步全部 `_xxx_to_jsonable` |
| `src/octop_harness/agent.py:2036` | `system_prompt` 拼接 | 下游提示与正则消费约定章节标题（如「不要把 `/` 当 workspace」「glob 必须给 path」） | 保持 directive 字面一致，改名会导致模型行为退化 |
| `src/octop_harness/backends/__init__.py:92` | `resolve_backend` | `root_dir` 与 `workspace_dir` 是两条不同轴；混用会写出路径越界代码 | 按 `AGENTS.md` §7 路径表分别处理 |
| `src/octop_harness/manager.py:296` | `aremove_agent` | aiosqlite 绑定当前事件循环，同步 `close` 放进 `to_thread` 会与工作线程互等挂起 | 用 `aclose` / `aremove_agent` |
| `src/octop_harness/agent.py:120` | `_patched_summarization_factory` | 进程级属性替换，靠 `_SUMMARIZATION_FACTORY_LOCK` 串行；并发装配会互相捕获 | 保持锁覆盖 swap + build 全区间 |
| `src/octop_harness/security/models.py:263` | `resolve_interrupt_on` | 函数内延迟导入守卫模块以规避循环；`when` 谓词决定 HITL 卡片是否弹出 | 改权限规则时同步谓词与 `filesystem_guard_block_reason` |
| `src/octop_harness/middleware/memory.py:114` | `_claim_reclaim_slot` | `WeakKeyDictionary` 按 Memory 实例合并回收；换池会破坏去重 | 重建 Agent 用 `hold_shared_memory` 钉住后端 |
| `src/octop_harness/backends/postgres.py:142` | `_sql_ident` | 表名/模式名正则白名单，拼接进 f-string SQL | 新增动态标识符必须继续经 `_sql_ident`，SQL 值一律 `%s` 参数化 |

## 3. 存量死路径与历史兼容保留代码警示（Legacy / Unmounted Code Traps）

| 存量代码位置（`路径:行号`） | 符号 / 别名 | 当前真实状态 | 当前真正生效的主入口 |
|---|---|---|---|
| `src/octop_harness/middleware/bootstrap.py:56` | `max_bootstrap_turns` / `bootstrap_marker_exists` | **保留但不再门控完成**：注释明确「kept for API compatibility but no longer gates completion」；完成条件改为写 `.bootstrapped` 或非空最终回复 | `BootstrapMiddleware`（`src/octop_harness/middleware/bootstrap.py:42`）的完成判定与 `src/octop_harness/agent.py:648`–`:650` 配置 |
| `src/octop_harness/backends/s3_backend.py:505`–`:507` | `S3CompatBackend` / `S3CompatConfig` | 仅为旧模块名导入路径保留的**别名**，无独立实现 | `S3Backend` (`src/octop_harness/backends/s3_backend.py:204`) / `S3Config` (`:145`) |
| `src/octop_harness/backends/s3_backend.py:473` | `cos_spec_to_s3_compat` | 仅当原生 `cos-python-sdk-v5` 缺失时的 S3 协议回退转换器；正常安装路径不走 | `_build_cos` (`src/octop_harness/backends/__init__.py:522`) → `CosBackend` (`src/octop_harness/backends/cos_backend.py:93`) |
| `src/octop_harness/backends/s3_backend.py:190` | `aws_access_key_id` / `aws_secret_access_key` 兼容改名 | 旧 boto3 风格键名的**入参兼容**，非当前字段 | `S3Config.from_kwargs` 的 `access_key_id` / `secret_access_key` (`:165`) |
| `src/octop_harness/middleware/native_tool_search.py:1`、`src/octop_harness/middleware/client_tool_search.py:1` | `NativeToolSearchMiddleware` / `ClientToolSearchMiddleware` 转发模块 | 两个文件是**向后兼容导入 shim**，实际实现已迁到 `tool_search.py` | `ToolSearchMiddleware`（`src/octop_harness/middleware/tool_search.py:126`） |
| `src/octop_harness/middleware/peer.py:264` | `TeamMiddleware` / `render_team_prompt` | 注释「removed from docs; keep import path working」，仅保导入路径 | `PeerAgentMiddleware`（`src/octop_harness/middleware/peer.py:165`）、`render_peer_prompt`（`:71`） |
| `src/octop_harness/middleware/model_router.py:100` | `_content_has_non_text` | 为旧测试/调用方保留的 back-compat 别名 | `content_has_non_text`（`src/octop_harness/middleware/turn_model.py:28`） |
| `src/octop_harness/llm/invoke_helpers.py:89` | `_supports_openai_response_format` | pre-1360 旧名的向后兼容别名 | `_is_langchain_openai_model`（`src/octop_harness/llm/invoke_helpers.py:81`） |
| `src/octop_harness/config/__init__.py:904` | `log_dir` / `log_agent_id` / `log_level` / `log_max_bytes` / `log_backup_count` InitVars | **接受但不使用**：源码 `_ = (...)` 直接丢弃，仅为兼容仍传 `log_dir=` 的旧宿主 | 进程日志由 `HarnessAgentManager`（`src/octop_harness/manager.py:58`）/`setup_logging` 配置 |
| `src/octop_harness/memory/llm_client.py:65` | `light_model` / `heavy_model` | `aux_model` 的**旧别名**，第一个非空值胜出且两级共用 | `HarnessAgentLLMClient` 的 `aux_model`（`src/octop_harness/memory/llm_client.py:57`） |
| `src/octop_harness/backends/obs_backend.py:39` | `ObsConfig.connect_timeout` | 注释「Kept for compatibility」，OBS SDK 只有一个 socket timeout，该值**不单独下发** | `socket_timeout`（`src/octop_harness/backends/obs_backend.py:41`）传给 `ObsClient` |
| `src/octop_harness/subagents/loader.py:225` | legacy `agents/` 根 | 旧目录布局仍扫描，但会与规范前缀根解析到同一文件并用 `seen_sources` 去重 | `agent_scan_roots`（`src/octop_harness/subagents/loader.py:55`）的规范前缀根 |
| `src/octop_harness/slash/handlers.py:108`、`:110` | `/cancel` / `/models` | **别名仍挂载**（映射到 `handle_stop` / `handle_model`），不是死代码，但改行为要同时改两个名字 | `RUNTIME_HANDLERS`（`:106`） |
| `src/octop_harness/middleware/filesystem_guard.py:96` | `rewrite_legacy_windows_fs_path` | 仍在 `_rewrite_legacy_windows_request`（`:538`）调用，属**生效的兼容重写**而非死代码 | `FilesystemGuardMiddleware`（`:473`） |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- **清理任何别名前**：先 `Grep` 全仓（含 `tests/` 与 `examples/`）确认无导入点，再同步 `__all__` 与 `README.md`；本仓多处别名由外部宿主依赖，删除属破坏性变更。
- **改 bootstrap 完成条件**：不要重新启用 `max_bootstrap_turns`；完成态由 `.bootstrapped` marker 或最终回复判定（`src/octop_harness/middleware/bootstrap.py:50`–`:56`）。
- **改工具搜索实现**：只改 `middleware/tool_search.py`，不要改两个 shim 文件；`native_tool_search.py` / `client_tool_search.py` 的导出路径必须保持可导入。
- **必跑单测**：`pytest tests/test_bootstrap_middleware.py tests/test_client_tool_search_middleware.py tests/test_native_tool_search_middleware.py tests/test_backend_compat.py tests/test_config/test_serialization.py tests/test_s3_compat.py`，随后 `make all`。
- 架构分层与依赖边见 [模块依赖矩阵](../architecture/module-dep-matrix.md)，仓库外黑盒见 [认知边界声明](boundary.md)。
