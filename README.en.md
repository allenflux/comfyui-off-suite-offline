# off-suite

[简体中文](README.md) · English

## About

Convert segmented faces into individual crops, process them separately, and paste each result back at its recorded position.

**Features**

- Select a segmented face by `face_index`
- Tune the clip limit and grid size for local contrast enhancement
- Preserve placement information in `CROP_DATA`

<a name="catalog"></a>

[Browse all 18 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Edit faces individually in a group photo</summary>

1. Connect the face segments.
2. Convert segments into face crops.
3. Adjust each crop separately.
4. Paste crops into the original image.

Nodes · [SEGS to Face Crop Data](docs-en/ports-02.md#node-16) · [Apply CLAHE](docs-en/ports-01.md#node-2) · [Paste Face Segment to Image](docs-en/ports-02.md#node-12)

![Edit faces individually in a group photo (Chinese diagram)](docs-cn/art/workflow.svg)

![SEGS to Face Crop Data wiring diagram](docs-cn/art/node-016.svg)

</details>

<details>
<summary>Adjust local contrast in a batch</summary>

CLAHE processes two images with `clip_limit` set to `1.5` and `grid_size` set to `4`.

Example node · [Apply CLAHE](docs-en/ports-01.md#node-2)

![Adjust local contrast in a batch](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

[Adjust local contrast in a batch · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/149-clahe-batch.json)

The preview should measure `96 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-off-suite-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `SEGS to Face Crop Data`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
