---
kind: operations
scope: boundary
status: draft
origin: generated
source_paths: [src/octop_harness/protocols/__init__.py, src/octop_harness/plugins/loader.py, src/octop_harness/builtin/_sync.py, src/octop_harness/runtime_env.py, src/octop_harness/cli/config/loader.py, src/octop_harness/providers/provider_template.json]
symbols: [_register_builtins, discover_plugin_dirs, sync_builtin_skills_to_backend, load_dotenv_path, load_config, load_provider_templates]
upstream: [INDEX.md]
downstream: [operations/dev-and-test.md, contracts/configuration.md]
---

# 认知边界与外部黑盒声明（Agent Anti-Hallucination Boundary）

界定本套 `.wally/docs/` 已核验的源码快照边界、仓库外不可见的黑盒服务、静态分析局限与生成物可信度等级，防止 Agent 脑补仓外实现或把弱命中当字面证据。

## 1. 核验基准快照与生成物状态

- **Git 分支与提交**：`chore/wally-init-20261129-c72900` @ `36cf15cf4d6ecb72c6288c259d0286ead012941c`（`git rev-parse HEAD` 实测，工作树干净）。
- **生成模式与覆盖目录**：`full`（无有效 `.wiki-meta.json` 基线）；已扫描 `src/octop_harness/` 全部 19 个顶层包与全部二级目录、`tests/` 8 个子目录、`examples/`、`multi_agent_demo/`、`scripts/`、`assets/`、`.github/workflows/`，以及 `pyproject.toml` / `Makefile` / `README.md` / `AGENTS.md` / `CHANGELOG.md`；目录对账表见 [组件技术架构总表](../architecture/index.md) 第 3 节，未映射源码目录为 `0`。
- **生成物可信度声明**：除显式标为 `origin: human` / `status: verified` 的人工精修页外，其余自动生成页均为 `status: draft`、`origin: generated`（源码提取草稿）；本次快照**未发现**此类保护页。Agent 改动核心逻辑前必须按页内 `path:line` 回读源码字面核验。
- **语言**：全站 `zh-CN`；源码路径、符号名、YAML 键、字典 Key 保持英文原样。

## 2. 仓库外黑盒系统清单（Out-of-Repo Black Boxes）

| 外部黑盒目标 | 本仓边界文件（`路径:行号`） | 本仓已核实的契约范围 | 不可见的远端黑盒范围 |
|---|---|---|---|
| `deepagents` / LangGraph 图内核 | `src/octop_harness/agent.py:2089` | `create_deep_agent(**kwargs)` 的 16 个键、事件类型、checkpoint 接口（见 [deepagents-core](../integrations/downstream/deepagents-core.md)） | 图调度、中间件洋葱链内部实现、SkillsMiddleware 细节 |
| OpenAI / Anthropic / Bedrock 及兼容端点 | `src/octop_harness/llm/factory.py:283`、`:1016`、`:1048` | SDK kwargs、超时、Responses 回退条件、会话头（见 [LLM 服务商](../integrations/downstream/llm-providers.md)） | 服务商内部限流配额、模型权重、真实计费 |
| 8 家搜索 / 3 家媒体服务 | `builtin/tools/web_search/*.py`、`media/providers/*.py` | 请求字典 Key、headers、返回解包键、错误码（见 [联网搜索](../integrations/downstream/web-search.md)、[媒体生成](../integrations/downstream/media-generation.md)） | 远端排序/审核/生成算法与配额 |
| S3 / COS / OSS / OBS / PostgreSQL | `backends/{s3_backend,cos_backend,oss_backend,obs_backend,postgres}.py` | 连接参数、SQL 骨架、对象体 JSON、错误归一 | 存储集群内部、真实网络拓扑、库表其他业务数据 |
| Docker / CubeSandbox / E2B / OpenSandbox | `backends/{docker_sandbox,cube_sandbox,opensandbox_sandbox}.py` | execute 命令字典、超时、锁身份、连接 kwargs | 沙箱镜像内容、远端调度、跨主机锁服务实现 |
| 外部 MCP server / ACP runner | `src/octop_harness/mcp.py:198`、`src/octop_harness/acp/client.py:16` | 连接 spec、工具名规范化、权限 option id 约定 | server 侧工具实现、runner 内部对话逻辑 |
| Langfuse / octop-browser / 桌面截图 / 决策打分服务 | `src/octop_harness/observability/langfuse.py:30`、`src/octop_harness/builtin/tools/browser_use.py:414`、`src/octop_harness/decision/client.py:131` | metadata 键、工具参数字典、打分 body | SaaS 内部实现、浏览器 CDP 服务、打分模型 |
| octop-memory / octop-gateway / Octop 宿主 | `src/octop_harness/memory/runtime.py:42`、`README.md:493`–`:499` | 本仓调用的 `MemoryService` 契约面、`save(kind=...)` 签名要求 | 记忆蒸馏算法、网关与宿主应用实现 |
| PyPI / GitHub Actions | `Makefile:76`、`.github/workflows/release.yml:54` | 上传命令、tag 触发链、凭据变量名 | 平台侧发布与权限策略 |

