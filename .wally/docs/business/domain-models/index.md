---
kind: domain-model
scope: domain-models-index
status: draft
origin: generated
source_paths: [src/octop_harness/config/__init__.py, src/octop_harness/request.py, src/octop_harness/registry.py, src/octop_harness/backends/postgres.py, src/octop_harness/backends/s3_backend.py, src/octop_harness/memory/store.py]
symbols: [HarnessAgentConfig, ProviderConfig, ModelConfig, ChatRequest, AgentEntry, PostgresConfig, S3Config, SharedMemoryStore]
upstream: [business/index.md, overview/glossary.md]
downstream: [business/domain-models/core-entities.md, architecture/index.md]
---

# 核心领域与数据模型总览

本仓没有业务数据库：核心「实体」是冻结配置 dataclass、单次请求对象与内存注册表记录；持久化落在 SQLite checkpoint、octop-memory 的 `memory.sqlite`、每日 JSONL 以及外部后端（对象存储 / Postgres 文件表）。本页界定各模型的业务语义、权威 Writer 与只读 Reader。

## 1. 实体与存储关系图

```mermaid
erDiagram
    HARNESS_AGENT_CONFIG ||--o{ PROVIDER_CONFIG : "providers"
    HARNESS_AGENT_CONFIG ||--o| MEDIA_GENERATION_CONFIG : "media_generation"
    PROVIDER_CONFIG ||--o{ MODEL_CONFIG : "models"
    HARNESS_AGENT_CONFIG ||--o| SECURITY_POLICY : "apply_to_config"
    HARNESS_AGENT_MANAGER ||--o{ AGENT_ENTRY : "registry"
    AGENT_ENTRY ||--|| HARNESS_AGENT : "holds"
    CHAT_REQUEST ||--|| THREAD_CHECKPOINT : "thread_id"
    AGENT_ENTRY ||--o{ THREAD_CHECKPOINT : "streams"
    BACKEND_WORKSPACE ||--o{ FILE_DATA : "virtual paths"
    FILE_DATA ||--o| POSTGRES_ROW : "JSONB content"
    FILE_DATA ||--o| S3_OBJECT : "JSON body"
```

## 2. 精确字段字典（Exact Schema Dictionary）

> 字段名、类型、默认值 100% 取自源码 dataclass / 序列化代码，逐字段明细见 [核心实体](core-entities.md)。

| 实体 / JSON 键路径 | 类型 | 必填 / 默认值 | 枚举值集合与业务约束 | 定义/校验源码锚点 |
|---|---|---|---|---|
| `HarnessAgentConfig.name` | `str` | `"octop-harness"` | 任意非空 | `src/octop_harness/config/__init__.py:576` |
| `HarnessAgentConfig.workspace_dir` | `str \| Path` | `Path.cwd().absolute()` | 绝对路径；相对路径在 `init_workspace` 被拒 | `src/octop_harness/config/__init__.py:591`、`src/octop_harness/init.py:191` |
| `HarnessAgentConfig.protocol` | `str` | `"langgraph"` | 注册表合法值 `langgraph` / `openai` / `mcp` | `src/octop_harness/config/__init__.py:623`、`src/octop_harness/protocols/__init__.py:49` |
| `HarnessAgentConfig.backend` | `Any` | `None` | 13 种 `type` 或 `BackendProtocol` 实例 | `src/octop_harness/config/__init__.py:616`、`src/octop_harness/backends/__init__.py:59` |
| `ProviderConfig.id` | `str` | **必填**（首个位置参数） | 模型引用 `<id>/<model_id>` 的主键 | `src/octop_harness/config/__init__.py:475` |
| `ModelConfig.api_mode` | `Literal` | `"chat_completions"` | `chat_completions` / `responses` | `src/octop_harness/config/__init__.py:368` |
| `ChatRequest.thread_id` | `str \| None` | 自动生成 `uuid4().hex` | 非空；空串在图入口被拒 | `src/octop_harness/request.py:79`、`src/octop_harness/agent.py:851` |
| `ChatRequest.allowed_tools` | `list[str] \| None` | `None`（继承） | 去空、去重，与配置权限求交集 | `src/octop_harness/request.py:174`、`:143` |
| `AgentEntry.agent_id` | `str` | 必填 | 6 位 `[a-z0-9]`，注册表唯一 | `src/octop_harness/registry.py:30`、`:16` |
| `FileData` JSON 信封 | `dict` | — | `content` / `encoding` / `created_at` / `modified_at` | `src/octop_harness/backends/s3_backend.py:17` |
| Postgres 行 | `dict` | — | `path TEXT PRIMARY KEY` + `content JSONB NOT NULL` + 两个时间戳 | `src/octop_harness/backends/postgres.py:250`–`:259` |

