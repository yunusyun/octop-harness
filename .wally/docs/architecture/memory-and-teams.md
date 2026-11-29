---
kind: component
scope: memory-and-teams
status: draft
origin: generated
source_paths: [src/octop_harness/memory/runtime.py, src/octop_harness/memory/store.py, src/octop_harness/memory/checkpoint_activity.py, src/octop_harness/memory/llm_client.py, src/octop_harness/middleware/checkpoint_backup.py, src/octop_harness/teams/processor.py, src/octop_harness/teams/inbox.py]
symbols: [MemoryRuntime, SharedMemoryStore, checkpoint_activity, HarnessAgentLLMClient, prepare_checkpoint_backup, TeamProcessor, HarnessAgentInboxManager]
upstream: [architecture/middleware-pipeline.md, architecture/index.md]
downstream: [business/workflow-memory-distillation.md, contracts/configuration.md]
---

# 记忆与协作（定时 / 异步 Worker 组件）

本组件承载本仓**唯一的后台异步工作**：记忆 L0 捕获→L2/L3 蒸馏、checkpoint 保留/备份、以及 team peer inbox 的同步/异步回复处理。触发源是 `MemoryMiddleware` 钩子与 idle tick，执行体是专用小线程池，**不使用 Agent 的主 asyncio loop**（`src/octop_harness/middleware/memory.py:89`）。

## 1. 后台任务类型全集（Job Registry）

| 任务标识（Kind） | 触发源 | 间隔 / 超时阈值（配置键） | 执行主函数（`路径:行号`） | 最终状态/产物落点 |
|---|---|---|---|---|
| `capture-turn` | `MemoryMiddleware.after_model` | 无（每轮） | `capture_turn` via `MemoryService`（`src/octop_harness/middleware/memory.py:336`） | L0 原始事件 + 每日 JSONL |
| `extract-distill` | 后台 idle tick | `memory_extract_idle_seconds` 默认 30s | `HarnessAgentLLMClient` (`src/octop_harness/memory/llm_client.py:57`) | L2 `AtomCard` / L3 实体页 |
| `checkpoint-prune` | idle maintenance | 默认保留最近 20 个（`_DEFAULT_CHECKPOINT_KEEP_LAST`） | `_prune_checkpoints_if_configured` (`src/octop_harness/middleware/memory.py:215`) | 清理后的 `checkpoints.sqlite` |
| `checkpoint-backup` | 修剪前 | `OCTOP_CHECKPOINT_BACKUP_BEFORE_PRUNE` 默认 `first` | `prepare_checkpoint_backup` (`src/octop_harness/middleware/checkpoint_backup.py:204`) | `memory.sqlite.pre-prune.bak` + `.done` marker |
| `checkpoint-vacuum` | 空间超 32MB 时 | `OCTOP_CHECKPOINT_VACUUM` 默认 0（关） | `_vacuum_checkpoint_if_needed` (`src/octop_harness/middleware/memory.py:266`) | SQLite 增量 vacuum |
| `peer-reply` | inbox 投递 | `max_concurrency >= 1`（`src/octop_harness/teams/inbox.py:80`） | `TeamProcessor` (`src/octop_harness/teams/processor.py:42`) | 回复事件 / followup 任务 |
| `manual-review` | 会话结束/空闲 | 每批 `_MANUAL_REVIEW_BATCH = 20` | `_review_pending_manual_documents` (`src/octop_harness/middleware/memory.py:61`) | 冲突原子退役与候选 |

## 2. 执行流与并发控制调用树

