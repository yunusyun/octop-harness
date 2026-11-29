---
kind: component
scope: backends-and-storage
status: draft
origin: generated
source_paths: [src/octop_harness/backends/__init__.py, src/octop_harness/backends/workspace.py, src/octop_harness/backends/cloud_storage_base.py, src/octop_harness/backends/utils.py, src/octop_harness/backends/probe.py, src/octop_harness/backends/storage_errors.py, src/octop_harness/backends/composite.py]
symbols: [resolve_backend, DEFAULT_BACKEND_SPEC, BackendWorkspace, CloudStorageBackend, materialize_storage_path, probe_backend, classify_storage_error, MountedCompositeBackend]
upstream: [architecture/index.md, architecture/agent-runtime.md]
downstream: [integrations/index.md, integrations/downstream/object-storage.md]
---

# 后端与存储（数据持久化 / 传输底座组件）

> **边界切分铁律**：本页聚焦**后端解析分发、`BackendWorkspace` L1 门面、云存储基类、路径规则与错误分类**；S3 / COS / OSS / OBS / Postgres / Docker / Cube / OpenSandbox 各自的业务字典与请求参数一律在 `integrations/downstream/` 专页独立展开，本页不省略带过。

`resolve_backend` 把字符串/dict/已有实例统一转成 `BackendProtocol`（`src/octop_harness/backends/__init__.py:92`），默认 `local_shell` + `root_dir="/"` + `virtual_mode=True`（`src/octop_harness/backends/__init__.py:85`）。`BackendWorkspace` 是 Agent 可见内容的唯一 I/O 门面（`src/octop_harness/backends/workspace.py:361`）。

## 1. 后端分发契约（Dispatch Table）

| `type` 值 | Builder（`路径:行号`） | 产物 | 关键 spec 键 | 可选依赖 |
|---|---|---|---|---|
| `local_shell` | `_build_local_shell` (`src/octop_harness/backends/__init__.py:308`) | `HarnessLocalShellBackend` 或 `BubbledLocalShellBackend` | `root_dir`、`virtual_mode` | bwrap（Linux） |
| `filesystem` | `_build_filesystem` (`src/octop_harness/backends/__init__.py:361`) | deepagents `FilesystemBackend` | `root_dir`、`virtual_mode` | 无 |
| `state` / `store` / `composite` | `_build_state` (`:389`) / `_build_store` (`:395`) / `_build_composite` (`:408`) | 内存态 / Store / `MountedCompositeBackend` | `default`、`routes` | 无 |
| `s3` | `_build_s3` (`:488`) | `S3Backend` | `bucket`、`access_key_id`、`secret_access_key`、`endpoint_url`、`prefix`、`addressing_style`、`signature_version` | boto3（核心内置） |
| `cos` / `oss` / `obs` | `_build_cos` (`:522`) / `_build_oss` (`:541`) / `_build_obs` (`:558`) | `CosBackend` / `OssBackend` / `ObsBackend` | `bucket`、`region`、`secret_id`、`secret_key`、`prefix` | `[object-storage]` |
| `postgres` | `_build_postgres` (`:510`) | `PostgresBackend` | `host`、`port`、`database`、`user`、`password`、`table`、`schema`、`prefix` | `[remote-backends]` |
| `docker` | `_build_docker` (`:576`) | `DockerSandbox` | `image`、`sandbox_scope`、`environment`、`environment_file` | `[docker]` |
| `opensandbox` | `_build_opensandbox` (`:595`) | `OpenSandbox` | SDK 连接参数 | `[opensandbox]` |
| `cubesandbox` | `_build_cubesandbox` (`:606`) | `CubeSandbox` | `template`、`octop_user`、`octop_agent`、`octop_scope`、`lock_dsn`、`workspace_backup` | `[cubesandbox*]` |

`_BUILTIN_TYPES` 共 13 个合法值（`src/octop_harness/backends/__init__.py:59`）；dict 缺 `type` 抛 `ValueError`（`:134`），非法值抛 `ValueError` 并列出合法集合（`:148`）。

## 2. 本地持久化契约（SQL / 文件存储）

