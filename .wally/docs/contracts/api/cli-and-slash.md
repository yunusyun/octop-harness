---
kind: api-contract
scope: cli-and-slash
status: draft
origin: generated
source_paths: [src/octop_harness/cli/main.py, src/octop_harness/cli/commands/init_cmd.py, src/octop_harness/cli/commands/chat.py, src/octop_harness/cli/commands/agent_cmd.py, src/octop_harness/cli/commands/config_cmd.py, src/octop_harness/cli/commands/skill.py, src/octop_harness/cli/commands/update.py, src/octop_harness/cli/repl/commands.py, src/octop_harness/slash/handlers.py, src/octop_harness/slash/core.py]
symbols: [cli, init, chat, agent_create, provider_add, config_set, skill_install, cmd_env, handle_model, handle_skills, RUNTIME_HANDLERS]
upstream: [contracts/api-reference.md, architecture/cli.md]
downstream: [contracts/error-codes.md, operations/dev-and-test.md]
---

# CLI 子命令与斜杠命令逐项契约

本页展开 [入向接口总表](../api-reference.md) 第 2.1 / 2.2 节列出的 15 条 CLI 命令与 13 条 REPL/运行时斜杠命令的**逐项入参字典、出参与错误分支**，全部取源码字面。

## 1. CLI 根命令与 6 个命令组

| 命令 | 参数（类型 / 默认值 / 约束） | 出参 / 副作用 | 错误分支 | 源码锚点 |
|---|---|---|---|---|
| `octop-harness`（无子命令） | 无；`invoke_without_command=True` | `ctx.invoke(chat)` 进 REPL | CLI 依赖缺失 → `SystemExit(str(exc))` | `src/octop_harness/cli/main.py:19`、`:25` |
| `--version` | `version_option(version=__version__)` | 打印版本号 | — | `src/octop_harness/cli/main.py:20` |
| `init` | `--path`（`click.Path(exists=False)`，默认 `None`）、`--scope`（`global`/`project`，默认 `global`）、`--language`（`en`/`zh`，默认 `en`）、`--overwrite`（flag，默认 `False`） | 建 Harness home + `config.json` + 模板/技能 | `DEFENSIVE_OP_ERRORS` → `click.Abort()`；相对路径 → `ValueError` | `src/octop_harness/cli/commands/init_cmd.py:38`–`:64`、`:98` |
| `chat` | `-p/--prompt`（`str`，默认 `None`）、`--model`（`str`，默认 `None`）、`--session`（`str`，默认 `None`）、`--agent`（`str`，默认 `None`） | REPL 或一次性 `HarnessAgent.call` | 无 provider 且 `-p` → `SystemExit(1)`；交互无 provider → setup wizard | `src/octop_harness/cli/commands/chat.py:16`–`:20`、`:29`–`:50` |
| `agent list` | 无 | rich 表格（Name/Provider/Model/Workspace/Default） | — | `src/octop_harness/cli/commands/agent_cmd.py:29`–`:53` |
| `agent create NAME` | `name`（argument，必填）；`--provider/-p`、`--model/-m`、`--backend`、`--workspace-dir`（均默认 `None`） | `AgentProfile` 落盘；`--backend` 先 `json.loads` 再退回字符串 | `ValueError` → 打印并 `SystemExit(1)` | `:56`–`:93` |
| `agent remove NAME` | `name`（必填）；`--yes/-y`（flag） | 删 profile | `ValueError` → `SystemExit(1)`；无 `--yes` 时 `click.confirm` | `:96`–`:111` |
| `agent show NAME` | `name`（必填） | 打印解析后 JSON，`api_key` 掩码为前 4 + `***` + 后 4 | `KeyError`/`ValueError` → `SystemExit(1)` | `:114`–`:130` |
| `agent set-default NAME` | `name`（必填） | 写默认 Agent | `ValueError` → `SystemExit(1)` | `:133`–`:144` |
| `config list` | 无 | 两张 rich 表（CLI 配置 + Providers） | — | `src/octop_harness/cli/commands/config_cmd.py:23`–`:45` |
| `config get KEY` | `key`（argument，必填） | `key = value` | 未知键 → `SystemExit(1)` | `:48`–`:58` |
| `config set KEY VAL` | `key`、`value`（均必填） | 写项目 `config.json` 的 `cli` 段；`true/false`→bool，纯数字→int | — | `:61`–`:91` |
| `config provider list` | 无 | Providers 表 | 无配置时打印提示并返回 | `:99`–`:115` |
| `config provider add` | `--name`、`--base-url`、`--api-key`（`hide_input=True`）、`--protocol`（`openai`/`anthropic`/`bedrock`，默认 `openai`）、`--model-id`（均 prompt 交互） | 写 `providers[name] = {base_url, api_key, protocol, models:[{id}]}` | — | `:118`–`:147` |
| `config provider remove NAME` | `name`（必填） | 删除 provider | 无配置文件 / 未找到 → `SystemExit(1)` | `:150`–`:169` |
| `skill list` | 无 | 列 `<cwd>/.octop-harness/skills/` 子目录 | 目录不存在 → 提示 | `src/octop_harness/cli/commands/skill.py:25`–`:44` |
| `skill install SRC` | `source`（必填，目录） | 同名先 `rmtree` 再 `copytree` | 非目录 → `SystemExit(1)` | `:47`–`:65` |
| `skill remove NAME` | `name`（必填） | `rmtree` 目标 | 不存在 → `SystemExit(1)` | `:68`–`:78` |
| `update` | 无 | 版本检查/安装 | — | `src/octop_harness/cli/commands/update.py:16` |

