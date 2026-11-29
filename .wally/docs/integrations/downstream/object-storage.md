---
kind: downstream-contract
scope: object-storage
status: draft
origin: generated
source_paths: [src/octop_harness/backends/s3_backend.py, src/octop_harness/backends/cos_backend.py, src/octop_harness/backends/oss_backend.py, src/octop_harness/backends/obs_backend.py, src/octop_harness/backends/cloud_storage_base.py, src/octop_harness/backends/storage_errors.py]
symbols: [S3Config, S3Backend, cos_spec_to_s3_compat, CosConfig, OssConfig, ObsConfig, CloudStorageBackend, classify_storage_error]
upstream: [integrations/index.md, architecture/backends-and-storage.md]
downstream: []
---

# 下游出向接口契约：对象存储（S3 / COS / OSS / OBS）

四家对象存储把 deepagents 的虚拟文件 `/foo/bar.txt` 映射为 `<prefix>foo/bar.txt`，对象体是 `FileData` JSON 信封（`src/octop_harness/backends/s3_backend.py:13`）。四者都继承 `CloudStorageBackend`，只各自实现 SDK 原语；错误统一由 `storage_errors.py` 归一为 `message_key`。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 业务封装文件 | `backends/s3_backend.py` / `cos_backend.py` / `oss_backend.py` / `obs_backend.py` | 参数字典组装与返回解包层 |
| 底层传输底座 | `boto3` / `qcloud_cos.CosS3Client` / `oss2.Bucket` / `obs.ObsClient` | `src/octop_harness/backends/s3_backend.py:229`、`src/octop_harness/backends/cos_backend.py:93`、`src/octop_harness/backends/oss_backend.py:63`、`src/octop_harness/backends/obs_backend.py:72` |
| 公共基类 | `CloudStorageBackend` | `src/octop_harness/backends/cloud_storage_base.py:92` |
| 公共对象体 | `{"content": "...", "encoding": "utf-8", "created_at": "...", "modified_at": "..."}` | `src/octop_harness/backends/s3_backend.py:17` |
| 成功判定 | SDK 调用无异常；`get_object` 返回 `Body.read()` bytes；不存在返回 `None` | `src/octop_harness/backends/s3_backend.py:297`–`:304` |
| 签名与寻址 | S3 默认 `signature_version="s3v4"`，自定义 endpoint 默认 path-style | `src/octop_harness/backends/s3_backend.py:85`、`:199` |
| 错误归一 | `_CODE_KEYS` 20 项 + `_PHRASE_KEYS` 正则 + `_OP_KEYS` | `src/octop_harness/backends/storage_errors.py:24`、`:74`、`:110` |

## 2. 本仓上游调用方反查表

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点 |
|---|---|---|---|
| `S3Config.from_kwargs` / `S3Backend` | `_build_s3` | 后端解析 `type="s3"` | `src/octop_harness/backends/__init__.py:488` |
| `cos_spec_to_s3_compat` | `_build_cos` 的 S3 协议回退路径 | 原生 SDK 缺失时 | `src/octop_harness/backends/s3_backend.py:473` |
| `CosConfig` / `OssConfig` / `ObsConfig` | `_build_cos` / `_build_oss` / `_build_obs` | 后端解析 | `src/octop_harness/backends/__init__.py:522`、`:541`、`:558` |
| `CloudStorageBackend` 各 `read/write/ls` | `BackendWorkspace` 的 L1 门面 | 全部 Agent 文件工具 | `src/octop_harness/backends/workspace.py:361` |
| `classify_storage_error` / `probe_backend` | 后端连通性探测 | 宿主配置校验 | `src/octop_harness/backends/probe.py:42` |

## 3. 逐家连接参数字典（Full Spec Schemas）

### 3.1 `S3Config`（`src/octop_harness/backends/s3_backend.py:145-201`）

