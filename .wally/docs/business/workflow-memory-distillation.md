---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [src/octop_harness/middleware/memory.py, src/octop_harness/middleware/memory_recall.py, src/octop_harness/middleware/checkpoint_backup.py, src/octop_harness/memory/runtime.py, src/octop_harness/memory/llm_client.py, src/octop_harness/memory/checkpoint_activity.py]
symbols: [MemoryMiddleware, checkpoint_retention_policy, RecallCandidate, prepare_checkpoint_backup, MemoryRuntime, HarnessAgentLLMClient, checkpoint_activity]
upstream: [business/index.md, overview/business-architecture.md]
downstream: [business/domain-models/index.md, operations/runbook-and-observability.md]
---

# `WF-04` · 记忆捕获、蒸馏、召回与检查点维护

异步后台闭环：每轮模型回复后捕获 L0 原始事件，idle tick 在专用线程池里蒸馏为 L2 `AtomCard` / L3 实体页并维护 checkpoint；`before_model` 冻结一次召回快照，整轮复用。所有 IO/RPC 失败均 fail-soft，只 WARNING。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: 模型轮次结束 -> src/octop_harness/middleware/memory.py:336 MemoryMiddleware.after_model
  ├─ [Step 1: 召回快照] before_model -> src/octop_harness/middleware/memory_recall.py:168 stamp_recall_snapshot
  │    └-> 每用户轮冻结一次，附加在原始 user 文本与附件之后（README.md:130）
  ├─ [Step 2: L0 捕获] MemoryService.capture_turn -> 后台线程
  │    └-> [失败] logger WARNING，不抛（src/octop_harness/middleware/memory.py:17）
  ├─ [Step 3: JSONL] 写每日日志（jsonl_dir，max_bytes 校验 -> src/octop_harness/middleware/memory.py:397）
  └─ [Step 4: idle tick] src/octop_harness/middleware/memory.py:304 _BackgroundExecutor.submit
       ├─ [guard: dedup] src/octop_harness/middleware/memory.py:114 _claim_reclaim_slot(memory, window)
       │    └-> 同一 Memory 实例窗口内已被其他中间件处理 -> 本轮跳过
       ├─ [Stage pruning] src/octop_harness/middleware/memory.py:215 _prune_checkpoints_if_configured
       │    ├-> src/octop_harness/middleware/memory.py:162 _checkpoint_retention_from_env() -> (keep_last, keep_days)
       │    └-> src/octop_harness/middleware/checkpoint_backup.py:204 prepare_checkpoint_backup 先备份再剪
       ├─ [Stage compacting] src/octop_harness/memory/llm_client.py:57 HarnessAgentLLMClient
       │    ├-> max_retries=0 的独立模型实例（src/octop_harness/llm/factory.py:193）
       │    └-> 仅 transport/transient HTTP 失败重试，backoff 1s→60s
       └─ [Stage done] 写 L2/L3，_PHASE_PERCENT 置 100
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 召回冻结 | `stamp_recall_snapshot` (`src/octop_harness/middleware/memory_recall.py:168`) | 每用户轮一次；`get_recall_candidates` 返回 `()` 表示无命中、`None` 表示禁用/失效 | 系统提示保持稳定，旧 v1 快照逐字重放 | 附加带 source/role 标记的历史引用 |
| 捕获准入 | `MemoryMiddleware.after_model` (`src/octop_harness/middleware/memory.py:336`) | 运行时失败排除；普通排障知识与显式 remember 请求保留 | fail-soft，IO 错误 WARNING | L0 原始事件 + JSONL |
| 保留窗口 | `_checkpoint_retention_from_env` (`src/octop_harness/middleware/memory.py:162`) | `OCTOP_CHECKPOINT_RETENTION=0` → `(None, None)` 关闭；否则 `keep_last` 默认 `_DEFAULT_CHECKPOINT_KEEP_LAST=20`，`keep_days` 由同名 ENV 覆盖 | checkpoint 命中任一限制即保留 | 修剪 `checkpoints.sqlite` |
| 备份模式 | `_parse_backup_mode` (`src/octop_harness/middleware/checkpoint_backup.py:49`) | `first` / `always` / `off`；legacy `1`/`true`/`on`/`yes` 等价 `always` | `first` 只首次尝试；`always` 每次替换且备份失败则推迟修剪 | `memory.sqlite.pre-prune.bak` + `.done` marker |
| 备份空间 | `_required_backup_space` (`src/octop_harness/middleware/checkpoint_backup.py:161`) | DB + WAL + 10% 余量必须放得下 | 不足则 WARNING 后仍继续修剪（非 `always` 时） | 不写残缺备份 |
| 备份过期 | `expire_checkpoint_backups` (`src/octop_harness/middleware/checkpoint_backup.py:105`) | 默认 7 天；`OCTOP_CHECKPOINT_BACKUP_KEEP_DAYS=0` 永久保留 | marker 保留，过期只删备份文件 | 清理 `.bak` |
| Vacuum | `_vacuum_checkpoint_if_needed` (`src/octop_harness/middleware/memory.py:266`) | 可回收字节 ≥ `_VACUUM_RECOMMEND_BYTES = 32MB`（`src/octop_harness/middleware/memory.py:135`）且 `OCTOP_CHECKPOINT_VACUUM` 开 | 增量 vacuum，页数 5000（约 20MB） | 整理 SQLite 页 |
| 辅助模型重试 | `HarnessAgentLLMClient` (`src/octop_harness/memory/llm_client.py:57`) | `memory_aux_max_retries` 默认 2（0~10）；`retry_backoff_s` 默认 1 上限 60 | 仅 transient HTTP 重试；SDK 重试关闭 | 不影响主对话重试预算 |
| 租约保护 | `checkpoint_activity` (`src/octop_harness/memory/checkpoint_activity.py:23`) | call/stream/resume_hitl/history 全程持有；取消先 drain saver I/O | 迟到的 saver 任务被拒绝 | 避免多主机并发修剪 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> queued: idle tick 提交
    queued --> pruning: checkpoint 修剪
    pruning --> compacting: 备份完成
    compacting --> done: 蒸馏写入
    queued --> skipped: 窗口内已被同实例处理
    pruning --> done: 无 eligible checkpoint
