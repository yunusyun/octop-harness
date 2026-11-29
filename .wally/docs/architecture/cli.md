---
kind: component
scope: cli
status: draft
origin: generated
source_paths: [src/octop_harness/cli/main.py, src/octop_harness/cli/commands/init_cmd.py, src/octop_harness/cli/commands/chat.py, src/octop_harness/cli/commands/agent_cmd.py, src/octop_harness/cli/commands/config_cmd.py, src/octop_harness/cli/commands/skill.py, src/octop_harness/cli/repl/loop.py, src/octop_harness/cli/repl/slash_router.py]
symbols: [cli, _register_commands, init, chat, agent, config, skill, run, dispatch_slash]
upstream: [architecture/index.md, contracts/api/cli-and-slash.md]
downstream: [architecture/agent-runtime.md, contracts/api-reference.md]
---

# 终端 CLI（UI / CLI 交互组件）

CLI 由 `[project.scripts]` 的 `octop-harness = "octop_harness.cli.main:cli"` 暴露（`pyproject.toml:100`），基于 Click + rich + prompt-toolkit，无构建步骤。根命令组 `cli` 在无子命令时自动落到 `chat`（`src/octop_harness/cli/main.py:25`），所有子命令通过 `_register_commands()` 注册（`src/octop_harness/cli/main.py:31`）。

## 1. 路由视图 / 子命令分发表

| CLI 命令 | 挂载入口函数 | 源码锚点（`路径:行号`） | 核心交互闭环 | 备注 |
|---|---|---|---|---|
| `octop-harness`（无子命令） | `cli` → `ctx.invoke(chat)` | `src/octop_harness/cli/main.py:22`、`:28` | 直接进入交互式 REPL | `load_dotenv_files(Path.cwd())` 先加载 `.env`（`:24`） |
| `init` | `init` | `src/octop_harness/cli/commands/init_cmd.py:64` | 建 `~/.octop-harness/` 目录树 → `init_workspace` → 写默认 `config.json` | `--scope global\|project`、`--language en\|zh`、`--overwrite`；配置存在时不覆盖（`:106`） |
| `chat` | `chat` | `src/octop_harness/cli/commands/chat.py:20` | `-p` 走一次性调用；否则 `asyncio.run(run(...))` 进 REPL | 无 provider 时交互模式拉起 setup wizard（`:40`） |
| `agent list` | `agent_list` | `src/octop_harness/cli/commands/agent_cmd.py:30` | rich 表格列出 name/provider/model/workspace/Default | 默认项以 `●` 标记（`:44`） |
| `agent create` | `agent_create` | `src/octop_harness/cli/commands/agent_cmd.py:62` | `--backend` 先尝试 `json.loads`，失败按字符串处理（`:73`） | `AgentProfile` 落盘由 `CliAgentManager` 负责 |
| `agent remove` | `agent_remove` | `src/octop_harness/cli/commands/agent_cmd.py:99` | 无 `--yes` 时 `click.confirm` | — |
| `agent show` | `agent_show` | `src/octop_harness/cli/commands/agent_cmd.py:116` | 打印解析后配置并掩码 api_key（`:125`） | 仅显示前后各 4 位 |
| `agent set-default` | `agent_set_default` | `src/octop_harness/cli/commands/agent_cmd.py:135` | 写默认 Agent 名 | — |
| `config list/get/set` | `config_list` / `config_get` / `config_set` | `src/octop_harness/cli/commands/config_cmd.py:24`、`:50`、`:64` | `set` 对 `true/false` 与纯数字做类型强制（`:80`） | `set` 写项目级 `config.json` 的 `cli` 段 |
| `config provider list/add/remove` | `provider_list` / `provider_add` / `provider_remove` | `src/octop_harness/cli/commands/config_cmd.py:100`、`:124`、`:152` | `add` 交互录入 name/base_url/api_key/protocol/model_id | `--api-key` 用 `hide_input=True`（`:121`） |
| `skill list/install/remove` | `skill_list` / `skill_install` / `skill_remove` | `src/octop_harness/cli/commands/skill.py:26`、`:49`、`:70` | 操作 `<cwd>/.octop-harness/skills/`（`:15`） | `install` 对同名目录先 `rmtree` 再 `copytree`（`:60`） |
| `update` | `update` | `src/octop_harness/cli/commands/update.py:16` | 检查并安装更新 | 轻量命令 |

## 2. 状态容器与动作委托机制