| 字典键 | 类型 | 必填 | 默认值 | 转换规则 | 锚点 |
|---|---|---|---|---|---|
| `bucket` | `str` | 是 | — | 空则 `ValueError` | `:164`、`:176` |
| `access_key_id` / `secret_access_key` | `str` | 是 | — | 兼容旧键 `aws_access_key_id` / `aws_secret_access_key` 自动改名 | `:165`、`:191`–`:194` |
| `region` | `str` | 否 | `""` | 非空才传 `region_name` | `:167`、`:239` |
| `endpoint_url` | `str` | 否 | `""` | 非空才传；同时默认 `addressing_style="path"` | `:168`、`:199`–`:200`、`:241` |
| `prefix` | `str` | 否 | `""` | `strip("/")` 归一 | `:169`、`:179` |
| `addressing_style` | `str` | 否 | `"virtual"` | 别名 `s3_force_path_style` / `force_path_style` / `path_style` → `"path"`/`"virtual"` | `:170`、`:53`–`:69` |
| `signature_version` | `str` | 否 | `"s3v4"` | 可切 `"s3"`（SigV2）触发备用 client | `:171`、`:245` |
| `extra` | `dict` | 否 | `{}` | 未知键全部收进 `extra` 不丢弃 | `:172`、`:197` |

boto3 client 组装字典（`_build_client`，`:231`–`:243`）：`aws_access_key_id`、`aws_secret_access_key`、`config=Config(signature_version, s3={"addressing_style"}, request_checksum_calculation="when_required", response_checksum_validation="when_required")`，可选 `region_name`、`endpoint_url`。请求字典示例：`list_objects_v2(Bucket, Prefix, Delimiter="/", MaxKeys=1000, ContinuationToken?)`（`:348`–`:355`）、`put_object(Bucket, Key, Body)`（`:327`）、`copy_object(Bucket, Key, CopySource={"Bucket","Key"})`（`:449`–`:452`）。

### 3.2 `CosConfig`（`src/octop_harness/backends/cos_backend.py:50-88`）

| 字典键 | 类型 | 必填 | 默认值 | 转换规则 | 锚点 |
|---|---|---|---|---|---|
| `bucket` | `str` | 是 | — | 必须含 APPID 后缀（如 `my-bucket-1250000000`） | `:63`、`:79` |
| `region` | `str` | 是 | — | 空则 `ValueError` | `:64`、`:80` |
| `secret_id` / `secret_key` | `str` | 是 | — | 腾讯云 SecretId/SecretKey | `:65`–`:66`、`:81` |
| `prefix` | `str` | 否 | `""` | `strip("/")` | `:67`、`:82` |
| `token` | `str`/`None` | 否 | `None` | STS 临时凭据 | `:68` |
| `scheme` | `str` | 否 | `"https"` | 生产必须 https | `:69` |
| `timeout` | `int`/`None` | 否 | `30` | 每请求超时 | `:70` |
| `endpoint` | `str`/`None` | 否 | `None` | 默认 `cos.<region>.myqcloud.com` | `:71` |
| `extra_config` | `dict` | 否 | `{}` | 透传 SDK | `:72` |

`cos_spec_to_s3_compat`（`src/octop_harness/backends/s3_backend.py:473`）在原生 SDK 缺失时把 COS spec 转成 S3 spec：`{type:"s3", bucket, access_key_id: secret_id, secret_access_key: secret_key, region, endpoint_url, addressing_style:"virtual", prefix?}`（`:490`–`:501`）。

### 3.3 `OssConfig`（`src/octop_harness/backends/oss_backend.py:25-58`）与 `ObsConfig`（`src/octop_harness/backends/obs_backend.py:28-65`）

| 字典键 | OSS | OBS | 默认值 | 转换规则 |
|---|---|---|---|---|
| `bucket` | 必填 | 必填 | — | 空则 `ValueError` |
| `endpoint` | 必填 | 必填 | — | `endpoint_url` property 对无 scheme 的补 `https://`（`src/octop_harness/backends/oss_backend.py:52`、`src/octop_harness/backends/obs_backend.py:66`） |
| `access_key_id` | 必填 | 必填 | — | AK |
| `access_key_secret` / `secret_access_key` | 必填 | 必填 | — | SK |
| `prefix` | 否 | 否 | `""` | `strip("/")` |
| `connect_timeout` | 否 | 否（**兼容保留，不单独传给 SDK**） | `30` | OBS 注释明确只有一个 socket timeout（`src/octop_harness/backends/obs_backend.py:39`） |
| `socket_timeout` | — | 否 | `60` | 传给 `ObsClient` |
| `security_token` | — | 否 | `None` | STS token |
| `extra_kwargs` | 否 | 否 | `{}` | 透传 SDK |

