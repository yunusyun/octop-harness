---
kind: component
scope: acp-server
status: draft
origin: generated
source_paths: [src/octop_harness/acp/server.py, src/octop_harness/acp/service.py, src/octop_harness/acp/models.py, src/octop_harness/acp/session_index.py, src/octop_harness/acp/permission_mode.py, src/octop_harness/acp/managed.py]
symbols: [HarnessACPAgent, run_harness_acp_server, ACPService, ACPConfig, AcpSessionIndex, select_session_mode, build_managed_graph]
upstream: [contracts/api/public-and-acp.md, architecture/index.md]
downstream: [architecture/agent-runtime.md, integrations/downstream/external-clients.md]
---

# ACP 服务（API / 协议接入组件）

`src/octop_harness/acp/` 把 `HarnessAgent` 暴露为 **ACP（Agent Client Protocol）stdio agent**，供 Zed / 终端 AI 等外部客户端驱动（`src/octop_harness/acp/server.py:1`）。协议实现分两层：`HarnessACPAgent` 负责 ACP 方法与增量事件转换，`ACPService` 负责 runner 子进程生命周期、会话恢复与权限挂起（`src/octop_harness/acp/service.py:70`）。

## 1. 请求处理洋葱链（Middleware & Dispatch Call Tree）

```text
[stdio] acp.run_agent(_acp_agent_cls(...), use_unstable_protocol=True) (src/octop_harness/acp/server.py:277)
  ├─ [1. handshake] HarnessACPAgent.initialize (src/octop_harness/acp/server.py:151)
  │    └-> InitializeResponse(agent_capabilities=load_session=True, agent_info="octop")
  ├─ [2. session] new_session / load_session (src/octop_harness/acp/server.py:171, :180)
  │    └-> _sessions[session_id] = {"cwd": cwd}
  ├─ [3. prompt] HarnessACPAgent.prompt (src/octop_harness/acp/server.py:188)
  │    ├─ _extract_prompt_text (src/octop_harness/acp/server.py:52) -> 空则 stop_reason="end_turn"
  │    ├─ 组装 request dict: messages / thread_id / source="acp" / agent_id (src/octop_harness/acp/server.py:201)
  │    ├─ async for chunk in harness.stream(request) (src/octop_harness/acp/server.py:209)
  │    │    └─ _chunk_to_updates (src/octop_harness/acp/server.py:72) -> update_agent_message / thought / tool_call
  │    └─ [on error] _report_prompt_error (src/octop_harness/acp/server.py:242) + field_meta={"octop.error": True}
  ├─ [4. cancel] HarnessACPAgent.cancel (src/octop_harness/acp/server.py:236) -> asyncio.Event.set()
  └─ [5. close] close_session (src/octop_harness/acp/server.py:228) -> 清理 _sessions 与 _cancel_events
```

## 2. ACP 方法分组与执行模型表

| 方法组 | 端点 / 方法 | 鉴权依赖 | 并发/IO 模型 | 关联状态 | 源码锚点 |
|---|---|---|---|---|---|
| 握手 | `initialize` | 无（stdio 由宿主拉起） | 同步返回 `InitializeResponse` | `_conn` 由 `on_connect` 注入 | `src/octop_harness/acp/server.py:148`、`:151` |
| 会话 | `new_session` / `load_session` / `close_session` | 无 | 内存字典 `_sessions` | `session_id = uuid4().hex`；`field_meta={"octop.agent": agent_id}` | `src/octop_harness/acp/server.py:171`、`:180`、`:228` |
| 生成 | `prompt` | 无 | `async for` 流式 + `session_update` 逐帧推送 | `_StreamTracker` 做累计文本→增量 delta | `src/octop_harness/acp/server.py:188`、`:18` |
| 取消 | `cancel` | 无 | 置 `asyncio.Event`，流循环下一轮 break | `_cancel_events[session_id]` | `src/octop_harness/acp/server.py:236` |
| 会话索引 | `resume_or_create_session` | 文件锁 `_index_lock` | 落盘索引 + 协作通知 | `AcpSessionIndex` (`src/octop_harness/acp/session_index.py:33`) | `src/octop_harness/acp/session_index.py:130` |
| Runner 子进程 | `ACPService` 启动/关闭 | `overlay_env(..., protect=True)` | stdio 子进程 + `_kill_process_tree` | spawn_env 合并宿主环境与 cwd `.env` | `src/octop_harness/acp/service.py:303`、`:33` |

