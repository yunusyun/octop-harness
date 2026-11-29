---
kind: operations
scope: deployment-and-runtime
status: draft
origin: generated
source_paths: [Makefile, pyproject.toml, .github/workflows/release.yml, .github/workflows/ci.yml, .github/workflows/auto-tag-on-release.yml, src/octop_harness/cli/commands/init_cmd.py, src/octop_harness/runtime_env.py]
symbols: [make_build, make_publish, load_dotenv_files, resolve_local_execute_env, resolve_docker_execute_env, CliPaths]
upstream: [INDEX.md, contracts/configuration.md]
downstream: [operations/runbook-and-observability.md, operations/boundary.md]
---

# 部署产物、进程拓扑与持久化目录契约

本仓**不部署常驻服务**：产物是发布到 PyPI 的 wheel + sdist；运行期进程是宿主应用内的 Python 库，加可选的 ACP runner / MCP stdio / 沙箱子进程。本页记录打包发布资产、宿主磁盘目录契约与跨进程边界，不虚构服务拓扑。

## 1. 构建资产清单

| 构建文件（`路径`） | 构建产物 | 注入的关键目录与约束 | 锚点 |
|---|---|---|---|
| `pyproject.toml` | `[build-system] hatchling`（`pyproject.toml:1`–`:3`） | wheel 只打 `src/octop_harness`（`:134`–`:136`）；sdist 含 README/CHANGELOG/LICENSE（`:138`–`:146`） | `pyproject.toml:5` |
| `Makefile` build | `dist/*.whl` + `dist/*.tar.gz` | `uv build --out-dir dist .`；先清 `dist/` 与 `build/` | `Makefile:59`–`:72` |
| `Makefile` publish | PyPI/TestPyPI 上传 | `twine upload --username __token__ --password "$PYPI_TOKEN"`，`PYPI_REPO` 默认 `pypi` | `Makefile:76`–`:101` |
| `.github/workflows/release.yml` | `v*` tag 触发 build → publish → GitHub Release → sync develop | `environment: pypi`、`secrets.PYPI_API_TOKEN`（`:69`）、`id-token: write`（`:15`） | `.github/workflows/release.yml:8`、`:54`–`:69` |
| `.github/workflows/ci.yml` | PR quality gate（Python 3.12）+ classified-memory-contract job | `make install/lint/typecheck/test`；`HOME=/home/runner/harness-ci-home` 隔离 | `.github/workflows/ci.yml:13`–`:69` |
| `.github/workflows/auto-tag-on-release.yml` | 合并 release/hotfix 到 main 后自动打 `v*` tag | 由 tag 级联触发 release workflow | `.github/workflows/release.yml:3`–`:5` |
| `.githooks/pre-commit` | 本地提交门禁 | `make all`，格式化的暂存文件自动 re-add | `Makefile:133`–`:139`、`AGENTS.md` §6 |

## 2. 运行期持久化数据目录树契约（Disk Layout Contract）

```text
~/.octop-harness/                          # --scope global（默认）
├── config.json                           # workspace_dir / language / providers / cli
├── credentials.json                      # config provider add 写入；init 不创建
├── providers_template.json               # 从包内复制的 preset 清单
├── sessions/                             # CLI 会话元数据
├── workspace/                            # agent workspace_dir（BackendWorkspace 的 L1 根）
│   ├── AGENTS.md / MEMORY.md / USER.md / BOOTSTRAP.md / PROACTIVE.md
│   ├── .bootstrapped                     # 模板 {{BOOTSTRAP_MARKER}} 替换目标
│   ├── .env                              # 工作区环境变量（可选，受保护键过滤）
│   ├── _builtin_skills/                  # 打包技能 + .version 版本戳
│   │   └── .version
│   ├── agents/                           # 内置子 Agent markdown
│   ├── generated/images/ | generated/videos/   # 媒体工具产物
│   ├── sessions/*.jsonl                  # 每日会话日志
│   ├── memory.sqlite                     # octop-memory
│   ├── memory.sqlite.pre-prune.bak       # 修剪前备份
│   ├── memory.sqlite.pre-prune.done      # 备份尝试 marker
│   └── checkpoints.sqlite                # LangGraph AsyncSqliteSaver
└── logs/YYYY-MM-DD.log                   # 诊断日志（默认 ~/.octop-harness/logs）
<cwd>/.octop-harness/                     # --scope project 的同构布局
```