- **REPL 状态**：`SessionState`（`src/octop_harness/cli/repl/state.py:10`）持有当前会话/线程/Agent 选择；`run()` 在 `src/octop_harness/cli/repl/loop.py:22` 建立 prompt session 并循环 `_send_to_agent`（`:130`）。
- **斜杠路由双通道**：REPL 本地命令由 `dispatch_command`（`src/octop_harness/cli/repl/commands.py:39`）分发到 `cmd_help/exit/new/clear/config/agent/env`；运行时命令由 `dispatch_slash`（`src/octop_harness/cli/repl/slash_router.py:126`）交给 `RuntimeSlashDispatcher`（`src/octop_harness/slash/core.py:187`），其 `RUNTIME_HANDLERS` 含 `stop`/`cancel`/`model`/`models`/`skills` 五键（`src/octop_harness/slash/handlers.py:106`）。
- **文件引用补全**：`parse_at_references`（`src/octop_harness/cli/ui/file_ref.py:61`）解析 `@file`，`_git_ls_files`（`:175`）优先用 git 索引列出候选，`MergedCompleter`（`src/octop_harness/cli/ui/completer.py:119`）合并斜杠与文件补全。
- **环境动作**：`cmd_env`（`src/octop_harness/cli/repl/commands.py:274`）支持 `set/get/list/unset/reload`，直接改 `os.environ`（`:296`、`:309`、`:350`）。

## 3. 动作 → 运行时绑定矩阵

| CLI / REPL 动作 | 处理函数（`路径:行号`） | 调用的运行时能力 | 异步反馈机制 |
|---|---|---|---|
| `chat -p` 一次性提问 | `_run_one_shot` (`src/octop_harness/cli/commands/chat.py:71`) | `HarnessAgent.call` + `ChatRequest(source="cli")` | `asyncio.run` 后打印最后一条 `content` |
| REPL 发送文本 | `_send_to_agent` (`src/octop_harness/cli/repl/loop.py:130`) | manager/agent 的 `stream` | `StreamEventHandler` (`src/octop_harness/cli/repl/handler.py:25`) 驱动 `StreamRenderer` (`src/octop_harness/cli/ui/renderer.py:26`) 与 `ThinkingRenderer` (`src/octop_harness/cli/ui/thinking.py:29`) |
| `/stop`、`/cancel` | `handle_stop` (`src/octop_harness/slash/handlers.py:24`) | `ctx.cancel_stream(agent_id, thread_id)` | 输出 i18n 文案 `stop.done`/`stop.empty` |
| `/model [reset]` | `handle_model` (`src/octop_harness/slash/handlers.py:39`) | `get_thread_model` / `set_thread_model` / `clear_thread_model` | 输出覆盖值或默认模型 |
| `/skills` | `handle_skills` (`src/octop_harness/slash/handlers.py:70`) | `list_skill_summaries` | 最多列 20 行（`:93`），描述截断 50 字符（`:95`） |
| token 用量显示 | `format_token_bar` (`src/octop_harness/cli/ui/token_bar.py:6`) | `normalize_usage_metadata` | 终端进度条渲染 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **新增 CLI 子命令**：在 `src/octop_harness/cli/commands/` 写 `*_cmd.py`，在 `src/octop_harness/cli/main.py:31` 的 `_register_commands` 中 `cli.add_command(...)`；禁止把 manager/config 领域逻辑复制进命令层（`AGENTS.md` §8）。
2. **新增 REPL 本地命令**：同步 `src/octop_harness/cli/repl/commands.py:26` 的 `register` 与 `src/octop_harness/cli/ui/completer.py:18` 的 `_build_slash_commands`，否则补全看不到新命令。
3. **新增运行时斜杠命令**：同步 `src/octop_harness/slash/handlers.py:106` 的 `RUNTIME_HANDLERS`、`src/octop_harness/slash/core.py:142` 的 `_MESSAGES` i18n 文案（en/zh 必须成对）与 `src/octop_harness/cli/repl/slash_router.py:158` 的 `runtime_command_names`。
4. **必跑单测**：`pytest tests/cli/`，重点 `tests/cli/test_commands/test_main.py`、`tests/cli/test_repl/test_commands.py`、`tests/slash/test_runtime_dispatcher.py`；命令列表详见 [CLI 与斜杠命令](../contracts/api/cli-and-slash.md)，全量入向清单见 [入向接口参考](../contracts/api-reference.md)，命令最终委托的运行时见 [Agent 运行时](agent-runtime.md)。
