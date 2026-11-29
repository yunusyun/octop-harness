---
kind: component
scope: architecture-index
status: draft
origin: generated
source_paths: [src/octop_harness/__init__.py, src/octop_harness/compaction.py, src/octop_harness/context_usage.py, src/octop_harness/runtime_env.py, src/octop_harness/usage.py, src/octop_harness/messages.py, src/octop_harness/mcp_client.py, src/octop_harness/providers/api.py]
symbols: [__all__, _LAZY_EXPORTS, force_compact_thread, estimate_tokens, overlay_env, normalize_usage_metadata, ManagedMCPClient, serialize_provider_preset]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [architecture/module-dep-matrix.md]
---

# 组件技术架构总表

按运行时框架模型（Archetype）汇总全仓 19 个顶层源码包与全部二级目录，并把不单独成篇的 Tier 3 工具文件完整归档，确保**源码目录零遗漏**；组件专页的划分见 [模块依赖矩阵](module-dep-matrix.md)。

## 1. 全量核心组件矩阵（Tier 1 & Tier 2）

| 组件标识 | 框架模型（Archetype） | 源码路径 | 核心入口符号（`路径:行号`） | 技术能力与业务边界 | 直接上游 | 直接下游 | 详情文档 |
|---|---|---|---|---|---|---|---|
| `agent-runtime` | `Core Engine` | `src/octop_harness/agent.py` | `HarnessAgent` (`src/octop_harness/agent.py:138`) | 图装配、`call/stream`、checkpoint、workspace 门面 | CLI / ACP / Python SDK | deepagents、中间件、后端 | [`agent-runtime.md`](agent-runtime.md) |
| `agent-manager` | `Core Engine` | `src/octop_harness/manager.py` | `HarnessAgentManager` (`src/octop_harness/manager.py:46`) | 多 Agent 注册、共享工厂、Langfuse、team 钩子 | 宿主应用 | `AgentRegistry`、`HarnessAgent` | [`agent-runtime.md`](agent-runtime.md) |
| `middleware-pipeline` | `Core Engine` | `src/octop_harness/middleware/` | `ToolSearchMiddleware` (`src/octop_harness/middleware/tool_search.py:126`) | 40+ 中间件：模型路由、工具过滤、PII、文件系统守卫、记忆、HITL | `HarnessAgent` 图编译 | LLM、FS、octop-memory | [`middleware-pipeline.md`](middleware-pipeline.md) |
| `cli` | `UI & CLI` | `src/octop_harness/cli/` | `cli` (`src/octop_harness/cli/main.py:22`) | Click 命令组 + prompt-toolkit REPL + rich 渲染 | 终端用户 | `CliAgentManager`、运行时 | [`cli.md`](cli.md) |
| `acp-server` | `API Service` | `src/octop_harness/acp/` | `run_harness_acp_server` (`src/octop_harness/acp/server.py:277`) | ACP stdio 协议、会话索引、子进程 runner、权限模式 | IDE / 终端 AI | manager.stream | [`acp-server.md`](acp-server.md) |
| `backends-and-storage` | `Data & Adapter` | `src/octop_harness/backends/` | `resolve_backend` (`src/octop_harness/backends/__init__.py:92`) | 虚拟 FS、云存储、Postgres、Docker/Cube/OpenSandbox/bwrap 沙箱 | 装配层与工具层 | 外部存储与沙箱 | [`backends-and-storage.md`](backends-and-storage.md) |
| `memory-and-teams` | `Async Worker` | `src/octop_harness/memory/`、`teams/` | `MemoryRuntime` (`src/octop_harness/memory/runtime.py:42`) | 后台 L0→L3 蒸馏、checkpoint 活动保护、peer inbox | `MemoryMiddleware` | octop-memory、辅助模型 | [`memory-and-teams.md`](memory-and-teams.md) |
| `llm-factory` | `Data & Adapter` | `src/octop_harness/llm/` | `ChatModelFactory` (`src/octop_harness/llm/factory.py:59`) | provider/model → `BaseChatModel`，Responses 回退、会话头、推理字段回传 | 中间件与记忆 | OpenAI / Anthropic / Bedrock SDK | [`../integrations/downstream/llm-providers.md`](../integrations/downstream/llm-providers.md) |
| `media-generation` | `Data & Adapter` | `src/octop_harness/media/` | `MediaManager` (`src/octop_harness/media/manager.py:76`) | 图/视频生成任务提交、轮询、错误分类与产物落盘 | `build_media_generation_tools` | Volcengine / DashScope / MiniMax | [`../integrations/downstream/media-generation.md`](../integrations/downstream/media-generation.md) |
| `protocols` | `Core Engine` | `src/octop_harness/protocols/` | `resolve_protocol` (`src/octop_harness/protocols/__init__.py:22`) | LangGraph / OpenAI / MCP 流式协议与 `AgentEventType` | `HarnessAgent` | 事件消费者 | [`../integrations/downstream/external-clients.md`](../integrations/downstream/external-clients.md) |
| `builtin-tools` | `Data & Adapter` | `src/octop_harness/builtin/tools/` | `build_media_generation_tools` (`src/octop_harness/builtin/tools/media_generation.py:244`) | 内置工具：web_fetch、browser、截图、ask_user、env_file、send_file、时间、记忆、ACP runner | 图工具目录 | 各下游 HTTP/SDK | [`../integrations/downstream/external-clients.md`](../integrations/downstream/external-clients.md) |
| `web-search` | `Data & Adapter` | `src/octop_harness/builtin/tools/web_search/` | `load_web_search_tools` (`src/octop_harness/builtin/tools/web_search/_registry.py:123`) | 8 家搜索适配器按环境变量/策略装载 | 图工具目录 | Tavily/Brave/DeepSeek/Google/Kimi/Yuanbao/SearchFree/You | [`../integrations/downstream/web-search.md`](../integrations/downstream/web-search.md) |
| `config` | `Core Engine` | `src/octop_harness/config/` | `HarnessAgentConfig` (`src/octop_harness/config/__init__.py:568`) | 冻结 dataclass、JSON 序列化、环境变量 provider 探测 | 宿主 / CLI | 全部组件 | [`../contracts/configuration.md`](../contracts/configuration.md) |
| `security` | `Core Engine` | `src/octop_harness/security/` | `SecurityPolicy` (`src/octop_harness/security/models.py:152`) | HITL、FS 规则、PII、tool_guard 规则引擎、SSRF 校验 | manager / 中间件 | deepagents 权限 | [`../operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) |

## 2. 轻量辅助模块归档表（Tier 3 Utilities — 零遗漏兜底）

| 源码文件路径 | 核心导出函数 / 类 / 常量 | 调用方模块 | 具体职责说明 |
|---|---|---|---|
| `src/octop_harness/__init__.py:32` | `_LAZY_EXPORTS`、`__getattr__`、`__all__` | 宿主应用 | 24 个公共导出中 17 项走懒加载映射，避免导入 CLI/ACP 重依赖 |
| `src/octop_harness/_version.py:1` | `__version__` | CLI / init | 由 `importlib.metadata` 读取 `[project].version`，禁止从包根导入以免循环 |
| `src/octop_harness/registry.py:20` | `generate_agent_id`、`AgentEntry`、`AgentRegistry` | `manager.py` | 6 位随机 ID 生成、注册表 CRUD 与按 metadata/tags 过滤 |
| `src/octop_harness/request.py:174` | `normalize_allowed_tools`、`_restrict_ask_plan_config` | `agent.py`、`manager.py` | 工具白名单去重校验与 Ask/Plan 强制收紧 |
| `src/octop_harness/messages.py:19` | `message_role`、`extract_call_response` | 协议层 | 消息角色/内容提取与重试失败文本识别 |
| `src/octop_harness/usage.py:28` | `normalize_usage_metadata` | 协议层 / token bar | 各厂商 usage 字段归一 |
| `src/octop_harness/context_usage.py:63` | `estimate_tokens`、`build_context_usage` | 中间件 / CLI | 上下文窗口 token 估算与分段拆分 |
| `src/octop_harness/compaction.py:314` | `force_compact_thread` | `/compact` 斜杠命令 | 强制摘要并把历史 offload 到工作区 |
| `src/octop_harness/runtime_env.py:172` | `overlay_env`、`resolve_local_execute_env` | 后端 / ACP | 合并进程环境、工作区 `.env`、MCP stdio 环境白名单 |
| `src/octop_harness/mcp.py:31` | `merge_mcp_server_configs`、`sanitize_llm_tool_name` | `agent.py`、`manager.py` | MCP 配置合并、工具名规范化、参数 schema 去 nullable |
| `src/octop_harness/mcp_client.py:13` | `ManagedMCPClient` | 宿主应用 | 有状态 MCP 会话，单 task 串行化 `get_tools/call_tool/list_resources/read_resource` |
| `src/octop_harness/init.py:142` | `init_workspace`、`InitResult` | CLI `init` | 无配置工作区播种 |
| `src/octop_harness/builtin/_sync.py:33` | `sync_builtin_skills_to_backend`、`seed_builtin_agents_to_workspace` | `BackendWorkspace` | 按版本戳同步内置技能与子 Agent markdown |
| `src/octop_harness/builtin/templates.py:21` | `iter_md_template_files`、`iter_builtin_skills` | `init.py` | 纯读取层，按 en/zh 遍历打包资源 |
| `src/octop_harness/skills/catalog.py:177` | `list_skill_summaries` | `/skills` 命令 | 解析 SKILL.md frontmatter 输出技能摘要 |
| `src/octop_harness/subagents/loader.py:213` | `load_subagents_from_workspace`、`merge_subagents` | 图装配 | 扫描 workspace 子 Agent markdown 并解析工具元数据 |
| `src/octop_harness/slash/core.py:187` | `RuntimeSlashDispatcher`、`parse_slash` | REPL / 运行时 | 斜杠命令解析、i18n 文案与分发表 |
| `src/octop_harness/plugins/manifest.py:17` | `PluginManifest` | 插件宿主 | `plugin.yaml` 的 id/version/requires/kind 校验 |
| `src/octop_harness/observability/logging.py:126` | `setup_logging`、`current_log_file` | manager | 按日轮转、`[agent=...]` 过滤的共享日志 |
| `src/octop_harness/observability/langfuse.py:30` | `LangfuseTracer` | manager | 按 `public_key:host:secret_key` 指纹热更新回调 |
| `src/octop_harness/decision/config.py:17` | `DecisionConfig` | `DecisionMiddleware` | 决策模型 provider / 阈值 / 工具数约束 |
| `src/octop_harness/providers/api.py:11` | `serialize_model_preset`、`serialize_provider_preset` | CLI provider 注册表 | preset 序列化给前端/CLI 展示 |
| `src/octop_harness/providers/provider_template.json:1` | 41 条 provider preset | `load_provider_templates` | provider 清单唯一事实源，禁止在 Python 里硬编码 |

## 3. 源码目录全覆盖对账表（Directory Coverage · 未映射目录 = 0）

| 源码目录（相对仓库根） | 角色 | 归档文档 |
|---|---|---|
| `src/octop_harness/`（根级 14 个 .py） | 装配、注册表、请求、运行时环境、计量 | [`agent-runtime.md`](agent-runtime.md)、[`../contracts/configuration.md`](../contracts/configuration.md) |
| `src/octop_harness/acp/` | ACP 协议接入 | [`acp-server.md`](acp-server.md) |
| `src/octop_harness/backends/` | 后端与底座 | [`backends-and-storage.md`](backends-and-storage.md) |
| `src/octop_harness/builtin/`、`builtin/agents/`、`builtin/md_files/`、`builtin/skills/`、`builtin/tools/`、`builtin/tools/web_search/` | 内置资源与工具 | [`cli.md`](cli.md)、[`../integrations/downstream/web-search.md`](../integrations/downstream/web-search.md) |
| `src/octop_harness/cli/`、`cli/agents/`、`cli/commands/`、`cli/config/`、`cli/providers/`、`cli/repl/`、`cli/ui/` | CLI 全子目录 | [`cli.md`](cli.md) |
| `src/octop_harness/config/`、`decision/`、`llm/`、`media/`、`media/providers/` | 配置与下游适配 | [`../contracts/configuration.md`](../contracts/configuration.md)、[`../integrations/downstream/media-generation.md`](../integrations/downstream/media-generation.md) |
| `src/octop_harness/memory/`、`middleware/`、`teams/` | 后台任务与中间件 | [`memory-and-teams.md`](memory-and-teams.md)、[`middleware-pipeline.md`](middleware-pipeline.md) |
| `src/octop_harness/observability/`、`plugins/`、`protocols/`、`providers/`、`providers/logos/`、`security/`、`security/tool_guard/`、`security/tool_guard/rules/`、`skills/`、`slash/`、`subagents/` | 可观测、扩展、协议、安全 | [`../operations/runbook-and-observability.md`](../operations/runbook-and-observability.md)、[`../operations/pitfalls-and-adr.md`](../operations/pitfalls-and-adr.md) |
| `tests/`、`tests/cli/`、`tests/slash/`、`tests/test_config/`、`tests/test_observability/`、`tests/test_protocols/`、`tests/test_teams/`、`tests/unit/` | 144 个测试文件 | [`../operations/dev-and-test.md`](../operations/dev-and-test.md) |
| `examples/`、`multi_agent_demo/`、`scripts/`、`assets/`、`.github/workflows/` | 示例、演示、脚本、资产与 CI | [`../operations/deployment-and-runtime.md`](../operations/deployment-and-runtime.md) |

各目录真实调用边与影响面见 [模块依赖矩阵](module-dep-matrix.md)，仓库外黑盒边界见 [认知边界声明](../operations/boundary.md)。

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `architecture-index` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
