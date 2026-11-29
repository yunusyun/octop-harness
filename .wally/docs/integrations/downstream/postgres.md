---
kind: downstream-contract
scope: postgres
status: draft
origin: generated
source_paths: [src/octop_harness/backends/postgres.py, src/octop_harness/backends/cube_sandbox.py, src/octop_harness/backends/cube_workspace.py, src/octop_harness/memory/checkpoint_activity.py]
symbols: [PostgresConfig, PostgresBackend, postgres_config_kwargs, _init_schema, _creation_lock, checkpoint_activity]
upstream: [integrations/index.md, architecture/backends-and-storage.md]
downstream: []
---

# 下游出向接口契约：PostgreSQL（工作区文件表 + 跨主机锁）

Postgres 在本仓承担两个独立职责：① `PostgresBackend` 把虚拟文件存成 JSONB 行（`src/octop_harness/backends/postgres.py:209`）；② 托管 CubeSandbox 用同一 DSN 做跨主机创建锁（`src/octop_harness/backends/cube_sandbox.py:373`）。所有 SQL 均为参数化占位符，标识符经正则白名单校验。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装文件 | `src/octop_harness/backends/postgres.py` | 连接串解析、SQL 拼装、行解包 |
| 底层传输底座 | `psycopg`（`[remote-backends]` extra，`pyproject.toml:59`） | `src/octop_harness/backends/postgres.py:148` |
| 合法字段集合 | `DEFAULT_POSTGRES_CONFIG_FIELDS` 13 项 | `src/octop_harness/backends/postgres.py:31` |
| URI 键 | `connection_string` / `dsn`（`_URI_KEYS`） | `src/octop_harness/backends/postgres.py:26` |
| URI scheme | `postgres` / `postgresql` | `src/octop_harness/backends/postgres.py:27` |
| 默认连接参数 | `port=5432`、`database="postgres"`、`user="postgres"`、`table="files"`、`schema="public"`、`sslmode="prefer"`、`connection_timeout=30.0`、池 1~20、`max_idle_seconds=300.0` | `src/octop_harness/backends/postgres.py:159`–`:175` |
| 成功判定 | `psycopg.connect` 成功 + `CREATE TABLE IF NOT EXISTS` 幂等 | `src/octop_harness/backends/postgres.py:246` |
| 注入防护 | `_sql_ident` 用 `^[A-Za-z_][A-Za-z0-9_]*$` 校验 schema/table | `src/octop_harness/backends/postgres.py:142` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `PostgresConfig.from_kwargs` | `_build_postgres` | 后端解析 `type="postgres"` | `src/octop_harness/backends/__init__.py:510` |
| `PostgresBackend` 各读写 | `BackendWorkspace` / deepagents 文件工具 | 全部 Agent 文件操作 | `src/octop_harness/backends/workspace.py:361` |
| `_creation_lock(dsn, identity)` | `CubeSandbox._attach_managed` | 托管沙箱创建/复用 | `src/octop_harness/backends/cube_sandbox.py:150` |
| `OCTOP_CUBESANDBOX_LOCK_DSN` | 环境变量读取 | 托管沙箱元数据 | `src/octop_harness/backends/cube_sandbox.py:144` |
| `checkpoint_activity` | `HarnessAgent` 的 call/stream/history | 协调 PostgreSQL 检查点保留 | `src/octop_harness/memory/checkpoint_activity.py:23` |

## 3. 连接参数字典与 SQL 契约（Full Dict Schemas）

### 3.1 `PostgresConfig` 字段表（`src/octop_harness/backends/postgres.py:159-206`）

