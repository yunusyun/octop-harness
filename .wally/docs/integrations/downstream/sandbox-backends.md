---
kind: downstream-contract
scope: sandbox-backends
status: draft
origin: generated
source_paths: [src/octop_harness/backends/docker_sandbox.py, src/octop_harness/backends/cube_sandbox.py, src/octop_harness/backends/cube_workspace.py, src/octop_harness/backends/opensandbox_sandbox.py, src/octop_harness/backends/bwrap_shell.py, src/octop_harness/backends/local_shell.py, src/octop_harness/runtime_env.py]
symbols: [DockerSandbox, CubeSandbox, CubeWorkspaceBackup, OpenSandbox, build_bwrap_argv, HarnessLocalShellBackend, resolve_docker_execute_env]
upstream: [integrations/index.md, architecture/backends-and-storage.md]
downstream: []
---

# 下游出向接口契约：命令执行沙箱（Docker / Cube / OpenSandbox / bwrap / 本地 Shell）

五类执行后端统一实现 deepagents `BaseSandbox` 的 `execute`，返回 `ExecuteResponse(output, exit_code, truncated)`。本仓负责拼装 `cmd` / `environment` / `metadata` 字典与超时，远端沙箱内部实现不在本仓。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装文件 | `backends/{docker_sandbox,cube_sandbox,cube_workspace,opensandbox_sandbox,bwrap_shell,local_shell}.py` | 命令/环境/连接字典组装层 |
| 底层传输底座 | `docker` SDK / `cubesandbox` 或 `e2b` SDK / `opensandbox` SDK / bwrap 子进程 / 本地 subprocess | `src/octop_harness/backends/docker_sandbox.py:97`、`src/octop_harness/backends/cube_sandbox.py:27`、`src/octop_harness/backends/opensandbox_sandbox.py:44`、`src/octop_harness/backends/bwrap_shell.py:87` |
| 公共返回 | `ExecuteResponse`；超时固定 `exit_code=124` | `src/octop_harness/backends/cube_sandbox.py:244` |
| 默认超时 | `command_timeout=120`、`timeout=300`（Cube）；Docker 用 `_command_timeout` | `src/octop_harness/backends/cube_sandbox.py:68`–`:69`、`src/octop_harness/backends/docker_sandbox.py:530` |
| 环境变量合并 | `resolve_docker_execute_env(global_env, workspace_env)`；宿主 `.env` 与工作区 `.env` 分层 | `src/octop_harness/runtime_env.py:215`、`src/octop_harness/backends/docker_sandbox.py:963` |
| 路径校验 | `_virtual_path` 拒绝非 `/` 锚点、`..`、`\x00`、反斜杠 | `src/octop_harness/backends/cube_sandbox.py:39`–`:43` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `DockerSandbox` / `CubeSandbox` / `OpenSandbox` | `_build_docker` / `_build_cubesandbox` / `_build_opensandbox` | 后端解析 | `src/octop_harness/backends/__init__.py:576`、`:606`、`:595` |
| `HarnessLocalShellBackend` / `BubbledLocalShellBackend` | `_build_local_shell` | 默认 `local_shell` 后端 | `src/octop_harness/backends/__init__.py:308` |
| `resolve_bubbled_bwrap` / `build_bwrap_argv` | 本地 shell 工厂的 jail 判定 | 命令执行隔离 | `src/octop_harness/backends/bwrap_shell.py:47`、`:87` |
| `workspace_backup_from_spec` | `CubeSandbox` 初始化 | 托管沙箱工作区镜像 | `src/octop_harness/backends/cube_workspace.py:165` |

## 3. 逐后端请求字典与响应解包契约（Full Dict Schemas）

### 3.1 DockerSandbox（`src/octop_harness/backends/docker_sandbox.py:286`）