## 3. 全库存储介质与读写归属矩阵（Writer / Reader Ownership）

| 存储载体 | 精确表名或路径模板 | 权威写入方（Writers + `路径:行号`） | 读取消费方（Readers + `路径:行号`） | 并发与原子性机制 |
|---|---|---|---|---|
| 内存注册表 | `AgentRegistry._entries: dict[str, AgentEntry]` | `HarnessAgentManager._register_agent` (`src/octop_harness/manager.py:189`) | `manager.get_agent/list_agents/stream` (`src/octop_harness/manager.py:267`、`:338`、`:388`) | 单进程内存；`add` 重复 ID 抛错；不跨进程共享 |
| SQLite checkpoint | `{workspace}/checkpoints.sqlite` | `AsyncSqliteSaver`（`src/octop_harness/agent.py:2255`） | `aget_history` (`src/octop_harness/agent.py:754`)、`graph.aget_state` | 按 `thread_id` 隔离；`checkpoint_activity` 租约（`src/octop_harness/memory/checkpoint_activity.py:23`） |
| 记忆库 | `{workspace}/memory.sqlite` | octop-memory `MemoryService`（`src/octop_harness/middleware/memory.py:336`） | `memory_search` / `memory_get`（`src/octop_harness/builtin/tools/memory_tools.py:115`） | `SharedMemoryStore` 按 `(namespace, DSN)` 复用（`src/octop_harness/memory/store.py:130`） |
| 会话 JSONL | `{workspace}/sessions/*.jsonl` | `MemoryMiddleware` JSONL sink（`src/octop_harness/middleware/memory.py:336`） | 宿主排障读取 | 按日追加，`jsonl_max_bytes` 上限（`:397`） |
| 诊断日志 | `~/.octop-harness/logs/YYYY-MM-DD.log` | `setup_logging`（`src/octop_harness/observability/logging.py:126`） | 宿主 / SRE | 按日轮转，`[agent=...]` 过滤（`:77`） |
| CLI 配置 | `~/.octop-harness/config.json`、`<cwd>/.octop-harness/config.json` | `init`（`src/octop_harness/cli/commands/init_cmd.py:106`）、`config set`（`src/octop_harness/cli/commands/config_cmd.py:64`） | `load_config`（`src/octop_harness/cli/config/loader.py:13`） | **配置存在即不覆盖**（`src/octop_harness/cli/commands/init_cmd.py:106`）；`config.json` 全量覆盖写需先读后合并 |
| 对象存储 / Postgres 文件 | `<prefix><virtual path>` / `{schema}.{table}.path` | `CloudStorageBackend._put_file_data`（`src/octop_harness/backends/cloud_storage_base.py:92`）、`PostgresBackend._put_file_data`（`src/octop_harness/backends/postgres.py:304`） | `_get_file_data` / `BackendWorkspace.read_text` | 100% 参数化 SQL；`create-only` 写需 `backend_write_force`（`src/octop_harness/backends/utils.py:116`） |
| 内置技能版本戳 | `{workspace}/_builtin_skills/.version` | `sync_builtin_skills_to_backend`（`src/octop_harness/builtin/_sync.py:33`） | 同模块 `_is_up_to_date`（`:135`） | 版本不同才全量重同步 |

## 4. 字段增删改共变清单（Schema Change Playbook）

- 新增/重命名 `HarnessAgentConfig` 字段：`src/octop_harness/config/__init__.py:568` 的 dataclass → `to_dict` / `from_dict` 与 `_xxx_to_jsonable` 帮助函数（`:1298`–`:1508`）→ `cli/config/schema.py` 的 `CliConfig` → `tests/test_config/test_serialization.py` → `README.md` 的字段说明。
- 新增/改 `FileData` 键：`src/octop_harness/backends/cloud_storage_base.py:92` 的编码解析 → `src/octop_harness/backends/postgres.py:272` 的 `_normalize_stored` → `src/octop_harness/backends/s3_backend.py:17` 的对象体格式 → `tests/test_backends.py`。
- 新增 checkpoint 状态文件：必须同步 `src/octop_harness/middleware/memory.py:162` 的保留窗口与 `src/octop_harness/middleware/checkpoint_backup.py:74` 的备份策略，否则修剪会删掉新文件。
- 字段级枚举与默认值全集见 [核心实体](core-entities.md)，配置项优先级见 [配置手册](../../contracts/configuration.md)。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/memory/store.py` | `MemoryIdentity:38` | 本页契约表与调用树 |

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `domain-models-index` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