> 上表目标在本仓内只有出向调用封装或 CLI 调用；其服务端内部实现**不在本仓库内**，严禁据弱命中推测字段名、错误码或跨仓调用边。未找到实现时一律写「外部黑盒：本仓未包含服务端实现」。

## 3. 动态分发与运行期注入边界

| 动态机制位置（`路径:行号`） | 机制说明 | Agent 注意事项 |
|---|---|---|
| `src/octop_harness/protocols/__init__.py:9` | `_PROTOCOL_REGISTRY` 字符串→类动态注册，模块加载时 `_register_builtins()` 注入 3 个键 | 静态搜索看不到运行时注册结果，新增协议必须显式调用 `register_protocol` |
| `src/octop_harness/plugins/loader.py:19` | `discover_plugin_dirs` 扫描运行期插件目录、`plugin.yaml` 清单动态加载 | 插件目录内容不在 Git 仓内，测试用临时目录模拟 |
| `src/octop_harness/builtin/_sync.py:33` | 按 `_builtin_skills/.version` 版本戳决定是否全量重同步打包资源 | 工作区版本戳是运行期文件，升级包后才会变更 |
| `src/octop_harness/runtime_env.py:90` | `load_dotenv_path` 读取工作区 `.env`；`is_protected_env_key`（`:63`）过滤宿主键 | 宿主机 env 文件内容不在 Git 仓内，禁止把真实密钥写进文档或测试夹具 |
| `src/octop_harness/cli/config/loader.py:13` | `load_config` 合并全局/项目 `config.json` + 环境变量注入 + `_deep_merge` | 用户机器上的配置值不可推断，只能以代码默认值为准 |
| `src/octop_harness/providers/provider_template.json:1` | 41 条 provider preset 是运行期读取的 JSON 事实源，可被用户 `providers_template.json` 覆盖 | 用户覆盖文件内容不在仓内；禁止在 Python 中硬编码 provider |
| `src/octop_harness/slash/core.py:187` | `RuntimeSlashDispatcher` 通过 `RUNTIME_HANDLERS` 字符串分发表分发 | 静态调用图在字典查找处断链，桥接表见 [主干调用链全景](../overview/callchain-panorama.md) 第 3 节 |
| `src/octop_harness/mcp.py:232` | MCP `connection_spec` 由运行期 dict 组装，键集合取决于 transport | stdio/SSE/HTTP 的必填键不同，需结合宿主实际 spec 核验 |

## 4. 共变耦合与修改清单（Agent Co-Change Playbook）

- **改动态注册表/分发表**：同步 `src/octop_harness/protocols/__init__.py:43`、`src/octop_harness/slash/handlers.py:106`、`src/octop_harness/mcp.py:27` 的元键集合与对应单测；静态扫描工具看不到这些边，需在 [主干调用链全景](../overview/callchain-panorama.md) 的桥接表补登记。
- **改运行期文件依赖**：同步 `src/octop_harness/init.py:87`、`src/octop_harness/runtime_env.py:90`、`src/octop_harness/cli/config/loader.py:13` 的处理逻辑与 `tests/cli/test_dotenv_loading.py`；新增宿主 env 键必须复核 `is_protected_env_key` 白名单。
- **必跑单测**：`pytest tests/test_protocols/test_registry.py tests/slash/test_runtime_dispatcher.py tests/unit/test_plugins.py tests/test_runtime_env.py tests/cli/test_dotenv_loading.py tests/test_config/test_loader.py`。
- 全量门禁与发布验证见 [构建与单测映射](dev-and-test.md) 与 [部署与运行时](deployment-and-runtime.md)。
