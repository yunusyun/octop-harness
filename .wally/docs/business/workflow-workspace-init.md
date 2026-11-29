---
kind: workflow
scope: WF-01
status: draft
origin: generated
source_paths: [src/octop_harness/cli/commands/init_cmd.py, src/octop_harness/init.py, src/octop_harness/builtin/_sync.py, src/octop_harness/builtin/templates.py, src/octop_harness/backends/workspace.py, src/octop_harness/cli/config/paths.py]
symbols: [init, init_workspace, _seed_workspace, InitResult, sync_builtin_skills_to_backend, iter_md_template_files, CliPaths]
upstream: [business/index.md, contracts/api/cli-and-slash.md]
downstream: [business/domain-models/index.md, architecture/backends-and-storage.md]
---

# `WF-01` · 工作区初始化与资源播种

`octop-harness init` 在配置 provider **之前**建立 Harness home：目录树、markdown 模板、内置技能与子 Agent、默认 `config.json`。核心约定是「用户编辑神圣」——默认不覆盖已存在文件，只有 `--overwrite` 强制刷新。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: octop-harness init -> src/octop_harness/cli/commands/init_cmd.py:64 init()
  ├─ [Step 1: 路径] CliPaths(project_dir=Path.cwd()) (src/octop_harness/cli/commands/init_cmd.py:70)
  │    └-> --scope global -> ~/.octop-harness/ ; project -> <cwd>/.octop-harness/ ; --path 覆盖
  ├─ [Step 2: 目录] harness_dir / sessions_dir mkdir(parents=True, exist_ok=True) (src/octop_harness/cli/commands/init_cmd.py:86)
  ├─ [Step 3: 播种] init_workspace(workspace_dir, language, overwrite) (src/octop_harness/cli/commands/init_cmd.py:93)
  │    └-> src/octop_harness/init.py:142 init_workspace
  │         ├-> [guard] workspace_dir.is_absolute() 否则 ValueError (src/octop_harness/init.py:191)
  │         ├-> FilesystemBackend(root_dir=workspace, virtual_mode=False) (src/octop_harness/init.py:196)
  │         ├-> BackendWorkspace.init_workspace -> src/octop_harness/init.py:87 _seed_workspace
  │         │    ├-> [md] iter_md_template_files(language) (src/octop_harness/builtin/templates.py:21)
  │         │    │    └-> 每个模板：exists && !overwrite -> templates_skipped；否则 write_text(force=True)
  │         │    ├-> [skills] workspace.sync_builtin_skills(version, language)
  │         │    │    └-> src/octop_harness/builtin/_sync.py:33 按 VERSION_FILE 版本戳决定是否重同步
  │         │    ├-> [agents] seed_builtin_agents(language, overwrite) (src/octop_harness/builtin/_sync.py:161)
  │         │    └-> 替换 {{BOOTSTRAP_MARKER}} 为 workspace.system_rel(".bootstrapped") (src/octop_harness/init.py:112)
  │         └-> _write_providers_template(~/.octop-harness, overwrite) (src/octop_harness/init.py:206)
  ├─ [Step 4: 默认配置] config.json 仅在不存在时写 (src/octop_harness/cli/commands/init_cmd.py:106)
  │    └-> {"workspace_dir", "language", "providers": {}, "cli": {"theme":"dark","stream":True}}
  └─ [Step 5: 报告] 打印 created/overwritten/skipped/synced 计数 (src/octop_harness/cli/commands/init_cmd.py:130)
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 作用域 | `init` (`src/octop_harness/cli/commands/init_cmd.py:64`) | `--scope` 只允许 `global` / `project`；`--language` 只允许 `en` / `zh` | Click `Choice` 非法值直接拒绝 | 决定 `harness_dir` |
| 路径校验 | `init_workspace` (`src/octop_harness/init.py:191`) | `Path(workspace_dir).expanduser().is_absolute()` | 相对路径抛 `ValueError("workspace_dir must be an absolute path")` | 无写入 |
| 模板幂等 | `_seed_workspace` (`src/octop_harness/init.py:104`) | `exists and not overwrite` → `templates_skipped`；`exists and overwrite` → `templates_overwritten`；否则 `templates_created` | 默认 `overwrite=False` 不碰用户文件 | 写 markdown 到 workspace 根 |
| 技能版本戳 | `sync_builtin_skills_to_backend` (`src/octop_harness/builtin/_sync.py:33`) | 比对 `_builtin_skills/.version` 与 `__version__` | 版本相同则跳过；`overwrite=True` 时先清空版本戳再强制重同步（`src/octop_harness/init.py:127`） | 复制 `builtin/skills/{language}/` |
| 语言回退 | `_iter_language_tree` (`src/octop_harness/builtin/templates.py:118`) | 请求语言子目录不存在 | 回退 `en` 并记入 `skills_fallback` / `agents_fallback` | 写英文资源 |
| 配置保护 | `src/octop_harness/cli/commands/init_cmd.py:106` | `config.json` 已存在 | **不覆盖**，不写默认配置 | 保留用户 provider 设置 |
| provider 模板 | `_write_providers_template` (`src/octop_harness/init.py:72`) | 目标文件存在且非 `overwrite` | 直接返回不写 | `providers_template.json` |
| 凭据安全 | `src/octop_harness/cli/commands/init_cmd.py:123` | `config.json` 的 `providers` 默认为空字典 | 不写入任何 API key | 无密钥落盘 |

