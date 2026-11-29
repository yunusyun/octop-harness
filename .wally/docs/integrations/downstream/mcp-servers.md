---
kind: downstream-contract
scope: mcp-servers
status: draft
origin: generated
source_paths: [src/octop_harness/mcp.py, src/octop_harness/mcp_client.py, src/octop_harness/acp/client.py, src/octop_harness/acp/mcp_servers.py, src/octop_harness/runtime_env.py]
symbols: [aload_mcp_tools, load_mcp_tools, ManagedMCPClient, ACPHostedClient, acp_mcp_servers_from_specs, mcp_fingerprint, merge_host_stdio_env, stdio_base_env]
upstream: [integrations/index.md, contracts/api-reference.md]
downstream: []
---

# 下游出向接口契约：MCP 服务与 ACP 托管客户端

本仓通过 `langchain-mcp-adapters` / `mcp` SDK 连接外部 MCP server，把远端工具转成 LangChain `BaseTool`；另提供有状态的 `ManagedMCPClient` 与 ACP 托管 runner 客户端（`src/octop_harness/mcp.py:198`、`src/octop_harness/mcp_client.py:13`、`src/octop_harness/acp/client.py:16`）。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装文件 | `src/octop_harness/mcp.py`（连接字典组装 + 工具后处理） | 参数字典与返回解包层 |
| 底层传输底座 | `MultiServerMCPClient`（`langchain-mcp-adapters`）、`mcp.client.stdio` | `src/octop_harness/mcp.py:14`、`src/octop_harness/runtime_env.py:240` |
| 本仓元键（不发给下游） | `_MCP_SPEC_META_KEYS = {"allowed_tools", "tool_arg_aliases"}` | `src/octop_harness/mcp.py:27`、`:232` |
| 工具名规范 | `_LLM_TOOL_NAME_RE = ^[a-zA-Z0-9_-]+$`，违规字符替换为 `_` | `src/octop_harness/mcp.py:26`、`:56` |
| 成功判定 | 逐 server `await client.get_tools()`；单 server 失败只 WARNING 并继续 | `src/octop_harness/mcp.py:237`–`:260` |
| 连接可加载判定 | dict spec 必须带非空 `transport` | `src/octop_harness/mcp.py:191`–`:195` |
| 有状态会话 | `ManagedMCPClient` 单 task 独占 transport，串行化并发调用者 | `src/octop_harness/mcp_client.py:13` |
| ACP 扩展方法 | 未知扩展抛 `RequestError(code=-32601)` | `src/octop_harness/acp/client.py:164` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `load_mcp_tools` | `HarnessAgent._init_mcp` | `WF-02` 图装配 | `src/octop_harness/agent.py:38` |
| `merge_mcp_server_configs` | `HarnessAgentManager._register_agent` | 多 Agent 配置合并 | `src/octop_harness/manager.py:157` |
| `validate_mcp_default_servers` | `HarnessAgent._init_mcp` | 默认 server 白名单校验 | `src/octop_harness/agent.py:1399` |
| `ManagedMCPClient` | Python SDK 宿主 `from octop_harness import ManagedMCPClient` | 有状态工具调用 | `src/octop_harness/__init__.py:33` |
| `ACPHostedClient` / `build_acp_runner_tool` | 内置 `acp_runner` 工具与托管图 | ACP runner 会话 | `src/octop_harness/builtin/tools/acp_runner.py:110`、`src/octop_harness/acp/managed.py:494` |
| `acp_mcp_servers_from_specs` | ACP 会话 MCP 配置 | ACP 会话重开判定 | `src/octop_harness/acp/mcp_servers.py:16` |

## 3. 连接 spec 字典与返回解包契约（Full Dict Schemas）

### 3.1 `aload_mcp_tools` → `MultiServerMCPClient`（`src/octop_harness/mcp.py:198-261`）

#### A. 发往下游的组装字典表

| 字典键路径 | 类型 | 必填条件 | 默认值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `{name: connection_spec}` | `dict` | 必填 | — | 以 server 名为键，单 server 一个 client 实例 | `:237` |
| `tool_name_prefix` | `bool` | 必填 | `True` | 固定，让工具名带 `{server}_` 前缀 | `:237` |
| `connection_spec.transport` | `str` | 必填 | — | `stdio` / `sse` / `http` 等；空则跳过该 server | `:193`–`:195` |
| `connection_spec.env` | `dict[str,str]` | `transport=="stdio"` 时重写 | — | `merge_host_stdio_env(spec_env)`：SDK 默认子集 + spec 显式键，不含完整 `os.environ` | `:233`–`:236`、`src/octop_harness/runtime_env.py:248` |
| `connection_spec.command` / `args` | `str` / `list[str]` | stdio 型必填 | — | 原样透传（本仓不改写） | `src/octop_harness/acp/mcp_servers.py:64` |
| `connection_spec.url` / `headers` | `str` / `dict` | 远端型必填 | — | 原样透传 | `src/octop_harness/acp/mcp_servers.py:39`、`:56` |
| `allowed_tools` | `list[str]` | 可选（**本仓元键**） | `None` | 剥离后用于本地过滤：只保留 `tool_name.removeprefix(f"{name}_")` 在集合内的工具 | `:220`–`:221`、`:239`–`:241` |
| `tool_arg_aliases` | `dict[str,dict[str,str]]` | 可选（**本仓元键**） | `{}` | 剥离后交给 `_postprocess_mcp_tools` 做参数别名重映射 | `:222`–`:230`、`:242`–`:246` |
| 其余未识别键 | `any` | — | — | `connection_spec = {k:v for k,v in spec.items() if k not in _MCP_SPEC_META_KEYS}` 原样透传 | `:232` |