| 表名 / 磁盘文件路径模式 | 主键 / 唯一约束 | 权威读写函数（`路径:行号`） | 事务、锁与安全约束 |
|---|---|---|---|
| `checkpoints.sqlite`（workspace 下） | LangGraph thread_id + checkpoint ns | `AsyncSqliteSaver` 构造 (`src/octop_harness/agent.py:2255`) | aiosqlite 绑定当前事件循环，禁止跨线程 close |
| `memory.sqlite`（workspace 下） | octop-memory 内部管理 | `SharedMemoryStore` / `hold_shared_memory` (`src/octop_harness/memory/store.py:130`) | 同 namespace+DSN 共享实例，弱引用 `WeakKeyDictionary` 合并回收 |
| `sessions/*.jsonl` | 按日追加 | `MemoryMiddleware` 的 JSONL sink (`src/octop_harness/middleware/memory.py:336`) | `jsonl_max_bytes` 必须为正（`:397`），IO 失败 fail-soft |
| Postgres 文件表（`{schema}.{table}`） | `path TEXT PRIMARY KEY` | `PostgresBackend._init_schema` (`src/octop_harness/backends/postgres.py:246`) | 100% 参数化占位符 `%s`；`_sql_ident` (`:142`) 正则校验表名/模式名防注入 |
| 云存储 `FileData` JSON 对象 | `<prefix><virtual path>` | `CloudStorageBackend._parse_body` / `_encode_file_data` (`src/octop_harness/backends/cloud_storage_base.py:92`) | 对象体形如 `{"content", "encoding", "created_at", "modified_at"}`（`src/octop_harness/backends/s3_backend.py:17`） |

## 3. 通用传输底座与路径规则

| 底座类 / 函数 | 统一能力 | 默认与回退策略 | 源码锚点 |
|---|---|---|---|
| `CloudStorageBackend` | 抽象 `ls/read/write/edit/glob/grep/execute` 到 `_get_file_data` / `_put_file_data` 等原语 | 错误类型经 `_storage_error_types()` 归一；`ls` 结果 `_finalize_ls_entries` (`:67`) 排序去重 | `src/octop_harness/backends/cloud_storage_base.py:92` |
| `BackendWorkspace` | L1 内容 I/O：`resolve_path` / `write_text` / `read_text` / `materialize_local` / `sync_builtin_skills` | 绝对路径读采用「`{root_dir}` 映射 → 原路径」多级 failback；相对路径「root → workspace」 | `src/octop_harness/backends/workspace.py:361`、`:257` |
| `materialize_storage_path` | L0 写入逃生舱，处理不透明存储 key | `is_complete_storage_path` (`:46`) 判定是否已是可直接落盘的完整路径 | `src/octop_harness/backends/utils.py:77` |
| `MountedCompositeBackend` | 把 deepagents 的 conversation_history / media offload 重定向到 workspace | `artifacts_root` 由 `_artifacts_root_for_workspace` (`src/octop_harness/backends/__init__.py:220`) 计算 | `src/octop_harness/backends/composite.py:10` |
| `probe_backend` | 后端连通性往返验证（write→read→delete） | 异常经 `classify_probe_exception` 归一为 `message_key` | `src/octop_harness/backends/probe.py:42` |
| `classify_storage_error` | boto3/COS/OSS/OBS/字符串 → 稳定 `message_key` | `_CODE_KEYS` 20 项 + `_PHRASE_KEYS` 正则表 + `_OP_KEYS` | `src/octop_harness/backends/storage_errors.py:170` |

- **继承/调用本底座的全部下游业务封装清单**：S3 (`src/octop_harness/backends/s3_backend.py:204`)、COS (`src/octop_harness/backends/cos_backend.py:93`)、OSS (`src/octop_harness/backends/oss_backend.py:63`)、OBS (`src/octop_harness/backends/obs_backend.py:72`)、Postgres (`src/octop_harness/backends/postgres.py:209`)，详见 [上下游集成总览](../integrations/index.md)。

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

1. **新增 backend `type`**：必须先扩展 `src/octop_harness/backends/__init__.py:59` 的 `_BUILTIN_TYPES`，再写 `_build_<type>` 并在 `resolve_backend` 的 if 链（`:155`–`:197`）加分支；漏改集合会让合法 spec 在分发前被拒。
2. **改 `BackendWorkspace.resolve_path` 语义**：同步 `src/octop_harness/backends/workspace.py:257` 的 `_rewrite_row_path`、`src/octop_harness/backends/utils.py:146` 的 `relative_virtual_path` 与 `AGENTS.md` §7 的路径表；`../` 逃逸必须继续抛 `PermissionError`。
3. **改 `FileData` 序列化**：`src/octop_harness/backends/cloud_storage_base.py:92` 的编码/解析与 Postgres `_normalize_stored`（`src/octop_harness/backends/postgres.py:272`）、S3 body 格式（`src/octop_harness/backends/s3_backend.py:17`）三处必须同步。
4. **必跑单测**：`pytest tests/test_backends.py tests/test_backends_utils.py tests/test_backend_probe.py tests/test_workspace.py tests/test_s3_compat.py tests/test_postgres_spec.py tests/test_storage_errors.py`，全量 `make all`。
5. 各云厂商的请求字典 Key 与返回解包字段见 [对象存储下游](../integrations/downstream/object-storage.md)；沙箱命令与环境变量字典见 [沙箱后端下游](../integrations/downstream/sandbox-backends.md)。