`oss2.Bucket(auth, endpoint_url, bucket, connect_timeout=..., is_cname=False)`（`src/octop_harness/backends/oss_backend.py:88`）；OBS `_OBS_NOT_FOUND_CODES = {404, 405}`（`src/octop_harness/backends/obs_backend.py:25`）。

## 4. 返回解包与错误翻译

| 下游返回 / 异常 | 本仓处理 | 锚点 |
|---|---|---|
| `get_object` → `resp["Body"].read()` | `bytes`，经 `_parse_body` 转 `FileData` | `src/octop_harness/backends/s3_backend.py:304`、`src/octop_harness/backends/cloud_storage_base.py:92` |
| `list_objects_v2` → `Contents[]` / `CommonPrefixes[]` | 映射为 `FileInfo(path, is_dir, size?, modified_at?)`，`_normalize_ls_entries` 排序去重 | `src/octop_harness/backends/s3_backend.py:358`–`:379` |
| `IsTruncated` + `NextContinuationToken` | 循环翻页，`MaxKeys=1000` | `src/octop_harness/backends/s3_backend.py:373`–`:377` |
| `ClientError` `NoSuchKey`/`404`/`NotFound` | 返回 `None`（不抛） | `src/octop_harness/backends/s3_backend.py:301` |
| `NotImplemented` / `SignatureDoesNotMatch` | 依次降级 `list_objects` v1 → 另一签名版本的备用 client | `src/octop_harness/backends/s3_backend.py:276`–`:289`、`:99`–`:106` |
| 任意 SDK 异常 | `extract_storage_error_code` 提取 `response.Error.Code` → `_CODE_KEYS` 映射 `probe_*` message_key | `src/octop_harness/backends/storage_errors.py:130`、`:170` |

## 源码锚点索引（Source Anchor Index）

> 本页 `source_paths` 声明文件与真实顶层符号的对应关系，Agent 按 `path:line` 回读源码字面核验：

| 声明的源码文件 | 首个顶层符号（`路径:行号`） | 本页分析位置 |
|---|---|---|
| `src/octop_harness/backends/cos_backend.py` | `CosConfig:50` | 本页契约表与调用树 |
| `src/octop_harness/backends/oss_backend.py` | `OssConfig:25` | 本页契约表与调用树 |
| `src/octop_harness/backends/obs_backend.py` | `ObsConfig:28` | 本页契约表与调用树 |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **新增/改 spec 键**：同步对应 Config dataclass 的 `from_kwargs`、`backends/__init__.py` 的 `_build_*`、`tests/test_backends.py` / `tests/test_s3_compat.py` / `tests/test_cos_backend.py` / `tests/test_obs_backend.py`，以及 [后端与存储组件](../../architecture/backends-and-storage.md) 的分发表。
- **新增错误码**：在 `src/octop_harness/backends/storage_errors.py:24` 的 `_CODE_KEYS`、`:49` 的 `_FRIENDLY`、`:74` 的 `_PHRASE_KEYS` 三处成对补齐；漏 `_FRIENDLY` 会让 `classify_storage_error` 返回 `KeyError` 风险文本。
- **特殊协议陷阱**：botocore 1.36+ 的可选 CRC32 头会被兼容存储以 `NotImplemented` 拒绝，必须保留 `request_checksum_calculation="when_required"`（`src/octop_harness/backends/s3_backend.py:88`）；COS bucket 名必须带 APPID；OBS 的 `connect_timeout` 是历史兼容字段，真正生效的是 `socket_timeout`；`write` 为 create-only，覆盖写必须用 `backend_write_force`（`src/octop_harness/backends/utils.py:116`）。
- **必跑单测**：`pytest tests/test_backends.py tests/test_s3_compat.py tests/test_cos_backend.py tests/test_cos_delete.py tests/test_obs_backend.py tests/test_storage_errors.py tests/test_backend_probe.py`。
- 错误码全景见 [错误码字典](../../contracts/error-codes.md)；SQL 型存储见 [Postgres 下游](postgres.md)。