#### B. 返回字典与解包规则

| 下游返回 | 本仓提取 / 转换 | 锚点 |
|---|---|---|
| `get_tools()` → `list[BaseTool]` | `_postprocess_mcp_tools` 去 nullable、参数别名、schema 规整后 `tools.extend` | `src/octop_harness/mcp.py:238`、`:242`–`:247`、`:381` |
| JSON Schema `anyOf: [T, null]` | `_strip_nullables_from_json_schema` 只保留非 null 变体，并去掉 `default: null` | `src/octop_harness/mcp.py:74`–`:104` |
| 工具入参显式 `null` | `_McpArgsBase._drop_null_arguments` 在校验前删除该键 | `src/octop_harness/mcp.py:107`–`:120` |
| `DEFENSIVE_OP_ERRORS` / `BaseExceptionGroup` | 逐 server 捕获，SSE 的 anyio TaskGroup 包装错误也覆盖 | `src/octop_harness/mcp.py:248`–`:260` |

### 3.2 `ManagedMCPClient`（`src/octop_harness/mcp_client.py:13`）

| 方法 / 字典 | 入参 | 返回 | 契约要点 |
|---|---|---|---|
| `ManagedMCPClient(spec)` | `{"transport": "stdio", "command": "my-mcp", "args": []}` | 有状态客户端 | 单 task 拥有 transport，需 `async with` 或显式 `aclose()` |
| `get_tools()` | 无 | 原始 MCP 工具定义 | 不改写 SDK 结构 |
| `call_tool(name, args)` | `("collect", {"title": "Demo"})` | 原始 MCP 结果（含 structured content 与错误） | 写操作**不自动重试** |
| `list_resources()` / `read_resource(uri)` | URI | 资源列表/内容 | 断开后必须替换客户端实例 |

### 3.3 ACP MCP spec 生成（`acp/mcp_servers.py`）

| 字典键 | 转换规则 | 锚点 |
|---|---|---|
| `mcp_fingerprint(specs)` | 由 header 列表、env 列表、args 计算指纹，决定是否重开会话 | `:31` |
| `_header_list` / `_env_list` / `_args` | 规范化为可比较列表 | `:39`、`:56`、`:64` |
| `acp_mcp_servers_from_specs` | `_one` 逐个转换，产出 ACP 会话所需的 MCP server 描述 | `:16`、`:70` |

### 3.4 ACP 托管客户端（`src/octop_harness/acp/client.py:16`）

| 字典键 / 条件 | 本仓行为 | 锚点 |
|---|---|---|
| `respond` 决策 | 必须传被选中权限选项的**精确 option id** | `:68` |
| 未知扩展方法 | `RequestError(code=-32601, message="Unsupported ACP extension method: {method}")` | `:164` |
| `ACPHostedClient` 工具输出 | `_tool_output_text` 拼接为纯文本 | `:222` |

## 4. 错误翻译与降级

| 下游条件 | 本仓行为 | 锚点 |
|---|---|---|
| `mcp_default_servers` 含未配置名 | `ValueError("mcp_default_servers references unknown server(s): ...")` | `src/octop_harness/mcp.py:41`–`:53` |
| 单 MCP server 不可达 | `logger.warning("Failed to load MCP tools from server %r")` 后继续其他 server | `src/octop_harness/mcp.py:248`–`:253` |
| SSE client 抛 `BaseExceptionGroup` | 单独捕获并 WARNING | `src/octop_harness/mcp.py:254`–`:260` |
| MCP 工具调用输出 schema 错误 | `McpToolErrorMiddleware` 软化错误文本交模型决策 | `src/octop_harness/middleware/mcp_tool_error.py:119` |
| 有状态客户端已关闭 | 必须替换实例，不自动重连 | `src/octop_harness/mcp_client.py:13` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **改连接 spec 键**：同步 `src/octop_harness/mcp.py:27` 的 `_MCP_SPEC_META_KEYS`、`aload_mcp_tools`（`:198`）、`src/octop_harness/acp/mcp_servers.py:16` 的 ACP 侧转换与 `src/octop_harness/runtime_env.py:248` 的 `merge_host_stdio_env`；新增本仓元键必须加入剥离集合，否则会被 SDK 当成连接参数报错。
- **改工具名/参数规范化**：同步 `src/octop_harness/mcp.py:56` 的 `sanitize_llm_tool_name`、各中间件的 `_tool_name` 私有实现、`_prepare_tool_arguments`（`:410`）与 `tests/test_mcp.py`。
- **特殊协议陷阱**：stdio 环境**不是完整宿主环境**，只有 `get_default_environment()` 子集 + spec 显式键（`src/octop_harness/runtime_env.py:240`），需要 PATH/代理变量的宿主必须显式在 spec 的 `env` 里给出；`tool_name_prefix=True` 决定白名单比对要 `removeprefix`；MCP server 的 nullable schema 必须裁剪，否则模型会填 `null` 触发远端 Zod 校验失败。
- **必跑单测**：`pytest tests/test_mcp.py tests/test_mcp_client.py tests/test_mcp_tool_error.py tests/test_acp_mcp_servers.py tests/test_runtime_env.py`。
- 完整入向工具清单见 [入向接口参考](../../contracts/api-reference.md)，扇出顺序见 [参数组装映射](../topology-and-mapping.md)。
