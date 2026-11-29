---
kind: panorama
scope: glossary
status: draft
origin: generated
source_paths: [src/octop_harness/config/__init__.py, src/octop_harness/request.py, src/octop_harness/registry.py, src/octop_harness/protocols/langgraph.py, src/octop_harness/backends/workspace.py]
symbols: [HarnessAgentConfig, ChatRequest, AgentEntry, AgentEventType, BackendWorkspace]
upstream: [INDEX.md]
downstream: [business/domain-models/index.md, architecture/index.md]
---

# 领域术语与代码符号精确映射表

本页消除「用户话术 / 界面文案」与「源码类名、字段名、枚举字面量」之间的命名鸿沟，供 Agent 把自然语言需求翻译成可直接 `Read` 的符号；所有定义位置均为仓库根相对 `path:line`。

## 1. 自然语言术语 ↔ 源码符号映射字典

| 需求/业务常见叫法（含别名/缩写） | 精确技术与业务定义 | 源码对应类 / 表 / 字段 / 枚举 | 权威定义位置（`路径:行号`） |
|---|---|---|---|
| Agent、智能体、助手 | 单个编译后的 LangGraph 图门面，持有 backend、model factory、workspace 与 checkpointer | `HarnessAgent` | `src/octop_harness/agent.py:138` |
| 多 Agent、专家列表、注册中心 | 单进程内存注册表，`agent_id → AgentEntry` | `AgentRegistry` / `AgentEntry` | `src/octop_harness/registry.py:30`、`src/octop_harness/registry.py:51` |
| 管理员、运行时宿主 | 创建/销毁 Agent、共享模型工厂与安全策略的推荐入口 | `HarnessAgentManager` | `src/octop_harness/manager.py:46` |
| 配置、config.json | 冻结 dataclass，声明 provider、backend、memory、middleware 开关 | `HarnessAgentConfig` | `src/octop_harness/config/__init__.py:568` |
| 模型服务商、渠道 | 连接信息 + 模型目录，`id` 是路由主键 | `ProviderConfig` | `src/octop_harness/config/__init__.py:472` |
| 模型、模型档位 | 单个模型的 token 上限、输入模态与 API 模式 | `ModelConfig` | `src/octop_harness/config/__init__.py:330` |
| 一次提问、一轮对话 | 归一化调用参数对象，自动补 `thread_id` | `ChatRequest` | `src/octop_harness/request.py:28` |
| 会话 ID、话题 ID | `thread_id`，LangGraph checkpoint 的键；未传时 `uuid4().hex` | `ChatRequest.__post_init__` | `src/octop_harness/request.py:79` |
| 工作区、workspace | Agent 可见内容的唯一 I/O 门面（L1），本地运行期持久化不走它 | `BackendWorkspace` | `src/octop_harness/backends/workspace.py:361` |
| 后端、backend spec | `type` 字符串或 dict → `BackendProtocol` 实例 | `resolve_backend` | `src/octop_harness/backends/__init__.py:92` |
| 流式事件、chunk | `stream` 产出的带 `type` 字典，类型枚举为 `AgentEventType` | `AgentEventType` | `src/octop_harness/protocols/langgraph.py:68` |
| 技能、skills | 打包在 `builtin/skills/{en,zh}/` 的 SKILL.md 目录，启动时同步到工作区 | `sync_builtin_skills_to_backend` | `src/octop_harness/builtin/_sync.py:33` |
| 记忆、长期记忆 | 经 octop-memory 的 L0 原始事件 → L2 atom → L3 实体页 | `MemoryMiddleware` / `MemoryRuntime` | `src/octop_harness/middleware/memory.py:336`、`src/octop_harness/memory/runtime.py:42` |
| 工具白名单、调用级权限 | 单次调用的工具上限，与配置权限求交集 | `allowed_tools` / `normalize_allowed_tools` | `src/octop_harness/request.py:174` |
| HITL、人工审批 | 图内 interrupt，决策类型 `approve/edit/reject/respond` | `DecisionType` | `src/octop_harness/security/models.py:38` |
| 斜杠命令 | `/stop`、`/model`、`/skills` 等运行时命令，双别名映射 | `RUNTIME_HANDLERS` | `src/octop_harness/slash/handlers.py:106` |