`system_files_path`（如 `.octop`）把 skills/sessions/.env/sqlite/对话历史收进子目录，但 persona markdown 永留 workspace 根（`src/octop_harness/config/__init__.py:595`）。运行时诊断日志是进程级共享，`HarnessAgentManager(log_dir=...)` 或 `setup_logging` 配置（`src/octop_harness/manager.py:49`）。

## 3. 进程、子进程与外部网络边界

| 边界类型 | 方向与协议 | 调用模块（`路径:行号`） | 安全与超时约束 |
|---|---|---|---|
| 宿主进程内 | Python 函数调用 | `HarnessAgentManager` / `HarnessAgent`（`src/octop_harness/manager.py:46`、`src/octop_harness/agent.py:138`） | 注册表单进程内存态，不跨进程共享 |
| ACP stdio | 外部 IDE ↔ 库，JSON-RPC over stdio | `run_harness_acp_server`（`src/octop_harness/acp/server.py:277`） | `overlay_env(..., protect=True)` 合并环境（`src/octop_harness/acp/service.py:303`）；`_kill_process_tree`（`src/octop_harness/acp/service.py:33`）回收 |
| MCP stdio | 库 ↔ 外部 MCP server 子进程 | `MultiServerMCPClient`（`src/octop_harness/mcp.py:237`） | 只传 `get_default_environment()` 子集 + spec 显式 env（`src/octop_harness/runtime_env.py:248`） |
| 本地 shell 子进程 | `execute` 命令 | `HarnessLocalShellBackend`（`src/octop_harness/backends/local_shell.py:252`） | 固定 argv 列表禁 `shell=True`；bwrap jail 仅 Linux+非 host root |
| Docker / Cube / OpenSandbox | 出向 SDK / HTTP | `backends/{docker_sandbox,cube_sandbox,opensandbox_sandbox}.py` | `command_timeout=120` / `timeout=300`；关闭只释放本地连接，`destroy()` 才终止远端 |
| 出向 HTTPS | LLM / 搜索 / 媒体 / 对象存储 / Langfuse | `src/octop_harness/llm/factory.py:283`、`builtin/tools/web_search/*.py`、`src/octop_harness/media/http.py:20` | 统一 `LLM_HTTP_TIMEOUT` 或各 `DEFAULT_TIMEOUT`；`web_fetch` 先过 SSRF 校验（`src/octop_harness/security/ssrf.py:42`） |
| 发布出向 | PyPI / GitHub API | `Makefile:93`、`.github/workflows/release.yml:67` | 凭据来自 `PYPI_TOKEN` / `secrets.PYPI_API_TOKEN`，不明文落库 |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/runtime_env.py` | `is_protected_env_key:63` | 本页契约表与调用树 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改打包范围**：同步 `pyproject.toml:134`（wheel）、`:138`（sdist）、`tests/test_version.py` 与 `make build` 产物校验；新增资源目录（如新技能树）必须被 hatchling 纳入 wheel，否则安装包缺文件。
- **改目录布局**：同步 `src/octop_harness/cli/commands/init_cmd.py:79`–`:128`、`src/octop_harness/init.py:87`、`src/octop_harness/backends/workspace.py:361` 的 `resolve_path` 与 `system_rel`，以及 [工作区初始化流程](../business/workflow-workspace-init.md)；新增状态文件必须纳入 checkpoint 保留与备份策略。
- **改发布流程**：`release.yml`、`auto-tag-on-release.yml`、`sync-main-to-develop.yml` 与 `AGENTS.md` §12 的分支/标签规则联动；`v*` 只允许打在 `main` 合并后的 tip，PyPI 版本不可重发，只能 fix-forward 新 tag（`.wally/config.json` 的 deploy gaps 已记录）。
- **必跑验证**：`make build` 后 `ls -lh dist/`、`make all` 全绿、`pytest tests/test_close_lifecycle.py tests/test_runtime_env.py`；CI 与本地 pre-commit 执行同一套门禁。
- 发版环境变量见 [配置手册](../contracts/configuration.md)，外部黑盒边界见 [认知边界声明](boundary.md)。
