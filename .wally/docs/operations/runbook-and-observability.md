---
kind: operations
scope: runbook-and-observability
status: draft
origin: generated
source_paths: [src/octop_harness/observability/logging.py, src/octop_harness/observability/langfuse.py, src/octop_harness/middleware/memory.py, src/octop_harness/middleware/checkpoint_backup.py, src/octop_harness/context_usage.py, src/octop_harness/backends/probe.py, src/octop_harness/backends/storage_errors.py]
symbols: [setup_logging, current_log_file, LangfuseTracer, checkpoint_retention_policy, memory_maintenance_status, build_context_usage, probe_backend, classify_probe_exception]
upstream: [contracts/error-codes.md, contracts/configuration.md]
downstream: [operations/pitfalls-and-adr.md, operations/boundary.md]
---

# 可观测性信号与故障定位决策树（Agent Runbook）

本仓无 HTTP 健康检查端点：诊断信号来自日志文件、Langfuse 回调、记忆维护状态、上下文用量估算与 `probe_backend` 连通性探测。本页给出「症状 → 根因 → 源码位置」的确定性排查路径。

## 1. 诊断信号读取入口表

| 信号类别 | 接口 / 磁盘文件位置 | 核心诊断字段 | 源码锚点（`路径:行号`） |
|---|---|---|---|
| 运行期日志 | `~/.octop-harness/logs/YYYY-MM-DD.log` | `[agent=<id>]` 过滤、按日轮转、`DEFAULT_LOG_MAX_BYTES` | `src/octop_harness/observability/logging.py:52`、`:77`、`:126` |
| 当前日志文件 | `current_log_file()` | 绝对路径 | `src/octop_harness/observability/logging.py:217` |
| Langfuse 追踪 | `LangfuseTracer.enrich_request` metadata | `langfuse_user_id` / `langfuse_session_id` / `agent_id` / `source` | `src/octop_harness/observability/langfuse.py:61`–`:73` |
| 记忆维护状态 | `HarnessAgent.memory_maintenance_status` | `idle`/`queued`/`pruning`/`compacting`/`done`/`skipped` + `_PHASE_PERCENT` | `src/octop_harness/agent.py:295`、`src/octop_harness/middleware/memory.py:97` |
| 保留策略视图 | `checkpoint_retention_policy()` | `enabled` / `keep_last` / `keep_days` / `backup_before_prune` / `backup_keep_days` / `vacuum` | `src/octop_harness/middleware/memory.py:179` |
| 备份 marker | `memory.sqlite.pre-prune.done` | 备份尝试结果，决定是否重试 | `src/octop_harness/middleware/checkpoint_backup.py:181` |
| 上下文用量 | `build_context_usage` / `estimate_tokens` | 分段 token 估算、系统提示分区 | `src/octop_harness/context_usage.py:63`、`:432` |
| 后端连通性 | `probe_backend()` 的 `ProbeResult` | `ok` / `message` / `message_key` | `src/octop_harness/backends/probe.py:28`、`:42` |
| 存储错误分类 | `classify_probe_exception` | `probe_*` message_key | `src/octop_harness/backends/storage_errors.py:196` |
| 召回诊断 | `DEBUG` 级 `octop_harness.middleware.memory` | `query_chars` / `query_sha256`（前 16 位十六进制） | `README.md:137`–`:142` |

## 2. 症状 → 根因定位与修复决策树

### 症状 A：Agent 构造失败，报 provider / model 相关 `ValueError`

1. 查 `HarnessAgentConfig.providers` 是否为空或 `default_model` 是否为合法 `<provider>/<model_id>`：`src/octop_harness/agent.py:1440` 与 `src/octop_harness/llm/factory.py:207`。
2. 查环境变量推导结果：`detect_providers_from_env()`（`src/octop_harness/config/env.py:133`）是否因 `HARNESS_PROVIDER_<NAME>_API_KEY` 命名不符正则而漏配。
3. 查 `ModelConfig.enabled`（`src/octop_harness/config/__init__.py:362`）与 `api_mode`/`api_fallback` 组合约束（`:386`–`:389`）。
4. 用 `pytest tests/test_model_factory.py tests/test_config/test_env.py` 复现；错误文本全集见 [错误码字典](../contracts/error-codes.md)。

### 症状 B：后端读写失败或探测返回 `probe_*`

