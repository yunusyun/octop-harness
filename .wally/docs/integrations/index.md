---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [src/octop_harness/agent.py, src/octop_harness/manager.py, src/octop_harness/mcp.py, src/octop_harness/llm/factory.py, src/octop_harness/builtin/tools/web_search/_registry.py, src/octop_harness/media/registry.py, src/octop_harness/backends/__init__.py]
symbols: [HarnessAgent, HarnessAgentManager, aload_mcp_tools, ChatModelFactory, WEB_SEARCH_PROVIDERS, create_media_provider, resolve_backend]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md]
---

# 上下游集成与调用拓扑总览

汇总本仓全部组件「上游被谁调 ↔ 下游调了谁」的双向拓扑，并完整登记 9 类外部下游依赖系统的业务封装入口；每类下游均有独立字典契约专页，避免「三明治夹心盲区」——只登记传输底座而漏掉组装业务字典的封装层。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        Py["Python SDK 宿主"]
        Cli["CLI / REPL"]
        Acp["ACP IDE 客户端"]
        Plug["插件 / MCP Client"]
    end
    subgraph internal ["本仓编排与业务封装层"]
        Mgr["HarnessAgentManager"]
        Agent["HarnessAgent 图"]
        Mw["中间件 / 工具目录"]
        Wrap["下游业务封装层"]
        Base["传输底座 BackendWorkspace / HTTP Client"]
    end
    subgraph outbound ["外部下游系统"]
        D1["deepagents / LangGraph"]
        D2["LLM 服务商"]
        D3["联网搜索 / 媒体生成"]
        D4["对象存储 / Postgres"]
        D5["沙箱 / MCP / Langfuse"]
    end
    Py --> Mgr
    Cli --> Mgr
    Acp --> Mgr
    Plug --> Mgr
    Mgr --> Agent
    Agent --> Mw
    Agent --> Wrap
    Mw --> Wrap
    Wrap --> Base
    Base --> D1
    Base --> D2
    Base --> D3
    Base --> D4
    Base --> D5
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方（符号 + `路径:行号`） | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| `HarnessAgentManager` | `src/octop_harness/manager.py:46` | `chat._run_repl` (`src/octop_harness/cli/commands/chat.py:58`)、`HarnessACPAgent.prompt` (`src/octop_harness/acp/server.py:209`) | `HarnessAgent`、`AgentRegistry`、`TeamManager` | Langfuse、LLM 工厂 | [`agent-runtime.md`](../architecture/agent-runtime.md) |
| `HarnessAgent` | `src/octop_harness/agent.py:138` | `HarnessAgentManager._register_agent` (`src/octop_harness/manager.py:160`) | 中间件、后端、工具、checkpointer | deepagents、MCP、内置工具 | [`agent-runtime.md`](../architecture/agent-runtime.md) |
| `Middleware 管线` | `src/octop_harness/middleware/` | 图编译 (`src/octop_harness/agent.py:46`) | `ChatModelFactory`、`MemoryRuntime` | LLM、octop-memory、决策服务 | [`middleware-pipeline.md`](../architecture/middleware-pipeline.md) |
| `ChatModelFactory` | `src/octop_harness/llm/factory.py:59` | `ModelRouterMiddleware` (`src/octop_harness/middleware/model_router.py:35`) | `ModelAccess`、`session_header` | OpenAI / Anthropic / Bedrock SDK | [`downstream/llm-providers.md`](downstream/llm-providers.md) |
| `BackendWorkspace` | `src/octop_harness/backends/workspace.py:361` | `init._seed_workspace` (`src/octop_harness/init.py:87`)、工具与媒体 | `CloudStorageBackend`、路径工具 | S3 / COS / OSS / OBS / Postgres | [`backends-and-storage.md`](../architecture/backends-and-storage.md) |
| `resolve_backend` | `src/octop_harness/backends/__init__.py:92` | `HarnessAgent.__init__` (`src/octop_harness/agent.py:195`) | 13 个 `_build_*` builder | 沙箱 SDK、存储 SDK | [`backends-and-storage.md`](../architecture/backends-and-storage.md) |
| `MCP 工具加载` | `src/octop_harness/mcp.py:198` | `HarnessAgent` 图装配 (`src/octop_harness/agent.py:38`) | `runtime_env.merge_host_stdio_env` | `MultiServerMCPClient` / MCP 服务 | [`downstream/mcp-servers.md`](downstream/mcp-servers.md) |
| `内置工具目录` | `src/octop_harness/builtin/tools/` | 图工具注册 (`src/octop_harness/agent.py:26`) | `httpx`、可选 SDK | web_fetch、browser、搜索、媒体、截图 | [`downstream/external-clients.md`](downstream/external-clients.md) |
| `MediaManager` | `src/octop_harness/media/manager.py:76` | `build_media_generation_tools` (`src/octop_harness/builtin/tools/media_generation.py:244`) | `BearerJsonMediaProvider` | Volcengine / DashScope / MiniMax | [`downstream/media-generation.md`](downstream/media-generation.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

> **强制区分传输底座与业务封装层**：下表第 5 列是真正组装请求字典/命令参数的业务封装文件，第 4 列是它们继承或调用的传输底座；两者均登记，禁止只写 `BaseAdapter` 类信息。

| 下游系统名 | 承担业务职责 | 协议与成功码判定 | 底层传输底座（`路径:行号`） | **本仓业务封装文件（组装参数层）** | 封装方法/适配器数 | 超时 / 重试配置 | 出向字典契约专页 |
|---|---|---|---|---|---|---|---|
| `deepagents-core` | 图内核、Skills/Memory 中间件、checkpoint | `create_deep_agent` 返回编译图；LangGraph 事件流 | `deepagents` / `langgraph`（`pyproject.toml:36`） | `src/octop_harness/agent.py:138` | 1 个装配入口 | 由 `recursion_limit` 与 summarization 触发控制 | [`downstream/deepagents-core.md`](downstream/deepagents-core.md) |
| `llm-providers` | 主对话与辅助模型 | OpenAI/Anthropic/Bedrock SDK 响应 | `ChatOpenAI` / `ChatAnthropic` / `ChatBedrockConverse`（`src/octop_harness/llm/factory.py:283`） | `src/octop_harness/llm/factory.py:59`、`src/octop_harness/decision/client.py:131` | 3 协议 + 决策客户端 | `LLM_HTTP_TIMEOUT`、`max_retries` 默认 2 | [`downstream/llm-providers.md`](downstream/llm-providers.md) |
| `web-search` | 8 家联网检索 | HTTP 2xx + JSON；否则 `Error: ` 文本 | `httpx.AsyncClient`（各 adapter）/ `langchain_tavily` 等 SDK | `src/octop_harness/builtin/tools/web_search/*.py` | 8 个 `@tool` | 各 `DEFAULT_TIMEOUT` 默认 30s | [`downstream/web-search.md`](downstream/web-search.md) |
| `media-generation` | 图/视频生成与任务轮询 | 2xx + `data` / `task_id` / `output.task_status` | `BearerJsonMediaProvider` (`src/octop_harness/media/http.py:17`) | `src/octop_harness/media/providers/{volcengine,dashscope,minimax}.py` | 3 个 provider | `request_timeout_seconds` 120s、轮询 5s、总 600s | [`downstream/media-generation.md`](downstream/media-generation.md) |
| `object-storage` | S3/COS/OSS/OBS 虚拟文件系统 | SDK 无异常 + `get_object` 200；`classify_storage_error` 归一 | `boto3` / `qcloud_cos` / `oss2` / `obs` SDK | `src/octop_harness/backends/{s3_backend,cos_backend,oss_backend,obs_backend}.py` | 4 个 Backend | botocore `ClientError` 触发 v1/签名回退 | [`downstream/object-storage.md`](downstream/object-storage.md) |
| `sandbox-backends` | Docker / Cube / OpenSandbox / bwrap 命令执行 | `ExecuteResponse(exit_code)`；沙箱路径校验 | `docker` / `cubesandbox` / `e2b` / `opensandbox` SDK、bwrap 子进程 | `src/octop_harness/backends/{docker_sandbox,cube_sandbox,opensandbox_sandbox,bwrap_shell,local_shell}.py` | 5 个执行后端 | `command_timeout` 120s / `timeout` 300s / 124 退出码 | [`downstream/sandbox-backends.md`](downstream/sandbox-backends.md) |
| `postgres` | 文件表工作区 + CubeSandbox 跨主机锁 | `psycopg` 参数化 SQL；`CREATE TABLE IF NOT EXISTS` | `psycopg`（`src/octop_harness/backends/postgres.py:148`） | `src/octop_harness/backends/postgres.py:209`、`src/octop_harness/backends/cube_sandbox.py:373` | 1 个 Backend + 1 个锁 | `connection_timeout` 30s、池 1~20 | [`downstream/postgres.md`](downstream/postgres.md) |
| `mcp-servers` | 外部 MCP 工具发现与调用 | `MultiServerMCPClient.get_tools()`；`DEFENSIVE_OP_ERRORS` 逐 server 容错 | `langchain-mcp-adapters` / `mcp` SDK（`src/octop_harness/mcp.py:14`） | `src/octop_harness/mcp.py:198`、`src/octop_harness/mcp_client.py:13`、`src/octop_harness/acp/client.py:16` | stdio / SSE / HTTP 连接 spec | 单 server 失败不影响其他 server | [`downstream/mcp-servers.md`](downstream/mcp-servers.md) |
| `external-clients` | Langfuse 追踪、browser 自动化、桌面截图、web_fetch、决策打分 | 各自 SDK / HTTP 2xx | `httpx` / `langfuse` / `octop-browser` / `mss` | `src/octop_harness/observability/langfuse.py:30`、`builtin/tools/{browser_use,web_fetch,desktop_screenshot}.py`、`src/octop_harness/decision/client.py:131` | 5 类客户端 | 由 `DecisionConfig` / `DEFAULT_TIMEOUT` 控制 | [`downstream/external-clients.md`](downstream/external-clients.md) |

单仓工作区，无跨仓 `repo_deps`；参数从入向 DTO 到下游字典的变形规则见 [参数组装与字段映射](topology-and-mapping.md)，错误翻译见 [错误码字典](../contracts/error-codes.md)。

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/builtin/tools/web_search/_registry.py` | `_load_tavily:44` | 本页契约表与调用树 |
| `src/octop_harness/media/registry.py` | `create_media_provider:22` | 本页契约表与调用树 |

## 共变耦合与修改清单（Agent Co-Change Playbook）

- 修改 `integrations-overview` 覆盖的源码前，先按本页 `path:line` 回读字面实现，再核对 [入向接口参考](../contracts/api-reference.md) 中受影响的入向契约与错误分支。
- 联动必跑：`make all` 全量门禁与 [构建与单测映射](../operations/dev-and-test.md) 中本模块对应的精准用例；本页为 `status: draft` 草稿，任何结论执行前须回读源码复验。
