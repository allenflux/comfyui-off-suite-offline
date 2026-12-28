# comfyui-off-suite-offline 1.0.3

基于 1.0.2 版本的离线包，源包 SHA-256 为 `b1f240c473f996d26d2e52ff28eec9e071e8138a0011e9fe64156cec6b9d1829`。保留节点 ID、工作流参数、依赖与许可证。使用 Linux x86_64、CPython 3.12 和 ComfyUI 0.48.1，安装选项 `--mode local --no-deps --exit-on-fail`。

## 内存预检

按类型提升和输出缓冲区宽度估算 cat 和 stack，按填充值推断 full 的默认类型。repeat_interleave 按实际重复总量和每项元素数计算。沿用原来 64 MiB 的预检门槛和 ComfyUI 的内存检查接口。预检针对输出张量，不涵盖所有算子的内部临时空间。

补丁在 2.5 GiB 无网络 CPU 容器通过类型、输出尺寸、拒绝与恢复回归。每个适用模块覆盖 9 个生产阈值边界，超预算场景用拦截后端验证。GPU 异步路径只做接口检查。最终 ZIP 的 SHA-256、单包断网启动、注册核验与签名状态见按版本配套的外部发布记录。未单独承诺所有业务模型推理均通过。

## 上一版打包记录

# comfyui-off-suite-offline 1.0.2

本版本适用于 Linux x86_64、CPython 3.12、ComfyUI 0.48.1。使用 `--mode local --no-deps --exit-on-fail`，解压到独立节点目录。

本版保留 18 项原有图节点 ID。独立断网启动、节点定义和摘要以实际发布的运行报告为准。启动验证不涵盖所有模型或外部服务。授权说明和基线摘要见 DISTRIBUTION.md。请保留各组件的许可。

## 基线打包记录

# Packaging & Hardening Summary — `comfyui-off-suite-offline`

| Field | Value |
| --- | --- |
| Package Name | `comfyui-off-suite-offline` |
| Version | `1.0.1` |
| PublisherId | `allenflux` |
| Upstream Source | `https://github.com/Off-Live/ComfyUI-off-suite` (`unknown`) |
| Python Files Modified | `2` / `6` |
| OOM Preflight Call Sites Guarded | `7` |
| HuggingFace Calls Hardened (`local_files_only=True`) | `0` |
| Runtime `pip` Calls Neutralized | `0` |
| `torch.cuda.empty_cache()` Guarded | `0` |
| Top-Level `PromptServer.instance` Guarded | `0` |
| Remote Web Assets Localized | `all local / no remote runtime assets` |
| Built-in Offline Fallbacks | `none required` |
| Non-Runtime Bloat / Cache Files Stripped | `0` |
| Syntax Check (`compile` all `.py`) | **PASS** (`0` compiled, `0` pre-existing upstream non-Py3 skipped) |
| Public Safety Scan | **PASS** (0 internal paths/domains/tokens) |
| Live ComfyUI Acceptance | Deferred to batch real-GPU-host verification |

## Security Hardening (1.0.4, 2026-12-26)

- Added SSRF IP/metadata filtering (`allow_redirects=False`, `trust_env=False`) and removed raw `response.text` exception leakage in `modules/image_loader.py:cached_image_load_from_url`.
- Added 64 MiB streaming download size limit and 45s wall-clock deadline to `cached_image_load_from_url`, and disabled `file://` local file reads in `load_images_from_url`.