1. 读 `ProbeResult.message_key`（`src/octop_harness/backends/probe.py:28`）定位类别：凭据 / 端点 / 签名 / 超时 / 桶不存在。
2. 对照 [对象存储下游](../integrations/downstream/object-storage.md) 第 4 节的翻译矩阵；S3 兼容存储优先怀疑 `SignatureDoesNotMatch`/`NotImplemented`（`src/octop_harness/backends/s3_backend.py:276`–`:289`）。
3. 查 `BackendWorkspace.resolve_path` 的虚拟路径映射（`src/octop_harness/backends/workspace.py:361`）与 `system_files_path` 是否把文件放到了非预期目录。
4. 跑 `pytest tests/test_backend_probe.py tests/test_storage_errors.py` 验证分类。

### 症状 C：记忆/检查点异常，会话结束日志出现 `degraded`

1. 查 `memory_maintenance_status` 是否卡在 `pruning`/`compacting`（`src/octop_harness/middleware/memory.py:97`）；后台线程池由 `_BG_LOCK`/`_BackgroundExecutor`（`:93`、`:304`）驱动，IO 失败 fail-soft 只 WARNING（`:17`）。
2. 查 `OCTOP_CHECKPOINT_*` 环境变量窗口与 `checkpoint_retention_policy()`（`src/octop_harness/middleware/memory.py:179`）；`keep_last` 默认 20。
3. 查 `memory.sqlite.pre-prune.done` marker 与磁盘余量（`src/octop_harness/middleware/checkpoint_backup.py:161` 要求 DB + WAL + 10% 余量）；`always` 模式备份失败会推迟修剪。
4. 召回异常时开 `DEBUG` 日志比对 `query_sha256` 指纹（`README.md:137`），`memory_recall_inject_enabled=False` 可关自动召回但保留精确重放。
5. 跑 `pytest tests/test_memory_middleware.py tests/test_checkpoint_backup.py tests/test_memory_recall_replay.py`。

### 症状 D：工具调用返回 `Error: ` 文本或模型看不到工具

1. 判断是缺凭据（web search 的 8 个 `*_API_KEY`）、缺可选 extra（带安装提示的 `ImportError`）、还是 `allowed_tools`/`conversation_mode` 过滤（`src/octop_harness/request.py:143`、`:187`）。
2. 渐进加载场景查 `deferred_tools` 与 `ToolSearchMiddleware`（`src/octop_harness/middleware/tool_search.py:126`）是否已召回 schema。
3. MCP 工具缺失查 `aload_mcp_tools` 的 WARNING 日志（`src/octop_harness/mcp.py:248`）与 stdio env 白名单（`src/octop_harness/runtime_env.py:248`）。
4. 对照 [外部客户端下游](../integrations/downstream/external-clients.md) 与 [错误码字典](../contracts/error-codes.md) 定位具体 `Error: ` 文案。

## 3. 全量门禁与升级路径

| 阶段 | 验证动作 | 通过标准 |
|---|---|---|
| 单点复现 | 精准 `pytest tests/test_<module>.py -xvs` | 用例全绿 |
| 模块回归 | 按 [构建与单测映射](dev-and-test.md) 第 2 节跑对应套件 | 无新增失败 |
| 全量门禁 | `make all` | format/lint/typecheck/test 全绿 |
| 发布前 | `make build` + `ls -lh dist/` | wheel + sdist 生成 |
| 发版后 | `.github/workflows/release.yml` 的 publish / github-release / sync-develop | 三个 job 依次成功 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- **新增诊断信号**：同步 `src/octop_harness/observability/logging.py:126` 的 handler 字段、`LangfuseTracer.enrich_request`（`src/octop_harness/observability/langfuse.py:61`）的 metadata 键与 `tests/test_observability/`；新增日志键必须同步脱敏检查，禁止写入 `api_key`。
- **改后台阶段/错误文案**：同步 `src/octop_harness/middleware/memory.py:97` 的 `_PHASE_PERCENT`、`src/octop_harness/middleware/checkpoint_backup.py:49` 的模式解析与 [错误码字典](../contracts/error-codes.md) 的 `degraded` 表。
- **必跑单测**：`pytest tests/test_observability/ tests/test_context_usage.py tests/test_backend_probe.py tests/test_memory_middleware.py`；发布流程见 [部署与运行时](deployment-and-runtime.md)。
