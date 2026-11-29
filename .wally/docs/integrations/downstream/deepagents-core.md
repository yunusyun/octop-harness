---
kind: downstream-contract
scope: deepagents-core
status: draft
origin: generated
source_paths: [src/octop_harness/agent.py, src/octop_harness/compaction.py, src/octop_harness/middleware/summarization_limits.py, src/octop_harness/protocols/langgraph.py, pyproject.toml]
symbols: [_build_graph, _patched_summarization_factory, create_deep_agent, force_compact_thread, LangGraphProtocol, AgentEventType]
upstream: [integrations/index.md, architecture/agent-runtime.md]
downstream: []
---

# 下游出向接口契约：deepagents / LangGraph 图内核

本仓**没有自己的图执行引擎**：`HarnessAgent._build_graph` 把整套配置组装成 `deepagents.create_deep_agent(**kwargs)` 的入参字典（`src/octop_harness/agent.py:1976`）。这是全仓最核心的出向调用，其 kwargs 的每个键都决定运行态能力。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装文件 | `src/octop_harness/agent.py` 的 `_build_graph` | kwargs 字典组装层 |
| 底层传输底座 | `deepagents.create_deep_agent`（`pyproject.toml:36` 约束 `>=0.7.35,<0.8`） | `src/octop_harness/agent.py:2089`、`:2103` |
| 图运行时 | `langgraph>=1.0,<2.0` + `langgraph-checkpoint-sqlite>=2.0`（`pyproject.toml:42`–`:43`） | `src/octop_harness/agent.py:75` |
| 公共成功判定 | 返回 `CompiledStateGraph`，可 `astream` 产出事件 | `src/octop_harness/protocols/langgraph.py:178` |
| 间接调用纪律 | 通过 `import deepagents` 模块属性调用，便于单测 patch 生效 | `src/octop_harness/agent.py:2077` |
| 工厂挂钩 | `_patched_summarization_factory` 临时替换 `deepagents_graph.create_summarization_middleware` | `src/octop_harness/agent.py:120`、`:2102` |
| 事件类型 | `AgentEventType` 9 个字面量 | `src/octop_harness/protocols/langgraph.py:68` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `_build_graph` | `HarnessAgent._init_graph` | `WF-02` Agent 创建与图装配 | `src/octop_harness/agent.py:2035` |
| `_build_graph`（重编译） | `HarnessAgentManager._register_agent` 播种写盘后 | `WF-01` 工作区初始化 | `src/octop_harness/manager.py:178` |
| `graph.astream` | `HarnessAgent.stream` / `call` | `WF-03` 对话 | `src/octop_harness/agent.py:622`、`:595` |
| `force_compact_thread` | `/compact` 斜杠命令 | 上下文压缩 | `src/octop_harness/compaction.py:314` |
| `LangGraphProtocol` | `resolve_protocol("langgraph", graph)` | 事件序列化 | `src/octop_harness/protocols/__init__.py:49` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 幂等 / 重试 | 定义锚点 |
|---|---|---|---|---|---|
| 1 | `_build_graph(tools, middleware, skills, memory)` | `deepagents.create_deep_agent(**kwargs)` | 建图 | 每次编译新图；播种写盘后重编译一次 | `src/octop_harness/agent.py:1976` |
| 2 | `_build_seed_model()` | 图编译期绑定的初始模型 | 读 | 安装 turn-aware profile | `src/octop_harness/agent.py:2108` |
| 3 | `_patched_summarization_factory(factory)` | 进程级工厂属性临时替换 | 写（带锁） | `_SUMMARIZATION_FACTORY_LOCK` 防并发串扰 | `src/octop_harness/agent.py:120` |
| 4 | `LangGraphProtocol.stream` | `graph.astream(...)` | 读（流） | checkpoint 续跑 | `src/octop_harness/protocols/langgraph.py:178` |
| 5 | `force_compact_thread` | 强制摘要 + offload | 写 | 幂等于 thread 当前状态 | `src/octop_harness/compaction.py:314` |

## 4. 出向 kwargs 字典与返回解包契约（Full Dict Schemas）

### 4.1 `_build_graph` → `create_deep_agent`（`src/octop_harness/agent.py:1988-2103`）

