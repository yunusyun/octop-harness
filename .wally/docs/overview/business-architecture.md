---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [src/octop_harness/agent.py, src/octop_harness/manager.py, src/octop_harness/init.py, src/octop_harness/middleware/memory.py, src/octop_harness/security/models.py, src/octop_harness/request.py]
symbols: [HarnessAgent, HarnessAgentManager, init_workspace, MemoryMiddleware, SecurityPolicy, ChatRequest]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

本仓面向的调用角色是「宿主应用开发者、终端用户与 IDE/终端 AI」，业务目标是**把 deepagents 的 `create_deep_agent` 包装成可投产的库**：一次配置即可获得多 provider 模型路由、分层记忆、可插拔工作区与沙箱、工具/技能/子 Agent 目录及安全策略，而 HTTP 服务、定时任务、UI 与登录明确划归宿主应用（`AGENTS.md` §2）。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源"]
        Dev["宿主应用 / Python SDK"]
        Term["终端用户 / octop-harness CLI"]
        Ide["IDE / 终端 AI (ACP stdio)"]
        Mcp["MCP Client / 插件宿主"]
    end
    subgraph domains ["业务能力域"]
        D1["DOM-01 装配与多 Agent 编排"]
        D2["DOM-02 对话与工具执行"]
        D3["DOM-03 记忆与检查点"]
        D4["DOM-04 工作区与资源播种"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["HarnessAgent / Manager"]
        C2["中间件管线"]
        C3["后端与存储适配"]
        C4["LLM / 搜索 / 媒体下游"]
    end
    Dev --> D1
    Term --> D2
    Ide --> D2
    Mcp --> D2
    D1 --> C1
    D2 --> C2
    D2 --> C4
    D3 --> C2
    D3 --> C3
    D4 --> C3
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 装配与多 Agent 编排 | 解析 `HarnessAgentConfig`、解析 backend、编译 LangGraph 图、注册/重建/销毁 Agent | `HarnessAgentConfig`、`AgentEntry` | `src/octop_harness/agent.py`、`manager.py`、`registry.py` | 未配置 provider 时 `HarnessAgent` 构造直接抛 `ValueError`（`src/octop_harness/agent.py:1440`）；`agent_id` 6 位随机且最多重试 100 次（`src/octop_harness/registry.py:20`） | [业务总表](../business/index.md) |
| `DOM-02` | 对话与工具执行 | `ChatRequest` 归一化、`call/stream`、模型路由、工具白名单、HITL 恢复、斜杠命令 | `ChatRequest`、`RunnableConfig.configurable` | `src/octop_harness/request.py`、`protocols/langgraph.py`、`middleware/` | Ask/Plan 模式强制 `skills=[]` 并清空 MCP（`src/octop_harness/request.py:187`）；`allowed_tools` 与配置权限求交集（`src/octop_harness/request.py:143`） | [对话主流程](../business/workflow-agent-chat.md) |
| `DOM-03` | 记忆与检查点 | 每轮 L0 捕获、后台 L2/L3 蒸馏、召回快照、checkpoint 保留与备份 | `RecallCandidate`、`memory.sqlite`、`checkpoints.sqlite` | `src/octop_harness/memory/`、`middleware/memory.py` | 默认保留最近 20 个 checkpoint，可用 `OCTOP_CHECKPOINT_KEEP_LAST` 覆盖（`src/octop_harness/middleware/memory.py:134`） | [记忆蒸馏流程](../business/workflow-memory-distillation.md) |
| `DOM-04` | 工作区与资源播种 | 播种 `AGENTS.md`/`MEMORY.md` 模板、同步内置技能与子 Agent、写默认 config.json | `InitResult` | `src/octop_harness/init.py`、`builtin/_sync.py`、`cli/commands/init_cmd.py` | `workspace_dir` 必须是绝对路径（`src/octop_harness/init.py:191`）；默认 `overwrite=False` 不覆盖用户文件（`src/octop_harness/init.py:149`） | [工作区初始化流程](../business/workflow-workspace-init.md) |

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（路由 / 定时器 / 命令） | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 工作区初始化与资源播种 | `octop-harness init`（`src/octop_harness/cli/commands/init_cmd.py:64`） | `init_workspace` → `BackendWorkspace` → `sync_builtin_skills_to_backend` → `config.json` | 无模板 → 模板已创建 / 跳过 | [工作区初始化流程](../business/workflow-workspace-init.md) |
| `WF-02` | Agent 创建与图装配 | `HarnessAgentManager.create_agent`（`src/octop_harness/manager.py:249`） | `AgentRegistry.add` → `HarnessAgent.__init__` → `resolve_backend` → `create_deep_agent` | 未注册 → 已注册可调用 | [对话主流程](../business/workflow-agent-chat.md) |
| `WF-03` | 单次对话 / 流式生成 / HITL 恢复 | `call` / `stream` / `resume_hitl`（`src/octop_harness/agent.py:595`、`:622`、`:686`） | 中间件管线 → `ChatModelFactory` → 工具节点 → checkpointer | `queued` → 运行 → 完成 / 中断待审批 | [对话主流程](../business/workflow-agent-chat.md) |
| `WF-04` | 记忆捕获、蒸馏与召回 | `MemoryMiddleware.after_model` + 后台 idle tick（`src/octop_harness/middleware/memory.py:336`） | `capture_turn` → 后台线程池蒸馏 → `memory_search/get` → 召回快照 | L0 → L2/L3；`idle/queued/pruning/compacting/done` | [记忆蒸馏流程](../business/workflow-memory-distillation.md) |
| `WF-05` | ACP 外部会话驱动 | ACP `prompt`（`src/octop_harness/acp/server.py:188`） | `HarnessACPAgent` → `manager.stream` → `session_update` 增量事件 | 会话新建 → 流式输出 → `end_turn` | [公共与 ACP 接口](../contracts/api/public-and-acp.md) |
| `WF-06` | 打包与 PyPI 发布 | `v*` tag 触发 `.github/workflows/release.yml` | `make test` → `make build` → `pypa/gh-action-pypi-publish` → GitHub Release | 源码 → wheel/sdist → 已发布 | [部署与运行时](../operations/deployment-and-runtime.md) |

## 4. 全局业务不变量（不可破坏的业务红线）

1. **库而非应用边界**：不得在本仓新增 HTTP server、cron 守护、UI、登录或向量持久化；宿主应用负责组装（`AGENTS.md` §7、§10，`README.md:68`）。越界改动会破坏「零依赖核心安装」承诺。
2. **L1 内容 I/O 唯一入口**：Agent 可见/使用的模板、技能、媒体、send_file 内容读写必须经 `BackendWorkspace`（`src/octop_harness/backends/workspace.py:361`）；禁止 `Path(workspace_dir).read_text()` 旁路（`AGENTS.md` §5）。checkpoint / 记忆库 / 日志是显式例外（`src/octop_harness/agent.py:165`）。
3. **配置冻结与序列化对称**：`HarnessAgentConfig` 是 frozen dataclass，新增字段必须同步 `to_dict` / `from_dict` 及 `_xxx_to_jsonable` 帮助函数（`src/octop_harness/config/__init__.py:1`、`AGENTS.md` §8）；`ProviderConfig.id` 为首个必填位置参数（`src/octop_harness/config/__init__.py:475`）。
4. **凭据安全**：`api_key` 字段带 `repr=False`（`src/octop_harness/config/__init__.py:88`），CLI `agent show` 只显示前后各 4 位掩码（`src/octop_harness/cli/commands/agent_cmd.py:125`）；PII 中间件默认 `mask` 覆盖 input/output/tool_results（`src/octop_harness/security/models.py:76`）。
5. **Ask/Plan 只读收紧**：`_restrict_ask_plan_config` 强制清空 `skills` 与 `mcp_servers` 并移除 `mcp_use_default`（`src/octop_harness/request.py:187`），任何新增透传字段都必须在此处复核是否绕过该收紧。
6. **发版门禁**：`make all`（format + lint + typecheck + test）为 ship bar，pre-commit 与 CI 执行同一套（`Makefile:106`、`.github/workflows/ci.yml:40`）；`v*` 只允许打在 `main` 合并后的 tip（`AGENTS.md` §12）。

业务用例到接口/错误码/配置的交叉索引见 [业务能力总表](../business/index.md)，技术分层见 [系统技术架构](system-architecture.md)。

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `business-architecture` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