| 字典键 | 类型 | 必填 | 默认值 | 转换规则 | 锚点 |
|---|---|---|---|---|---|
| `host` | `str` | 是 | — | 空则 `ValueError("PostgresConfig.host is required")` | `:162`、`:178` |
| `port` | `int` | 否 | `5432` | URI port 经 `int()` 转换，失败抛 `invalid postgres connection_string` | `:163`、`:121`–`:126` |
| `database` | `str` | 否 | `"postgres"` | `dbname` 或 `database` 二选一 | `:164`、`:127` |
| `user` | `str` | 否 | `"postgres"` | URI username 经 `unquote` | `:165`、`:103` |
| `password` | `str` | 否 | `""` | URI password 经 `unquote`；**异常信息不回显密码** | `:166`、`:105` |
| `table` | `str` | 否 | `"files"` | `_sql_ident` 校验 | `:167`、`:181` |
| `schema` | `str` | 否 | `"public"` | `_sql_ident` 校验 | `:168`、`:180` |
| `sslmode` | `str` | 否 | `"prefer"` | 可由 URI query `?sslmode=` 覆盖 | `:169`、`:110`–`:112` |
| `connection_timeout` | `float` | 否 | `30.0` | `conninfo` 里 `max(1, int(...))` 作为 `connect_timeout` | `:170`、`:195` |
| `prefix` | `str` | 否 | `""` | `strip("/")` | `:171`、`:182` |
| `min_pool_size` / `max_pool_size` | `int` | 否 | `1` / `20` | 传给 deepagents-backends（如安装） | `:172`–`:173` |
| `max_idle_seconds` | `float` | 否 | `300.0` | 池空闲回收 | `:174` |
| `extra` | `dict` | 否 | `{}` | 未知 spec 键收进 extra 并 WARNING | `:175`、`:76` |

`postgres_config_kwargs`（`:52`）合并规则：先解析 URI 得到 split 字段，**显式 split 字段覆盖 URI**（`:70`–`:74`），未知键丢弃并 `logger.warning("ignoring unknown postgres backend spec key %r")`（`:76`）。

### 3.2 发出的 SQL 字典与参数

| SQL 动作 | 语句骨架 | 参数占位符 | 锚点 |
|---|---|---|---|
| 建 schema | `CREATE SCHEMA IF NOT EXISTS {schema}` | 标识符已白名单校验 | `:249` |
| 建表 | `CREATE TABLE IF NOT EXISTS {qualified} (path TEXT PRIMARY KEY, content JSONB NOT NULL, created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(), modified_at TIMESTAMPTZ NOT NULL DEFAULT NOW())` | 无 | `:250`–`:259` |
| 建索引 | `CREATE INDEX IF NOT EXISTS idx_{table}_path_prefix ON {qualified} (path text_pattern_ops)` | 无 | `:260`–`:265` |
| 读文件 | `SELECT content FROM {qualified} WHERE path = %s` | `(key,)` | `:296`–`:299` |
| 写文件 | `INSERT INTO {qualified} (path, content, created_at, modified_at) VALUES (%s, %s, NOW(), NOW()) ON CONFLICT (path) DO UPDATE SET content = EXCLUDED.content, modified_at = NOW()` | `(key, Jsonb(dict(file_data)))` | `:309`–`:318` |
| 目录标记 | 同上但 `DO NOTHING`，`Jsonb({})` | `(key, Jsonb({}))` | `:324`–`:333` |
| `ls` 文件行 | `SELECT path, content, modified_at FROM {qualified} WHERE path LIKE %s AND path NOT LIKE %s ORDER BY path` | `(like_all, like_nested)` | `:344`–`:352` |
| `ls` 目录行 | `SELECT DISTINCT split_part(substr(path, %s), '/', 1) ...` | `(len(prefix_key)+1, like_nested)` | `:353`–`:361` |
| 复制 | `INSERT INTO ... SELECT %s, content, NOW(), NOW() FROM ... WHERE path = %s ON CONFLICT ...` | `(dest_key, src_key)` | `:429`–`:441` |
| 删除 | `DELETE FROM {qualified} WHERE path = %s` / `LIKE %s` | `(key,)` / `(like,)` | `:447`、`:454` |

