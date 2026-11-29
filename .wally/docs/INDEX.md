# octop-harness · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档；可先用 `Read(limit=15)` 读顶部 8 键 YAML 头，确认 `source_paths`、`symbols`、`status` 再决定是否深读。
> 2. **草稿复核纪律**：全部 38 篇带 YAML 头的 codewiki 子页均为 `status: draft`、`origin: generated`（源码提取草稿）。从文档拿到 `path:line`（`符号名`）、下游请求字典键与「共变耦合与修改清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现；语义近邻弱命中不等于原词被覆盖。
> 3. **人工精修保护**：标记为 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑严禁覆盖；本次快照全库未发现此类页面。基准提交：`chore/wally-init-20261129-c72900` @ `36cf15cf4d6ecb72c6288c259d0286ead012941c`。YAML 头内 `upstream` / `downstream` 均为相对 `.wally/docs/` 根的路径；正文站内互链为相对当前页的路径。

`octop-harness`（`pyproject.toml:8` 版本 1.0.13）是发布到 PyPI 的 **Python Agent 运行时库**，不是常驻服务：以 `deepagents.create_deep_agent` 为内核，向上提供 `HarnessAgent` / `HarnessAgentManager` 编程接口、终端 CLI、ACP stdio 协议与 MCP 工具加载，向下把模型、记忆、工作区后端、沙箱、对象存储与联网搜索封装成可替换适配层（`src/octop_harness/agent.py:138`、`src/octop_harness/manager.py:46`）。全站标题与正文使用 `zh-CN`；源码路径、符号名、YAML 键与字典 Key 保持英文原样。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游** | [参数组装与字段映射](integrations/topology-and-mapping.md) → `integrations/downstream/` 对应目标页 → [入向接口参考](contracts/api-reference.md) |
| **新增/修改对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [CLI 与斜杠命令](contracts/api/cli-and-slash.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游接口 / 改下游返回解析** | [上下游集成总览](integrations/index.md) → `integrations/downstream/` 对应目标页 → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转** | [业务能力总表](business/index.md) → [对话主流程](business/workflow-agent-chat.md) → [核心数据模型](business/domain-models/index.md) |
| **新增/修改后台异步任务或记忆蒸馏** | [记忆与协作组件](architecture/memory-and-teams.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **改仓库构建、发版或 CI** | [构建与单测映射](operations/dev-and-test.md) → [部署与运行时](operations/deployment-and-runtime.md) → [认知边界声明](operations/boundary.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查；表中已覆盖 `src/octop_harness/` 全部顶层与二级源码目录。

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `src/octop_harness/agent.py`、`manager.py`、`registry.py`、`request.py` | `Core Engine`（装配与注册表） | [Agent 运行时](architecture/agent-runtime.md) | [对话主流程](business/workflow-agent-chat.md) |
| `src/octop_harness/middleware/` | `Core Engine`（图中间件管线） | [中间件管线](architecture/middleware-pipeline.md) | [配置手册](contracts/configuration.md) |
| `src/octop_harness/cli/` | `UI / CLI` | [终端 CLI](architecture/cli.md) | [CLI 与斜杠命令](contracts/api/cli-and-slash.md) |
| `src/octop_harness/acp/` | `API Service`（ACP stdio 协议） | [ACP 服务](architecture/acp-server.md) | [公共与 ACP 接口](contracts/api/public-and-acp.md) |
| `src/octop_harness/backends/` | `Data & Adapter` | [后端与存储](architecture/backends-and-storage.md) | [对象存储下游](integrations/downstream/object-storage.md) |
| `src/octop_harness/memory/`、`teams/`、`middleware/memory.py` | `Async Worker`（后台捕获与蒸馏） | [记忆与协作](architecture/memory-and-teams.md) | [记忆蒸馏流程](business/workflow-memory-distillation.md) |
| `src/octop_harness/llm/`、`providers/` | `Downstream Wrapper`（模型路由） | [LLM 服务商下游](integrations/downstream/llm-providers.md) | [配置手册](contracts/configuration.md) |
| `src/octop_harness/builtin/tools/web_search/` | `Downstream Wrapper`（联网搜索） | [联网搜索下游](integrations/downstream/web-search.md) | [错误码字典](contracts/error-codes.md) |
| `src/octop_harness/media/`、`builtin/tools/media_generation.py` | `Downstream Wrapper`（媒体生成） | [媒体生成下游](integrations/downstream/media-generation.md) | [错误码字典](contracts/error-codes.md) |
| `src/octop_harness/config/`、`decision/`、`runtime_env.py` | 配置与策略 | [配置手册](contracts/configuration.md) | [系统技术架构](overview/system-architecture.md) |
| `src/octop_harness/security/`、`middleware/filesystem_guard.py` | 安全与准入 | [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) | [可观测与排障](operations/runbook-and-observability.md) |
| `src/octop_harness/protocols/`、`mcp.py`、`mcp_client.py` | 协议与 MCP 桥接 | [外部客户端下游](integrations/downstream/external-clients.md) | [主干调用链全景](overview/callchain-panorama.md) |
| `src/octop_harness/plugins/`、`skills/`、`subagents/`、`slash/`、`builtin/` | 扩展与内置资源 | [组件技术架构总表](architecture/index.md) | [工作区初始化流程](business/workflow-workspace-init.md) |
| `src/octop_harness/observability/`、`usage.py`、`messages.py`、`context_usage.py`、`compaction.py` | 可观测与计量工具 | [可观测与排障](operations/runbook-and-observability.md) | [构建与单测映射](operations/dev-and-test.md) |
| `tests/`、`examples/`、`multi_agent_demo/`、`scripts/`、`assets/`、`pyproject.toml`、`Makefile` | 验证与发布资产 | [构建与单测映射](operations/dev-and-test.md) | [部署与运行时](operations/deployment-and-runtime.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `agent-runtime` | `Core Engine` | `src/octop_harness/agent.py` | `HarnessAgent` (`src/octop_harness/agent.py:138`) | CLI / ACP / Python SDK | deepagents、中间件、后端 | [查看](architecture/agent-runtime.md) |
| `middleware-pipeline` | `Core Engine` | `src/octop_harness/middleware/` | `ToolSearchMiddleware` (`src/octop_harness/middleware/tool_search.py:126`) | `HarnessAgent` 图编译 | LLM、文件系统、记忆 | [查看](architecture/middleware-pipeline.md) |
| `cli` | `UI / CLI` | `src/octop_harness/cli/main.py` | `cli` (`src/octop_harness/cli/main.py:22`) | 终端用户 | `CliAgentManager`、运行时 | [查看](architecture/cli.md) |
| `acp-server` | `API Service` | `src/octop_harness/acp/server.py` | `HarnessACPAgent` (`src/octop_harness/acp/server.py:138`) | IDE / 终端 AI | `HarnessAgentManager.stream` | [查看](architecture/acp-server.md) |
| `backends-and-storage` | `Data & Adapter` | `src/octop_harness/backends/workspace.py` | `BackendWorkspace` (`src/octop_harness/backends/workspace.py:361`) | 全部业务层 | S3 / COS / OSS / OBS / Postgres / 沙箱 | [查看](architecture/backends-and-storage.md) |
| `memory-and-teams` | `Async Worker` | `src/octop_harness/memory/runtime.py` | `MemoryRuntime` (`src/octop_harness/memory/runtime.py:42`) | `MemoryMiddleware` | octop-memory、辅助模型、inbox | [查看](architecture/memory-and-teams.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [核心领域与数据模型](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

---

## 5. 外部权威页与排除声明（SOP / External Reference Pages）

下列 7 篇由 `wally-init` 预置，位于 SOP 专用目录，属于**外部引用页**：无 8 键 codewiki YAML 头，不纳入 `.wiki-meta.json` 的 `pageOrder` 与 `pageCount`，本技能不复制其正文、不改写为 codewiki 模板，仅在 INDEX 保留链接供 SOP 流程跳转。

| 外部页 | 用途 | 排除理由 |
|---|---|---|
| [API 索引](apis/index.md) · [API 模板](apis/_template.md) | SOP 的接口契约向导 | SOP 专用，非 codewiki 管理页 |
| [开发环境](devops/env.md) · [测试环境部署](devops/test-env-deploy.md) | SOP 的环境与部署向导 | SOP 专用，含 `readiness: pending` 流程态 |
| [集成测试](integration_test/integration_test.md) | SOP 第 05 阶段说明 | SOP 专用 |
| [数据库与 SQL](sqls/README.md) | SOP 的库表文档向导 | SOP 专用 |
| [单元测试规范](unittest/unittest.md) | SOP 的 UT 分层约定 | SOP 专用 |

另有 2 篇 `wally-init` 占位骨架（`overview/system-architecture.md`、`integrations/index.md`）为 `origin: generated` 的 thin 页，本次按增量补齐策略**填入真实内容**，未发现需要保护的 `origin: human` / `status: verified` 页面。全站 39 篇 codewiki 管理页与 `.wiki-meta.json` 的 `pageOrder` 1:1 对齐。