| 字典键 / 参数 | 类型 | 必填 | 默认值 | 值来源与转换逻辑 | 锚点 |
|---|---|---|---|---|---|
| `exec_create.cmd` | `list[str]` | 是 | — | `["bash", "-lc", command]` | `:536` |
| `exec_create.workdir` | `str` | 是 | — | `self._workspace_root` | `:537` |
| `exec_create.environment` | `dict[str,str]` | 是 | — | `_resolve_execute_env()` 合并 `environment_file` + `environment` + 工作区 `.env` | `:538`、`:963` |
| `environment`（构造入参） | `dict` | 否 | `{}` | `{str(k): str(v)}` 强制字符串化 | `:371` |
| `environment_file` | `str/Path` | 否 | `None` | `expanduser()` 后由 `load_dotenv_path` 解析 | `:372`、`:923` |
| `sandbox_scope` | `str` | 否 | — | `agent` / `user` / `fixed`；`fixed` 必填 `sandbox_id`，`user` 必填 `username` | `:230`–`:239` |
| `sandbox_id` / `username` | `str` | 条件必填 | — | 按 scope 校验 | `:230`–`:235` |
| 镜像名 | `str` | 否 | `_DEFAULT_IMAGE` | `ensure_docker_image` 拉取 | `:129` |

### 3.2 CubeSandbox（`src/octop_harness/backends/cube_sandbox.py:50`）

| 字典键 / 参数 | 类型 | 必填 | 默认值 | 值来源与转换逻辑 | 锚点 |
|---|---|---|---|---|---|
| `template` / `api_url` / `api_key` | `str` | 否 | `None` | `api_url` 回退 `CUBE_API_URL` → `E2B_API_URL` | `:63`–`:65`、`:115` |
| `sandbox_domain` / `proxy_node_ip` | `str` | 否 | `None` | 原生 SDK 才接受 `proxy_node_ip`（`CUBE_PROXY_NODE_IP`） | `:66`–`:67`、`:121`–`:125` |
| `timeout` / `command_timeout` | `int` | 否 | `300` / `120` | 必须为正 | `:68`–`:69`、`:80`–`:81` |
| `sdk` | `str` | 否 | `None` | 只允许 `cubesandbox` / `e2b`；否则 `ValueError` | `:27`–`:29`、`:70` |
| `octop_user` / `octop_agent` | `str` | 成对必填 | `None` | 二者必须同时配置 | `:72`–`:73`、`:86`–`:87` |
| `octop_scope` | `str` | 否 | `"agent"` | 只允许 `agent` / `user` | `:74`、`:84`–`:85` |
| `metadata` | `dict[str,str]` | 托管时必填 | — | `{"octop_user", "octop_agent", "octop_scope"}`，`scope="user"` 时删 `octop_agent` | `:99`、`:147`–`:149` |
| `lock_dsn` | `str` | 托管必填 | `None` | 回退 `OCTOP_CUBESANDBOX_LOCK_DSN` | `:75`、`:144`–`:146` |
| `workspace_backup` | `dict` | 否 | `None` | 与 `restore_workspace` 互斥；嵌套 backend spec 必须带 `type` | `:77`、`:88`–`:93`、`src/octop_harness/backends/cube_workspace.py:180` |
| `reuse_only` | `bool` | 否 | `False` | 已有沙箱不存在时抛 `CubeSandboxMissingError` | `:78`、`:155`–`:156` |
| `connection` 字典 | `dict` | SDK 相关 | — | 原生 SDK 包成 `{"config": Config(**connection)}`；e2b 直接返回 `api_url/api_key/domain` | `:106`–`:133` |

`default_workspace_prefix`（`src/octop_harness/backends/cube_workspace.py:185`）产出 `/cube-workspaces/{octop_user}/{octop_agent}`，`scope="user"` 时为 `/cube-workspaces/{octop_user}/_shared`；`max_files` 默认 5000、`sandbox_dir` 默认 `/workspace`（`src/octop_harness/backends/cube_workspace.py:165`）。

### 3.3 OpenSandbox（`src/octop_harness/backends/opensandbox_sandbox.py:85`）

| 字典键 | 类型 | 必填 | 默认值 | 转换逻辑 | 锚点 |
|---|---|---|---|---|---|
| `image` | `str` | 否 | `_DEFAULT_IMAGE` | 直传 | `:92` |
| `api_key` / `domain` | `str` | 否 | `None` | 非空才写入 config kwargs | `:93`–`:94`、`:57`–`:62` |
| `protocol` | `str` | 否 | `"http"` | 非空写入 | `:95`、`:63` |
| `use_server_proxy` | `bool` | 否 | `False` | `True` 才写 `{"use_server_proxy": True}` | `:96`、`:64`–`:65` |
| `timeout` / `command_timeout` | `int` | 否 | `_DEFAULT_TIMEOUT` / `None` | 直传 | `:97`–`:98` |
| Config 类回退顺序 | — | — | — | `connection_sync.ConnectionConfigSync` → `config.ConnectionConfigSync` → `config.ConnectionConfig` | `:67`–`:79` |