```

- **不可违反的业务不变量**：`_VISIBLE_PHASES = {queued, pruning, compacting}`、`_IO_BLOCKING_PHASES = {pruning, compacting}`（`src/octop_harness/middleware/memory.py:95`），宿主进度条依赖 `_PHASE_PERCENT`（`:97`）；召回快照一旦冻结，工具续跑与后续轮次复用历史快照而非刷新（`src/octop_harness/middleware/memory_recall.py:201`），否则共享请求前缀被破坏。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 多个中间件绑定同一 Memory 实例 | `_claim_reclaim_slot` (`src/octop_harness/middleware/memory.py:114`) 用 `WeakKeyDictionary` + `_LAST_RECLAIM_LOCK` | 窗口内合并为一次回收，避免重复 GC |
| 备份写失败 | `prepare_checkpoint_backup` (`src/octop_harness/middleware/checkpoint_backup.py:204`) | `first` 模式 WARNING 后继续修剪；`always` 模式推迟修剪 |
| 记忆运行时关闭 | `MemoryMiddleware.shutdown` 语义 | 立即停止接收后台工作，待已接收 worker 跑完才释放共享 DB 声明 |
| 召回禁用或内容重写 | `get_recall_candidates` (`src/octop_harness/middleware/memory_recall.py:136`) 返回 `None` | 保留已发送内容，旧 v1 历史不回填 |
| 模型蒸馏超时 | `HarnessAgentLLMClient` (`src/octop_harness/memory/llm_client.py:57`) | 按 `memory_aux_*_timeout_s`（30~3600s）与重试预算处理，不阻塞主对话 |
| 记忆写入冲突 | `_review_pending_manual_documents` (`src/octop_harness/middleware/memory.py:61`) | 已证实的冲突退役旧 atom 并生成复核候选，保留证据 |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/memory/runtime.py` | `MemoryRuntime:42` | 本页契约表与调用树 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改阶段/阈值**：同步 `src/octop_harness/middleware/memory.py:97` 的 `_PHASE_PERCENT`、`src/octop_harness/middleware/checkpoint_backup.py:49` 的模式解析、[配置手册](../contracts/configuration.md) 环境变量表与宿主进度展示。
- **改召回快照格式**：同步 `src/octop_harness/middleware/memory_recall.py:77` 的 `_content_hash`、`README.md:130` 的重放约定与 `tests/test_memory_recall_replay.py`；快照元数据在 `wrap_model_call` 前被剥离，宿主中间件只能在 `before_model` 读 `get_recall_candidates`。
- **必跑单测**：`pytest tests/test_memory_core.py tests/test_memory_middleware.py tests/test_memory_recall_boundary.py tests/test_memory_recall_replay.py tests/test_memory_shutdown.py tests/test_checkpoint_backup.py tests/test_checkpoint_activity.py`。
- 存储介质 Writer/Reader 归属见 [领域模型总览](domain-models/index.md)，阶段与阈值在 [记忆与协作组件](../architecture/memory-and-teams.md) 有对应后台任务表。
