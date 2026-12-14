<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="off-suite · 逐个裁出人脸并将修饰结果贴回原图"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/149-clahe-batch.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

把分割结果转为可裁剪的人脸区域，逐个处理后再贴回原图。配套工具可调整遮罩边界、增强局部对比度，并将一批结果排成网格。

## 使用示例

![接入人脸分割结果 → 转为人脸裁剪区域 → 逐个调整局部画面 → 按区域贴回原图](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.3**　·　**18** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-off-suite-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **GW Number Formatting Node**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [GW Number Formatting Node](docs-cn/ports-01.md#node-1) | `GW Number Formatting` | 2 / 0 | `STRING` |
| [Apply CLAHE](docs-cn/ports-01.md#node-2) | `Apply CLAHE` | 3 / 0 | `IMAGE` |
| [Cached Image Load From URL](docs-cn/ports-01.md#node-3) | `Cached Image Load From URL` | 1 / 2 | `IMAGE` · `MASK` · `BOOLEAN` |
| [Calculate mask bound](docs-cn/ports-01.md#node-4) | `CalcMaskBound` | 3 / 0 | `INT` |
| [Crop Center with SEGS](docs-cn/ports-01.md#node-5) | `Crop Center with SEGS` | 2 / 0 | `IMAGE` |
| [Dilate Mask for Each Face](docs-cn/ports-01.md#node-6) | `Dilate Mask for Each Face` | 3 / 0 | `MASK` |
| [DONT USE THIS](docs-cn/ports-01.md#node-7) | `Crop Center wigh SEGS` | 2 / 0 | `IMAGE` |
| [Grid Image from batch (OFF)](docs-cn/ports-01.md#node-8) | `Grid Image from batch (OFF)` | 9 / 0 | `IMAGE` |
| [Image Crop Fit Node](docs-cn/ports-01.md#node-9) | `Image Crop Fit` | 1 / 0 | `IMAGE` |
| [Image Resize Fit](docs-cn/ports-01.md#node-10) | `Image Resize Fit` | 1 / 1 | `IMAGE` |
| [OFF SEGS to Image](docs-cn/ports-02.md#node-11) | `OFF SEGS to Image` | 1 / 1 | `IMAGE` |
| [Paste Face Segment to Image](docs-cn/ports-02.md#node-12) | `Paste Face Segment to Image` | 3 / 0 | `IMAGE` |
| [Query Gender and Age](docs-cn/ports-02.md#node-13) | `Query Gender and Age` | 2 / 0 | `STRING` · `NUMBER` |
| [Random Seed from List](docs-cn/ports-02.md#node-14) | `RandomSeedfromList` | 1 / 0 | `INT` |
| [Safe Mask to Image](docs-cn/ports-02.md#node-15) | `Safe Mask to Image` | 2 / 0 | `IMAGE` |
| [SEGS to Face Crop Data](docs-cn/ports-02.md#node-16) | `SEGS to Face Crop Data` | 2 / 0 | `IMAGE` · `CROP_DATA` |
| [VAE Encode For Inpaint V2](docs-cn/ports-02.md#node-17) | `VAE Encode For Inpaint V2` | 4 / 0 | `LATENT` · `IMAGE` · `MASK` |
| [Watermarking](docs-cn/ports-02.md#node-18) | `Watermarking` | 2 / 0 | `IMAGE` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-off-suite-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-off-suite](https://github.com/Off-Live/ComfyUI-off-suite) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`7` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