### 3.4 bwrap 与本地 Shell

| 机制 | 请求字典 / argv | 触发条件 | 锚点 |
|---|---|---|---|
| `build_bwrap_argv` | bind `root_dir` 到 `/`、cwd 对齐虚拟 workspace、只读系统路径挂载 | Linux + bwrap + `virtual_mode` + 非 host `root_dir` | `src/octop_harness/backends/bwrap_shell.py:87`、`src/octop_harness/backends/__init__.py:22` |
| `HarnessLocalShellBackend` | 无 jail 时：`map_virtual_abs_path` 把可信虚拟路径映射到 `{root_dir}/…`，`present_host_paths_in_output` 还原输出前缀 | macOS / 无 bwrap / host root | `src/octop_harness/backends/local_shell.py:69`、`:177`、`:252` |
| `resolve_local_execute_env` | `live os.environ` + `extra` + 工作区 `.env`，`is_protected_env_key` 过滤 | 本地 execute | `src/octop_harness/runtime_env.py:198`、`:63` |

### 3.5 返回解包与错误翻译

| 下游返回 / 条件 | 本仓处理 | 锚点 |
|---|---|---|
| `ExecuteResponse(output, exit_code, truncated)` | 直接透传；`decode_child_output` 处理编码 | `src/octop_harness/backends/cube_sandbox.py:244`、`src/octop_harness/backends/local_shell.py:188` |
| 命令超时 | `exit_code=124`，`output="Command timed out after {seconds}s"` | `src/octop_harness/backends/cube_sandbox.py:244` |
| Docker `APIError` | `ExecuteResponse("docker exec failed: {exc}", exit_code=1)` | `src/octop_harness/backends/docker_sandbox.py:541`–`:545` |
| 缺可选 SDK | 带安装提示的 `ImportError`（`[docker]` / `[cubesandbox*]` / `[opensandbox]`） | `src/octop_harness/backends/docker_sandbox.py:73`、`src/octop_harness/backends/cube_sandbox.py:36`、`src/octop_harness/backends/opensandbox_sandbox.py:39` |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/backends/docker_sandbox.py` | `_register_atexit:82` | 本页契约表与调用树 |
| `src/octop_harness/backends/cube_sandbox.py` | `_load_sdk:27` | 本页契约表与调用树 |
| `src/octop_harness/backends/opensandbox_sandbox.py` | `_import_opensandbox:44` | 本页契约表与调用树 |
| `src/octop_harness/backends/local_shell.py` | `_expand_local_path:30` | 本页契约表与调用树 |

## 4. 共变耦合与修改清单（Co-Change Playbook）

- **新增执行后端**：实现 `BaseSandbox` 子类 → 在 `src/octop_harness/backends/__init__.py:59` 的 `_BUILTIN_TYPES` 与分发链加分支 → 实现 `spec_supports_execution`（`:454`）判定，否则 `permissions` 会被错误地交给 deepagents。
- **改环境字典**：同步 `src/octop_harness/runtime_env.py:215` 的 `resolve_docker_execute_env`、`src/octop_harness/backends/docker_sandbox.py:963` 的 `_resolve_execute_env`、`src/octop_harness/backends/cube_sandbox.py:106` 的 `_connection_options`；`is_protected_env_key`（`src/octop_harness/runtime_env.py:63`）白名单决定哪些宿主变量绝不外泄。
- **特殊协议陷阱**：Cube 原生 SDK 与 e2b 的 connection kwargs **形状不同**（前者包 `{"config": Config(...)}`）；`proxy_node_ip` 仅原生 SDK 支持；`workspace_backup` 与 `restore_workspace` 互斥；`octop_scope="user"` 会删掉 `octop_agent` 使多个 Agent 共享工作区；关闭 backend 只释放本地连接，`destroy()` 才终止远端沙箱。
- **必跑单测**：`pytest tests/test_docker_sandbox.py tests/test_cube_sandbox.py tests/test_cube_workspace.py tests/test_opensandbox.py tests/test_bwrap_shell.py tests/test_bwrap_shell_linux.py tests/test_runtime_env.py`。
- 跨主机 Postgres 锁见 [Postgres 下游](postgres.md)；环境变量全集见 [配置手册](../../contracts/configuration.md)。