### 3.3 返回行解包规则

| 下游返回键 | 类型 | 本仓提取 / 转换 | 锚点 |
|---|---|---|---|
| `content`（JSONB）为 `str` | `str` | `_parse_body` 还原 `FileData` | `src/octop_harness/backends/postgres.py:275`–`:276` |
| `content` 为 `dict` 且含 `content` | `dict` | 旧版行：若 `content` 是 list 则 `"\n".join(...)` 转字符串；读 `encoding` / `created_at` / `modified_at` | `src/octop_harness/backends/postgres.py:277`–`:289` |
| `ls` 文件的 `content.content` | `str`/`list` | `len(body.encode("utf-8"))` 或 `len(body)` 作为 `size` | `src/octop_harness/backends/postgres.py:367`–`:372` |
| `modified_at` | `TIMESTAMPTZ` | `str(modified_at)` 回填 `FileInfo` | `src/octop_harness/backends/postgres.py:373`–`:374` |

## 4. 跨主机锁与错误翻译

| 下游条件 | 本仓行为 | 锚点 |
|---|---|---|
| 未安装 `psycopg` | `ImportError("Postgres backend requires 'psycopg'. Install with: pip install 'octop-harness[remote-backends]'.")` | `src/octop_harness/backends/postgres.py:148`–`:155` |
| `connection_string` 无法解析 | `ValueError("invalid postgres connection_string")`，不回显密码 | `src/octop_harness/backends/postgres.py:89`、`:96`、`:126` |
| 非法 schema/table 标识符 | `ValueError("invalid postgres identifier: ...")` | `src/octop_harness/backends/postgres.py:144` |
| 托管 CubeSandbox 缺 DSN | `ValueError("Managed CubeSandbox requires OCTOP_CUBESANDBOX_LOCK_DSN or lock_dsn")` | `src/octop_harness/backends/cube_sandbox.py:146` |
| 锁身份 | `{"octop_user", "octop_agent", "octop_scope"}`；`scope="user"` 时删除 `octop_agent` 再参与锁 | `src/octop_harness/backends/cube_sandbox.py:99`、`:147`–`:150` |
| 密码认证失败 | `classify_storage_error` 归一为 `probe_invalid_credentials` | `src/octop_harness/backends/storage_errors.py:92` |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/backends/cube_workspace.py` | `CubeWorkspaceError:27` | 本页契约表与调用树 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **改表结构**：同步 `src/octop_harness/backends/postgres.py:246` 的 `_init_schema`、`_put_file_data`（`:304`）、`_normalize_stored`（`:272`）与 `tests/test_postgres_spec.py` / `tests/test_postgres_live.py`；旧版 `content` 为行数组的兼容逻辑不可删。
- **改连接字段**：同步 `DEFAULT_POSTGRES_CONFIG_FIELDS`（`:31`）、`PostgresConfig` dataclass（`:159`）、`conninfo`（`:191`）与 `_map_libpq_dict`（`:116`）；新增键未加入集合会被静默丢弃且只 WARNING。
- **特殊协议陷阱**：`table` / `schema` 只能匹配 `[A-Za-z_][A-Za-z0-9_]*`，不允许带 schema 限定或引号；`LIKE` 前缀查询必须同时排除 `like_nested` 才不会把子目录文件当成直属文件；PostgreSQL checkpoint 表是**跨主机共享**，启用协调保留前所有运行时都要接入 `checkpoint_activity`（`README.md:397`）。
- **必跑单测**：`pytest tests/test_postgres_spec.py tests/test_postgres_live.py tests/test_cube_sandbox.py tests/test_checkpoint_activity.py`。
- 沙箱侧的命令/环境字典见 [沙箱后端下游](sandbox-backends.md)，环境变量 `OCTOP_CUBESANDBOX_LOCK_DSN` 见 [配置手册](../../contracts/configuration.md)。
