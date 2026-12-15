# off-suite

简体中文 · [English](README.en.md)

## 简介

把分割结果转为可裁剪的人脸区域，逐个处理后再贴回原图。

**主要功能**

- 按 `face_index` 选择分割结果中的人脸
- 局部对比度增强可调整裁剪阈值和网格大小
- 用 `CROP_DATA` 保存回贴位置

<a name="catalog"></a>

[查看全部 18 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>分别处理合照中的每张脸</summary>

处理合照时，先把人脸分割结果转换为独立裁剪区域，逐个调整局部对比度或遮罩边界，再按记录的位置把每张脸贴回原图。

相关节点　[SEGS to Face Crop Data](docs-cn/ports-02.md#node-16) · [Apply CLAHE](docs-cn/ports-01.md#node-2) · [Paste Face Segment to Image](docs-cn/ports-02.md#node-12)

![分别处理合照中的每张脸](docs-cn/art/workflow.svg)

![SEGS to Face Crop Data 接线图](docs-cn/art/node-016.svg)

</details>

<details>
<summary>批量增强局部对比度</summary>

对两张图应用 CLAHE，将 `clip_limit` 设为 `1.5`，`grid_size` 设为 `4`。

示例节点　[Apply CLAHE](docs-cn/ports-01.md#node-2)

![批量增强局部对比度](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

[批量增强局部对比度 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/149-clahe-batch.json)

预览图尺寸应为 `96 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-off-suite-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `SEGS to Face Crop Data`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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