| 下游 kwargs 键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `BaseChatModel` | 必填 | — | `self._build_seed_model()`，安装 turn-aware profile 让摘要阈值跟随轮次模型 | `:1989`、`:2108` |
| `tools` | `list[Any]` | 必填 | — | 内置工具 + MCP 工具 + 自定义工具，经 `allowed_tools` 过滤后的最终目录 | `:1990` |
| `middleware` | `list[Any]` | 必填 | — | 约 25 个本仓中间件实例（复制列表，不改调用方） | `:1991` |
| `backend` | `BackendProtocol` | 必填 | — | `resolve_backend` 返回值 | `:1992` |
| `name` | `str` | 必填 | `cfg.name`（默认 `"octop-harness"`） | 配置直传 | `:1993` |
| `debug` | `bool` | 必填 | `cfg.debug` | 配置直传 | `:1994` |
| `system_prompt` | `str` | 必填 | 拼接串 | `base_prompt` + 工作区 directive + `render_memory_policy_prompt` + `render_slash_skill_prompt`，末尾 `.strip()` | `:2036`–`:2048` |
| `subagents` | `list[dict]` | `if resolved_subagents` | 不传该键 | 无 `runnable` 的 spec 追加 `ToolsFilterMiddleware(config=cfg, turn_only=True)` | `:2049`–`:2062` |
| `skills` | `list[str]` | `if skills` | 不传该键 | 技能路径（经 `_backend_storage_key` 转虚拟 key） | `:2063`–`:2064` |
| `memory` | `list[str]` | `if memory` | 不传该键 | 记忆文件路径 | `:2065`–`:2066` |
| `permissions` | `list[FilesystemPermission]` | `if cfg.permissions and not spec_supports_execution(cfg.backend)` | 不传该键 | 仅执行型后端不把权限交给 deepagents（由本仓守卫接管） | `:2067`–`:2068` |
| `interrupt_on` | `dict[str, Any]` | `if interrupt_on` | 不传该键 | `SecurityPolicy.resolve_interrupt_on()`，含 `allowed_decisions` 与 `when` 谓词 | `:2069`–`:2071` |
| `response_format` | `Any` | `if cfg.response_format is not None` | 不传该键 | 配置直传 | `:2072`–`:2073` |
| `checkpointer` | `Any` | `if checkpointer is not None` | 不传该键 | `AsyncSqliteSaver` 或宿主注入实例；`False` 禁用 | `:2074`–`:2075` |

### 4.2 返回值与事件解包规则

| 下游返回键/对象 | 类型 | 本仓提取 / 判空兜底 | 解包行号 |
|---|---|---|---|
| `CompiledStateGraph` | 对象 | 存为 `self._graph`；`graph` property 暴露给宿主 | `src/octop_harness/agent.py:276` |
| `astream` chunk `type` | `str` | `AgentEventType` 9 值：`token`/`reasoning`/`tool_call_chunk`/`tool_result`/`state_update`/`state_snapshot`/`custom`/`hitl_required`/`usage` | `src/octop_harness/protocols/langgraph.py:68` |
| `SummarizationMiddleware` 实例 | 对象 | `_capture_summarization_middleware` 捕获最后一个工厂调用存 `self._summarization_mw`，供 `/compact` 复用 | `src/octop_harness/agent.py:2093`–`:2105` |
| HITL 中断请求 | 对象 | `_serialize_hitl_request` 把 dict / `model_dump()` 归一 | `src/octop_harness/protocols/langgraph.py:82` |
| checkpoint durability | `str` | `OCTOP_CHECKPOINT_DURABILITY` 经 `_parse_durability` 注入 `kwargs["durability"]` | `src/octop_harness/protocols/langgraph.py:22`、`:191` |

### 4.3 错误与降级出口

| 下游条件 | 本仓行为 | 源码锚点 |
|---|---|---|
| 无 `create_summarization_middleware` 工厂属性 | 直接 `create_deep_agent(**kwargs)`，不挂钩 | `src/octop_harness/agent.py:2087`–`:2089` |
| 摘要触发（85% 上下文）/ 溢出 | `harden_summarization_middleware` 安装 cutoff fallback，保留最近消息 | `src/octop_harness/middleware/summarization_limits.py:52` |
| checkpoint 活动需兼容 v3 stream | `checkpoint activity requires a compatible LangGraph v3 stream` 抛 `RuntimeError` | `src/octop_harness/protocols/langgraph.py:386` |
| 模型失败 | 重试后抛出，**不**写合成 assistant 回复，checkpoint 保留失败任务 | `src/octop_harness/middleware/model_retry.py:9` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **改 kwargs**：必须同步 `src/octop_harness/agent.py:1988` 的基础字典、`:2036`–`:2075` 的条件键、`tests/test_agent.py` 与 `tests/test_deepagents_stack.py` 的 patch 断言；新增 `permissions` 时务必复核 `spec_supports_execution` 判定，否则执行型后端会出现双重守卫。
- **改 system_prompt 拼接**：`src/octop_harness/agent.py:1996`–`:2048` 的 directive 文本是模型可见契约，包含「不要把 `/` 当 workspace」「glob 必须给 path」等硬约束；`render_memory_policy_prompt`（`src/octop_harness/memory/policy.py:234`）与 `render_slash_skill_prompt`（`src/octop_harness/middleware/skill_filter.py:181`）的章节标题被下游正则/提示消费，改名会造成规则提取为空。
- **升级 deepagents 版本**：`pyproject.toml:36` 的 `>=0.7.35,<0.8` 与 `AGENTS.md` §3 明确要求 SkillsMiddleware 在 harness 中间件内运行、提供 `ModelRefusalMiddleware` 槽位；升级后需验证 `RefusalPassthroughMiddleware`（`src/octop_harness/middleware/model_refusal.py:13`）仍能替换该槽位。
- **必跑单测**：`pytest tests/test_agent.py tests/test_deepagents_stack.py tests/test_compaction.py tests/test_summarization_limits.py tests/test_protocols/test_langgraph.py`。
- 内核之外的模型/工具/存储字典分别见 [LLM 服务商](llm-providers.md)、[联网搜索](web-search.md)、[对象存储](object-storage.md)。
