---
kind: panorama
scope: callchain-panorama
status: draft
origin: generated
source_paths: [src/octop_harness/agent.py, src/octop_harness/manager.py, src/octop_harness/protocols/langgraph.py, src/octop_harness/llm/factory.py, src/octop_harness/mcp.py, src/octop_harness/middleware/memory.py]
symbols: [HarnessAgent.stream, HarnessAgent.call, HarnessAgentManager._prepare_request, LangGraphProtocol, ChatModelFactory.get_chat_model, aload_mcp_tools, MemoryMiddleware]
upstream: [INDEX.md]
downstream: [integrations/topology-and-mapping.md, contracts/error-codes.md]
---

# 主干调用链全景

本仓是库而非服务，主干链路提炼为 4 条：同步 `call`、流式 `stream`、后台记忆蒸馏、以及「工作区播种 → 图装配」的启动链。以下调用树以真实符号与 `path:line` 表达，跨线程/子进程/动态分发断链点在第三节显式桥接。

## 1. 主干链路索引

| 链路 ID | 链路名称 | 模式 | 起点符号（`路径:行号`） | 终点落点（存储 / 下游 / 产物） | 对应业务页 |
|---|---|---|---|---|---|
| `CC-01` | 创建 Agent 并编译图 | 同步装配 | `HarnessAgentManager.create_agent` (`src/octop_harness/manager.py:249`) | `AgentRegistry` 内存表 + `CompiledStateGraph` | [对话主流程](../business/workflow-agent-chat.md) |
| `CC-02` | 单次对话 / 流式生成 | 异步流式 | `HarnessAgent.stream` (`src/octop_harness/agent.py:622`) | LLM provider 响应 + `checkpoints.sqlite` | [对话主流程](../business/workflow-agent-chat.md) |
| `CC-03` | ACP 外部会话驱动 | 异步 stdio 流 | `HarnessACPAgent.prompt` (`src/octop_harness/acp/server.py:188`) | ACP `session_update` 增量帧 | [公共与 ACP 接口](../contracts/api/public-and-acp.md) |
| `CC-04` | 记忆捕获与后台蒸馏 | 后台线程池 | `MemoryMiddleware.after_model` (`src/octop_harness/middleware/memory.py:336`) | `memory.sqlite` / L2 atom / L3 实体页 + 每日 JSONL | [记忆蒸馏流程](../business/workflow-memory-distillation.md) |

---

## 2. 符号级条件调用树（Hop-by-Hop Symbolic Traces）

### `CC-01`：Agent 创建与图装配

```text
HarnessAgentManager.create_agent (src/octop_harness/manager.py:249)
  ├─ [id] generate_agent_id (src/octop_harness/registry.py:20) -> 6 位 [a-z0-9]，最多重试 100 次
  ├─ [merge] _register_agent (src/octop_harness/manager.py:146)
  │    ├─ merge_mcp_server_configs (src/octop_harness/mcp.py:31) -> agent 级配置覆盖 manager 级
  │    ├─ _apply_security_policy (src/octop_harness/manager.py:192) -> SecurityPolicy.apply_to_config
  │    └─ HarnessAgent.__init__ (src/octop_harness/agent.py:195)
  │         ├─ [config] resolve_backend (src/octop_harness/backends/__init__.py:92) -> BackendProtocol
  │         ├─ [model] ChatModelFactory(providers) (src/octop_harness/llm/factory.py:73)
  │         ├─ [tools] load_mcp_tools (src/octop_harness/mcp.py:264) + 内置工具构建
  │         └─ [graph] deepagents.create_deep_agent(...) -> CompiledStateGraph
  ├─ [init] agent.init_workspace (src/octop_harness/agent.py:442) -> InitResult
  │    └─ [if 播种写盘] agent._init_graph() 重新编译（src/octop_harness/manager.py:171）
  └─ [register] AgentRegistry.add (src/octop_harness/registry.py:72) -> AgentEntry
```

### `CC-02`：流式对话（含模型路由与工具执行）

```text
HarnessAgentManager.stream (src/octop_harness/manager.py:388)
  ├─ _prepare_request (src/octop_harness/manager.py:358) -> ChatRequest.coerce + agent_id 注入
  ├─ HarnessAgent.stream (src/octop_harness/agent.py:622)
  │    ├─ ChatRequest.to_runnable_config (src/octop_harness/request.py:115) -> {"configurable": {...}}
  │    │    └─ [guard: ask/plan] _restrict_ask_plan_config (src/octop_harness/request.py:187) 清空 skills/MCP
  │    ├─ [middleware 洋葱] ModelRouterMiddleware / ToolSearchMiddleware / PII / FilesystemGuard ...
  │    │    └─ ChatModelFactory.get_chat_model (src/octop_harness/llm/factory.py:193)
  │    │         ├─ [protocol=openai] _build_openai (src/octop_harness/llm/factory.py:283) -> ChatOpenAI
  │    │         ├─ [protocol=anthropic] _build_anthropic (src/octop_harness/llm/factory.py:1016)
  │    │         └─ [protocol=bedrock] _build_bedrock (src/octop_harness/llm/factory.py:1048)
  │    ├─ [tool] DeepAgents ToolNode -> 工具函数 -> 下游 HTTP/SDK 封装
  │    ├─ [checkpoint] AsyncSqliteSaver 写 checkpoints.sqlite (src/octop_harness/agent.py:2255)
  │    └─ [emit] LangGraphProtocol (src/octop_harness/protocols/langgraph.py:178) -> AgentEventType 事件
  └─ aclosing(...) 收尾 (src/octop_harness/manager.py:396)
```

