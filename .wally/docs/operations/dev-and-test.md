---
kind: operations
scope: dev-and-test
status: draft
origin: generated
source_paths: [Makefile, pyproject.toml, .github/workflows/ci.yml, .github/workflows/release.yml, src/octop_harness/agent.py, src/octop_harness/backends/postgres.py, tests/test_agent.py, tests/test_web_search_tools.py]
symbols: [make_all, make_lint, make_typecheck, make_test, load_provider_templates, resolve_backend]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [operations/deployment-and-runtime.md, contracts/configuration.md]
---

# 构建启动与单测验证手册（Agent Verification Playbook）

本仓是 Python 库：运行时版本 Python 3.12+（`pyproject.toml:12`），构建工具 hatchling，本地开发用 `uv`，质量门禁 `make all`（format + lint + typecheck + test），pre-commit 与 CI 执行同一套命令。

## 1. 环境前置与可执行命令速查

| 动作 | 精确执行命令 | 配置来源（`路径:行号`） | 备注 |
|---|---|---|---|
| 安装开发依赖 | `make install`（`uv sync --group dev` 或 `pip install -e ".[dev]"`） | `Makefile:141`–`:148` | Python 3.12+，dev 组含 pytest/ruff/mypy/pre-commit（`pyproject.toml:108`–`:128`） |
| 启用 pre-commit | `make install-hooks` | `Makefile:133`–`:139` | 设置 `core.hooksPath=.githooks`，提交前跑 `make all` |
| 格式化 | `make format` | `Makefile:115`–`:119` | `ruff check --fix` + `ruff format`，会重写文件 |
| 静态检查 | `make lint` | `Makefile:108`–`:113` | `ruff check src tests` + `ruff format --check src tests`，行宽 120（`pyproject.toml:153`） |
| 类型检查 | `make typecheck` | `Makefile:121`–`:124` | `mypy src`，`strict = true`（`pyproject.toml:219`） |
| 全量单测 | `make test` | `Makefile:126`–`:129` | `pytest --cov=octop_harness --cov-report=term-missing`，144 个测试文件 |
| **完整门禁** | `make all` | `Makefile:105`–`:106` | ship bar；CI `quality` job 逐步执行 install/lint/typecheck/test（`.github/workflows/ci.yml:37`–`:54`） |
| 单文件/单用例 | `pytest tests/test_init.py::TestInitWorkspace::test_idempotent_second_call_skips -xvs` | `AGENTS.md` §6 | 改单模块优先跑精准用例 |
| 构建产物 | `make build` / `make version` | `Makefile:59`–`:71`、`:167`–`:169` | wheel + sdist 到 `dist/` |
| 运行示例 | `.venv/bin/python examples/06_init_and_md_files.py` | `AGENTS.md` §6 | 仅 examples 允许真实网络 |
| 记忆源契约检查 | `uv run --no-sync python -m pytest tests/test_memory_tools.py tests/test_memory_service_integration.py tests/test_memory_recall_boundary.py -q` | `.github/workflows/ci.yml:69` | CI 独立 job 校验 octop-memory `save(kind=...)` 签名 |

## 2. 源码模块 → 必跑回归测试映射表（Module-to-Test Map）