## 3. 核心源码文件与符号表

| 源码文件 | 核心符号（`行号`） | 职责边界 |
|---|---|---|
| `src/octop_harness/acp/server.py:72` | `_chunk_to_updates`、`_StreamTracker` (`:18`) | 把 `token`/`reasoning`/`tool_call_chunk`/`tool_result` 四类 chunk 转 ACP 更新；`delta_text` 用前缀比较防重发 |
| `src/octop_harness/acp/server.py:259` | `_acp_agent_cls` | 生成 `(HarnessACPAgent, Agent)` MRO 的具体类；实现必须在 Protocol 之前，否则 IDE 握手拿到 JSON null |
| `src/octop_harness/acp/models.py:46` | `ACPErrors`、`ACPConfigurationError`、`ACPTransportError`、`ACPProtocolError`、`ACPSessionError` | ACP 专用异常族；`ACPRunnerConfig` (`:69`) 定义 runner 白名单 |
| `src/octop_harness/acp/permission_mode.py:64` | `select_session_mode`、`is_unattended_mode` (`:59`) | yolo/ask 模式识别与权限选项 ID 选择 |
| `src/octop_harness/acp/permissions.py:18` | `ACPPermissionAdapter` | 把 harness 权限决策翻译成 ACP option |
| `src/octop_harness/acp/managed.py:494` | `build_managed_graph`、`AcpRunnerChatModel` (`:392`) | 把外部 ACP runner 当成一个 ChatModel 接入图，支持托管会话与 HITL 选项 |
| `src/octop_harness/acp/mcp_servers.py:16` | `acp_mcp_servers_from_specs`、`mcp_fingerprint` (`:31`) | 由 spec 生成 MCP server 连接并算指纹决定是否重开会话 |
| `src/octop_harness/acp/session_index.py:33` | `AcpSessionIndex`、`OpenedSession` (`:98`) | 会话恢复索引，含 `collaboration_notice` (`:106`) |

## 4. 上下游调用关系

- **上游调用方**：IDE / 终端 AI（ACP client，见 [外部客户端下游](../integrations/downstream/external-clients.md)）、`acp_runner` 内置工具（`src/octop_harness/builtin/tools/acp_runner.py:25`）。
- **下游被调模块**：[Agent 运行时](agent-runtime.md) 的 `manager.stream`、`ACPService` 的 runner 子进程（`src/octop_harness/acp/service.py:70`）、MCP server 连接（`src/octop_harness/acp/mcp_servers.py:16`）。

## 5. 共变耦合与新增接口清单（Agent Co-Change Playbook）

1. **改 ACP 事件类型映射**：同步 `src/octop_harness/acp/server.py:72` 的 `_chunk_to_updates` 分支与 `src/octop_harness/protocols/langgraph.py:68` 的 `AgentEventType` 枚举，新增事件必须同时提供 ACP 更新构造器。
2. **改会话元数据**：`server.py` 的 `field_meta` 键 `octop.agent` / `octop.error` 是外部契约（`src/octop_harness/acp/server.py:14`），改名会让客户端解析失败。
3. **改 runner 环境**：`src/octop_harness/acp/service.py:303` 的 `overlay_env(..., protect=True)` 与 `src/octop_harness/runtime_env.py:63` 的 `is_protected_env_key` 白名单必须联动，避免把宿主密钥注入子进程。
4. **必跑单测**：`pytest tests/test_acp_server.py tests/test_acp_managed.py tests/test_acp_models.py tests/test_acp_permission_mode.py tests/test_acp_session_index.py`；协议方法清单见 [公共与 ACP 接口](../contracts/api/public-and-acp.md)。

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `acp-server` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