### `CC-03`：ACP 外部会话

```text
HarnessACPAgent.prompt (src/octop_harness/acp/server.py:188)
  ├─ _extract_prompt_text (src/octop_harness/acp/server.py:52) -> 拼接 text block
  ├─ [if text 为空] return PromptResponse(stop_reason="end_turn") (src/octop_harness/acp/server.py:193)
  ├─ 组装 request dict: {"messages", "thread_id", "source": "acp", "agent_id"} (src/octop_harness/acp/server.py:201)
  ├─ async for chunk in self._harness.stream(request) (src/octop_harness/acp/server.py:209)
  │    └─ _chunk_to_updates (src/octop_harness/acp/server.py:72)
  │         ├─ type=="token" -> update_agent_message
  │         ├─ type=="reasoning" -> update_agent_thought
  │         ├─ type=="tool_call_chunk" -> start_tool_call / update_tool_call
  │         └─ type=="tool_result" -> update_tool_call(status="completed")
  ├─ [on ASYNC_DEFENSIVE_OP_ERRORS] _report_prompt_error (src/octop_harness/acp/server.py:242)
  └─ finally: 清理 _cancel_events (src/octop_harness/acp/server.py:223)
```

### `CC-04`：记忆后台蒸馏

```text
MemoryMiddleware.after_model (src/octop_harness/middleware/memory.py:336)
  ├─ [capture] MemoryService.capture_turn -> L0 原始事件（后台线程）
  ├─ [jsonl] 追加每日 JSONL（fail-soft，IO 错误只 WARNING）
  └─ [idle tick] _BackgroundExecutor 提交蒸馏任务 (src/octop_harness/middleware/memory.py:304)
       ├─ [dedup] _claim_reclaim_slot (src/octop_harness/middleware/memory.py:114) -> 同一 Memory 实例窗口内合并
       ├─ [prune] _prune_checkpoints_if_configured (src/octop_harness/middleware/memory.py:215) -> 保留窗口
       ├─ [backup] prepare_checkpoint_backup (src/octop_harness/middleware/checkpoint_backup.py:204)
       └─ [extract] HarnessAgentLLMClient (src/octop_harness/memory/llm_client.py:57) -> 辅助模型 -> L2/L3
```

---

## 3. 跨线程 / 队列 / 子进程 / 协议桥接表（Static-Jump Bridges）

| 投递方符号（`路径:行号`） | 桥接机制 | 实际接收执行入口（`路径:行号`） | 载荷结构 |
|---|---|---|---|
| `MemoryMiddleware` 后台提交 (`src/octop_harness/middleware/memory.py:304`) | `_BackgroundExecutor` 线程池 + `_BG_LOCK` |蒸馏/回收 worker（同模块 `_prune_checkpoints_if_configured` `src/octop_harness/middleware/memory.py:215`） | `MemoryService` 句柄 + 轮次消息 |
| `load_mcp_tools` (`src/octop_harness/mcp.py:264`) | `asyncio.run` / `ThreadPoolExecutor(max_workers=1)` | `aload_mcp_tools` (`src/octop_harness/mcp.py:198`) | `{server_name: connection_spec}` 字典 |
| `ManagedMCPClient` (`src/octop_harness/mcp_client.py:13`) | 单 task 独占 transport，串行化并发调用者 | MCP SDK `get_tools` / `call_tool` | MCP 原始结果（含 structured content） |
| `HarnessLocalShellBackend.execute` (`src/octop_harness/backends/local_shell.py:252`) | 子进程 / bwrap 目录 jail | `BubbledLocalShellBackend` (`src/octop_harness/backends/bwrap_shell.py:135`) | argv + `environment` dict |
| `RuntimeSlashDispatcher.handle` (`src/octop_harness/slash/core.py:198`) | `RUNTIME_HANDLERS` 字符串分发表 | `handle_stop` / `handle_model` / `handle_skills` (`src/octop_harness/slash/handlers.py:106`) | `SlashCommand(name, args)` |
| `register_protocol` / `resolve_protocol` (`src/octop_harness/protocols/__init__.py:12`) | `_PROTOCOL_REGISTRY` 动态注册 | `LangGraphProtocol` / `OpenAIProtocol` / `MCPProtocol` (`src/octop_harness/protocols/__init__.py:43`) | `cls(graph=graph)` |
| `HarnessAgentManager._cancellable_stream` (`src/octop_harness/manager.py:374`) | `asyncio.Event` 按 `(agent_id, thread_id)` 登记 | `cancel` (`src/octop_harness/manager.py:434`) 置位 | 取消信号，无数据载荷 |

链路扇出到各下游系统的字段变形规则见 [参数组装与字段映射](../integrations/topology-and-mapping.md)，异常短路出口见 [错误码字典](../contracts/error-codes.md)。

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `callchain-panorama` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