| 被修改的源码文件 / 目录 | 必跑测试文件 | 关键覆盖契约点 | 精确运行命令 |
|---|---|---|---|
| `src/octop_harness/agent.py`、`manager.py`、`registry.py` | `tests/test_agent.py`、`tests/test_manager.py`、`tests/test_close_lifecycle.py`、`tests/test_cancel_preempt.py` | 图装配、注册表 CRUD、close/aclose、取消 | `pytest tests/test_agent.py tests/test_manager.py` |
| `src/octop_harness/request.py` | `tests/test_request.py`、`tests/test_turn_tool_policy.py` | 消息归一化、allowed_tools 交集、Ask/Plan 收紧 | `pytest tests/test_request.py` |
| `src/octop_harness/config/` | `tests/test_config/`、`tests/test_provider_preset_core.py` | frozen dataclass 序列化、provider preset 解析 | `pytest tests/test_config/` |
| `src/octop_harness/llm/`、`providers/` | `tests/test_model_factory.py`、`tests/test_session_header.py`、`tests/test_model_router.py` | 三档协议 kwargs、Responses 回退、会话头 | `pytest tests/test_model_factory.py` |
| `src/octop_harness/backends/` | `tests/test_backends.py`、`tests/test_backends_utils.py`、`tests/test_s3_compat.py`、`tests/test_cos_backend.py`、`tests/test_obs_backend.py`、`tests/test_postgres_spec.py`、`tests/test_workspace.py` | 后端分发、路径规则、SQL 参数化、存储错误归一 | `pytest tests/test_backends.py tests/test_backends_utils.py` |
| `src/octop_harness/builtin/tools/web_search/` | `tests/test_web_search_tools.py` | 8 家请求字典、环境变量策略、错误文本 | `pytest tests/test_web_search_tools.py` |
| `src/octop_harness/media/`、`builtin/tools/media_generation.py` | `tests/test_media_generation.py`、`tests/test_media_tools.py`、`tests/test_media_offload_middleware.py` | 三家请求字典、轮询、错误分类 | `pytest tests/test_media_generation.py` |
| `src/octop_harness/middleware/memory.py`、`memory/` | `tests/test_memory_core.py`、`tests/test_memory_middleware.py`、`tests/test_memory_shutdown.py`、`tests/test_checkpoint_backup.py`、`tests/test_checkpoint_activity.py` | 保留窗口、备份 marker、后台 drain、fail-soft | `pytest tests/test_memory_middleware.py tests/test_checkpoint_backup.py` |
| `src/octop_harness/middleware/`（其余） | `tests/test_conversation_mode_middleware.py`、`tests/test_filesystem_guard.py`、`tests/test_pii.py`、`tests/test_tool_guard_middleware.py`、`tests/test_tool_order_middleware.py` | 模式收紧、路径守卫、PII、工具顺序 | `pytest tests/test_filesystem_guard.py tests/test_pii.py` |
| `src/octop_harness/acp/` | `tests/test_acp_server.py`、`tests/test_acp_managed.py`、`tests/test_acp_models.py`、`tests/test_acp_permission_mode.py`、`tests/test_acp_session_index.py` | ACP 方法、事件转换、权限模式 | `pytest tests/test_acp_server.py` |
| `src/octop_harness/cli/` | `tests/cli/` | 子命令、REPL、补全、配置加载 | `pytest tests/cli/` |
| `src/octop_harness/protocols/`、`mcp.py` | `tests/test_protocols/`、`tests/test_mcp.py`、`tests/test_mcp_client.py` | 协议注册、MCP spec 剥离 | `pytest tests/test_protocols/ tests/test_mcp.py` |
| `src/octop_harness/teams/`、`subagents/`、`plugins/`、`slash/` | `tests/test_teams/`、`tests/test_subagents_loader.py`、`tests/unit/test_plugins.py`、`tests/slash/` | peer inbox、子 Agent 加载、插件清单、斜杠分发 | `pytest tests/test_teams/ tests/slash/` |

## 3. 测试环境隔离与 Mock / Fixture 编写规范

1. **临时目录与数据库隔离**：统一用 `tmp_path` / `pathlib.Path` 断言，禁止硬编码 `/` 前缀路径；POSIX 专用行为（bwrap、`chmod`、`/proc`）用 `pytest.mark.skipif` 守卫（`AGENTS.md` §9）。
2. **无网络铁律**：web-search / S3 / COS / OSS / OBS / browser / LLM 测试一律 Mock 客户端，只有 `examples/` 允许真实网络；`pyproject.toml:283`–`:298` 用 `filterwarnings=error` + 白名单收敛第三方 DeprecationWarning。
3. **异步模式**：`asyncio_mode = "auto"`（`pyproject.toml:282`），`--strict-markers` / `--strict-config`（`:279`–`:280`），新增 marker 必须登记。
4. **后台线程静默**：记忆中间件会在 `tmp_path` 上并发读写，新增用例须 `aclose()` drain 后台任务；必要时 `OCTOP_CHECKPOINT_RETENTION=0` 关闭保留逻辑（见 [配置手册](../contracts/configuration.md)）。
5. **可选依赖替身**：`mss` / `langchain_tavily` / `qcloud_cos` / `psycopg` 等只在调用时导入，测试用 `monkeypatch.setattr` 注入 FakeClient；mypy 对可选包用 `ignore_missing_imports = true`（`pyproject.toml:234`–`:267`）。
6. **提交禁令**：不提交测试生成的临时数据库、日志、向量快照或本机会话记录（仓库 `AGENTS.md` §9、工作区 `AGENTS.md` 开发约定）；`make all` 未全绿不得声称完成。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `.github/workflows/release.yml` | `文件级配置（.yml）` | 本页契约表与调用树 |
| `src/octop_harness/backends/postgres.py` | `postgres_config_kwargs:52` | 本页契约表与调用树 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- 改业务源码必须**先写失败测试 → 修实现 → 跑精准用例 → `make all`**（`AGENTS.md` §1 可验证结果表）。
- 改 `pyproject.toml` 的依赖/extras/mypy overrides 时，同步 `uv.lock`、CI 的 `make install` 与 `tests/test_backend_compat.py` 的可选依赖断言。
- 新增公共 API 必须同时进 `__all__`、写 docstring、补测试、在 `README.md` 出现一次（`AGENTS.md` §12）。
- 发布相关命令与产物见 [部署与运行时](deployment-and-runtime.md)，错误码回归断言见 [错误码字典](../contracts/error-codes.md)。