```text
MemoryMiddleware._BackgroundExecutor (src/octop_harness/middleware/memory.py:304)
  ├─ [lock] _BG_LOCK 保护全局池单例 (src/octop_harness/middleware/memory.py:93)
  ├─ [dedup] _claim_reclaim_slot(memory, window) (src/octop_harness/middleware/memory.py:114)
  │    └-> 同一 Memory 实例在 window 内只跑一次回收（WeakKeyDictionary + _LAST_RECLAIM_LOCK）
  ├─ [prune] _checkpoint_retention_from_env (src/octop_harness/middleware/memory.py:162)
  │    ├─ [if OCTOP_CHECKPOINT_RETENTION=0] -> 返回 (None, None) 关闭保留
  │    └─ keep_last 默认 20，keep_days 由 OCTOP_CHECKPOINT_KEEP_DAYS 覆盖
  ├─ [backup] checkpoint_backup_policy_from_env (src/octop_harness/middleware/checkpoint_backup.py:74)
  │    ├─ 模式解析：first / always / off（legacy 1/true/on/yes 等价 always）
  │    └─ _required_backup_space 检查 DB + WAL + 10% 余量 (src/octop_harness/middleware/checkpoint_backup.py:161)
  ├─ [extract] HarnessAgentLLMClient (src/octop_harness/memory/llm_client.py:57)
  │    ├─ 独立 ChatModelFactory.get_chat_model(ref, max_retries=0) 关闭 SDK 重试
  │    ├─ 仅 transport/transient HTTP 失败重试，memory_aux_max_retries 默认 2（0~10）
  │    └─ retry_backoff 1s 起翻倍到 60s
  └─ [scope] checkpoint_activity(checkpointer, thread_id) (src/octop_harness/memory/checkpoint_activity.py:23)
       └-> 跨 call/stream/resume_hitl/history 持有活动租约，取消时 drain saver I/O
```

## 3. 任务状态机与阶段契约

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> queued: 提交后台任务
    queued --> pruning: checkpoint 修剪
    pruning --> compacting: 记忆蒸馏
    compacting --> done: 写入完成
    pruning --> skipped: 窗口内已被其他中间件处理
    compacting --> done: fail-soft 降级
```

| 状态存储与轮询机制 | 代码实现细节 | 源码锚点（`路径:行号`） |
|---|---|---|
| 阶段百分比 | `_PHASE_PERCENT` = idle 0 / queued 8 / pruning 32 / compacting 68 / done 100 / skipped 100 | `src/octop_harness/middleware/memory.py:97` |
| 可见阶段集合 | `_VISIBLE_PHASES` = `{queued, pruning, compacting}`；`_IO_BLOCKING_PHASES` = `{pruning, compacting}` | `src/octop_harness/middleware/memory.py:95`–`:96` |
| 备份 marker 幂等 | `memory.sqlite.pre-prune.done` 记录尝试结果，删除 marker 才会再试一次 | `src/octop_harness/middleware/checkpoint_backup.py:181` |
| 共享记忆句柄 | `SharedMemoryStore` 按 `(namespace, DSN)` 复用；`hold_shared_memory` 在 remove-then-create 期间钉住后端/连接池 | `src/octop_harness/memory/store.py:130`、`:211` |
| 进程重启影响 | 注册表与后台任务均为内存态，重启即清空；持久化 checkpoint / memory.sqlite 保留 | `src/octop_harness/manager.py:47` |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/memory/runtime.py` | `MemoryRuntime:42` | 本页契约表与调用树 |
| `src/octop_harness/memory/checkpoint_activity.py` | `_settle:12` | 本页契约表与调用树 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改阶段枚举**：同步 `src/octop_harness/middleware/memory.py:97` 的 `_PHASE_PERCENT`、宿主进度条（[CLI 组件](cli.md)）与 `tests/test_memory_middleware.py`、`tests/test_checkpoint_backup.py`。
- **改保留/备份环境变量**：`src/octop_harness/middleware/memory.py:162` 的 `_checkpoint_retention_from_env` 与 `src/octop_harness/middleware/checkpoint_backup.py:74` 的策略解析必须成对修改，并同步 [配置手册](../contracts/configuration.md)。
- **单测隔离铁律**：记忆后台线程会在 `tmp_path` 上并发读写，新增测试须复用 `tests/conftest.py` 的 fixture 并 `aclose()` drain 后台任务；`OCTOP_CHECKPOINT_RETENTION=0` 可关闭保留逻辑避免干扰（见 [构建与单测映射](../operations/dev-and-test.md)）。
- **必跑单测**：`pytest tests/test_memory_core.py tests/test_memory_middleware.py tests/test_memory_shutdown.py tests/test_memory_restore_pause.py tests/test_checkpoint_activity.py tests/test_teams/`。
- 业务状态迁移与补偿回滚详见 [记忆蒸馏流程](../business/workflow-memory-distillation.md)；环境变量全集见 [配置手册](../contracts/configuration.md)。