## 2. 易混概念严格辨析（Disambiguation）

| 概念 A（`源码符号`） | 概念 B（`源码符号`） | 关键差异（粒度 / 读写时机 / 存储位置 / 混用后果） | 对照源码锚点 |
|---|---|---|---|
| `root_dir`（后端装配参数） | `workspace_dir`（Agent 推荐工作目录） | 前者只在 `resolve_backend` 构造本地后端时决定虚拟 `/` 落点，对 LLM 不可见；后者是配置字段与 `BackendWorkspace` 的相对路径基准。把两者当成「两棵对等目录树」会写出路径越界代码 | `src/octop_harness/backends/__init__.py:92` vs `src/octop_harness/config/__init__.py:591` |
| `HarnessAgent`（单实例门面） | `HarnessAgentManager`（注册表宿主） | 所有 LLM 对话应走 manager 的 `stream/call`；直接 `HarnessAgent(config)` 仅适合 backend-only 工作，且没有 registry 时 `team_enabled` 是空操作 | `src/octop_harness/agent.py:138` vs `src/octop_harness/manager.py:46` |
| `BackendWorkspace`（L1 内容 I/O） | `checkpoints.sqlite` / `memory.sqlite`（本地运行期持久化） | 模板、技能、媒体、send_file 等 Agent 内容必须经 `agent.workspace`；checkpoint 与记忆库、会话 JSONL、诊断日志用真实 OS fd / DB 驱动直写，属于明确例外 | `src/octop_harness/backends/workspace.py:361` vs `src/octop_harness/agent.py:165` |
| `api_mode="responses"` | `api_fallback="chat_completions"` | 前者选择 `/v1/responses`；后者只在明确报「端点/模型不支持」且尚未流式输出时降级，不掩盖鉴权、限流、超时错误 | `src/octop_harness/config/__init__.py:368` vs `src/octop_harness/llm/factory.py:413` |
| `deferred_tools`（渐进加载） | `tools_disabled`（隐藏工具） | 前者仍按真实名注册、只推迟参数 schema，靠 `tool_search` 召回；后者是从模型工具目录里彻底移除 | `src/octop_harness/config/__init__.py:723` vs `src/octop_harness/config/__init__.py:602` |

## 3. 代码命名与枚举惯例

- **模块/文件前缀约定**：源码一律 `snake_case` 且每个文件带 `from __future__ import annotations`（`AGENTS.md` §7）；技能目录用 `kebab-case`，内部函数以单下划线前缀表示私有。
- **关键状态字面量集合**：`AgentEventType` = `token` / `reasoning` / `tool_call_chunk` / `tool_result` / `state_update` / `state_snapshot` / `custom` / `hitl_required` / `usage`（`src/octop_harness/protocols/langgraph.py:68`）；对话模式 `ask` / `plan` / `craft`（`src/octop_harness/middleware/conversation_mode.py:79`）；`peer_invoke_mode` = `sync` / `async` / `both`（`src/octop_harness/config/__init__.py:713`）。
- **模型引用格式**：统一 `"<provider_id>/<model_id>"`，由 `ChatModelFactory.get_chat_model` 按 `/` 切分查表（`src/octop_harness/llm/factory.py:207`）；`auto` 走 `resolve_for_turn`。
- **backend `type` 全集**：`local_shell` / `filesystem` / `state` / `store` / `composite` / `s3` / `postgres` / `cos` / `oss` / `obs` / `docker` / `cubesandbox` / `opensandbox`（`src/octop_harness/backends/__init__.py:59`）。
- **错误文本惯例**：下游工具失败大多返回以 `Error: ` 开头的纯字符串而非抛异常，模型可见并自行决断（见 [错误码字典](../contracts/error-codes.md)）；媒体生成则抛带 `code` / `category` / `remediation` 的 `MediaGenerationError`（`src/octop_harness/media/errors.py:21`）。

术语与实体字段的完整结构见 [核心领域与数据模型](../business/domain-models/index.md)，组件归类见 [组件技术架构总表](../architecture/index.md)。

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `glossary` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