## 3. 播种产物目录契约

```text
~/.octop-harness/
├── config.json                 # workspace_dir / language / providers / cli
├── credentials.json            # 由 config provider add 写入，init 不创建
├── providers_template.json     # 从包内复制的 preset 清单
├── sessions/                   # CLI 会话元数据
└── workspace/                  # agent workspace_dir
    ├── AGENTS.md / MEMORY.md / USER.md / BOOTSTRAP.md / PROACTIVE.md
    ├── .bootstrapped           # 模板内 {{BOOTSTRAP_MARKER}} 替换目标
    ├── _builtin_skills/        # 打包技能同步目录，含 .version 版本戳
    └── agents/                 # 内置子 Agent markdown
```

- **不可违反的业务不变量**：`--overwrite` 是唯一能覆盖用户编辑的开关（`AGENTS.md` §7「User edits are sacred」）；`system_files_path`（如 `.octop`）可把 skills/sessions/.env/sqlite 收进子目录，但 persona markdown 永远留在 workspace 根（`src/octop_harness/config/__init__.py:595`）。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 重复执行 `init` | `src/octop_harness/cli/commands/init_cmd.py:83` 的 `fresh_install` + `:106` 的 config 存在判定 | 二次执行只报 `templates_skipped`，不重置配置 |
| 技能同步失败 | `src/octop_harness/builtin/_sync.py:105` | WARNING 并继续，Agent 可在无技能下运行 |
| 子 Agent 语言缺失 | `src/octop_harness/builtin/_sync.py:184` | 回退 `en`，记录 `agents_fallback` |
| 播种发生写盘 | `src/octop_harness/manager.py:171` | 图编译读取模板/技能，故触发 `_init_graph()` 重编译 |
| 播种抛 `DEFENSIVE_OP_ERRORS` | `src/octop_harness/cli/commands/init_cmd.py:98` | `console.print` 红色错误并 `raise click.Abort()` |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/backends/workspace.py` | `_strip_relative_prefix:102` | 本页契约表与调用树 |
| `src/octop_harness/cli/config/paths.py` | `CliPaths:15` | 本页契约表与调用树 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改模板集合**：同步 `src/octop_harness/builtin/md_files/{en,zh}/`、`src/octop_harness/builtin/templates.py:21` 的 `iter_md_template_files`、`tests/test_init.py` 的 `templates_created/skipped` 断言；新增 `{{BOOTSTRAP_MARKER}}` 之外的占位符必须同步 `src/octop_harness/init.py:111` 的替换逻辑。
- **改技能/子 Agent 目录**：同步 `src/octop_harness/builtin/_sync.py:33`、`:161`、`src/octop_harness/builtin/templates.py:52`、`:108` 与版本戳常量 `VERSION_FILE`；技能目录名是 `kebab-case`，不能用 Python 包风格命名。
- **改默认 `config.json`**：同步 `src/octop_harness/cli/commands/init_cmd.py:107` 的字典、`src/octop_harness/cli/config/loader.py:13` 的 `_deep_merge` 与 `src/octop_harness/cli/config/schema.py:10` 的 `CliConfig` 字段。
- **必跑单测**：`pytest tests/test_init.py tests/test_builtin_sync.py tests/test_builtin_skills.py tests/test_seed_builtin_agents.py tests/cli/test_commands/test_init_cmd.py`。
- 后端路径解析见 [后端与存储组件](../architecture/backends-and-storage.md)，CLI 参数字典见 [CLI 与斜杠命令](../contracts/api/cli-and-slash.md)。