## 2. REPL 本地命令（`cli/repl/commands.py`）

| 命令 | 参数 | 出参 / 副作用 | 源码锚点 |
|---|---|---|---|
| `/help` | 无 | 输出命令表 | `:61` |
| `/exit` | 无 | 结束 REPL 循环 | `:93` |
| `/new` | 无 | 新建会话/thread | `:99` |
| `/clear` | 无 | 清屏 | `:109` |
| `/config` | 无 | 展示 `load_config` 结果 | `:115` |
| `/agent` | 子动作 `list/create/remove/switch` 与索引选择 `_pick_indexed` | 通过 `_cli_agent_manager` (`:123`) 管理 profile | `:228`、`:150` |
| `/env set KEY VAL` | `key`、`value` | `os.environ[key] = value` | `:296` |
| `/env get KEY` | `key` | `os.environ.get(key)` 打印，密钥用 `_mask_secret` (`:259`) 脱敏 | `:309` |
| `/env list` | 无 | 列出环境变量（脱敏） | `:274` |
| `/env unset KEY` | `key` | `os.environ.pop(key, None)` | `:350` |
| `/env reload` | 无 | 重新 `load_dotenv_files` | `:274` |

## 3. 运行时斜杠命令（`src/octop_harness/slash/handlers.py:106` 的 `RUNTIME_HANDLERS`）

| 命令 | 参数 | 精确分支规则 | 出参（i18n 键） | 源码锚点 |
|---|---|---|---|---|
| `/stop` | 无 | `tid && cancel_stream` → 取消；否则空提示 | `stop.done` / `stop.empty` | `src/octop_harness/slash/handlers.py:24`、`:32`–`:36` |
| `/cancel` | 无 | **别名**，映射到 `handle_stop` | 同上 | `src/octop_harness/slash/handlers.py:108` |
| `/model` | 可选 `NAME` 或 `reset` | 无参：查 `get_thread_model` → 有则 `model.override`，否则 `default_model` → `model.current_default`，都没有 → `model.usage`；`name.lower()=="reset"` → `clear_thread_model`；其余 → `set_thread_model` | `model.override` / `model.current_default` / `model.usage` / `model.cleared` / `model.set` | `:39`–`:67` |
| `/models` | 同上 | **别名**，映射到 `handle_model` | 同上 | `:110` |
| `/skills` | 可选 `list`（默认） | 子命令非 `list` → `skills.usage`；`list_skills` 为 `None` 或抛 `DEFENSIVE_OP_ERRORS` → `skills.unavailable`；空 → `skills.empty`；否则最多 20 行、描述截断 50 字符 | `skills.title` / `skills.enabled` / `skills.disabled` | `:70`–`:103` |
| `/compact` | 无 | `force_compact_thread` 强制摘要并 offload 历史 | 摘要后的工作区产物 | `src/octop_harness/compaction.py:314` |

`SlashCommand` 解析正则 `^\s*/([a-zA-Z][\w-]*)\s?(.*)$`（`src/octop_harness/slash/core.py:21`），名称统一 `lower()`，i18n 文案表 `_MESSAGES` 的 en/zh 必须成对（`src/octop_harness/slash/core.py:142`）。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/cli/repl/commands.py` | `register:26` | 本页契约表与调用树 |
| `src/octop_harness/slash/handlers.py` | `handle_stop:24` | 本页契约表与调用树 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增 CLI 子命令**：`cli/commands/*_cmd.py` → `src/octop_harness/cli/main.py:31` 的 `_register_commands` → `tests/cli/test_commands/`；命令层禁止复制 manager/config 领域逻辑。
- **新增 REPL 命令**：`src/octop_harness/cli/repl/commands.py:26` 的 `register` + `src/octop_harness/cli/ui/completer.py:18` 的 `_build_slash_commands` + `tests/cli/test_repl/test_commands.py`。
- **新增运行时斜杠命令**：`src/octop_harness/slash/handlers.py:106` 的 `RUNTIME_HANDLERS` + `src/octop_harness/slash/core.py:142` 的 `_MESSAGES`（en/zh 成对）+ `src/octop_harness/cli/repl/slash_router.py:158` 的 `runtime_command_names` + `tests/slash/test_runtime_dispatcher.py`。
- **必跑单测**：`pytest tests/cli/ tests/slash/`；命令实现细节见 [终端 CLI 组件](../../architecture/cli.md)，错误文本见 [错误码字典](../error-codes.md)。
