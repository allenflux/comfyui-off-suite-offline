# off-suite · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### GW

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [GW Number Formatting Node](ports-01.md#node-1) | `GW Number Formatting` | 2 / 0 | `STRING` |

<a name="group-2"></a>

### OFF

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply CLAHE](ports-01.md#node-2) | `Apply CLAHE` | 3 / 0 | `IMAGE` |
| [Cached Image Load From URL](ports-01.md#node-3) | `Cached Image Load From URL` | 1 / 2 | `IMAGE` · `MASK` · `BOOLEAN` |
| [Calculate mask bound](ports-01.md#node-4) | `CalcMaskBound` | 3 / 0 | `INT` |
| [Crop Center with SEGS](ports-01.md#node-5) | `Crop Center with SEGS` | 2 / 0 | `IMAGE` |
| [Dilate Mask for Each Face](ports-01.md#node-6) | `Dilate Mask for Each Face` | 3 / 0 | `MASK` |
| [DONT USE THIS](ports-01.md#node-7) | `Crop Center wigh SEGS` | 2 / 0 | `IMAGE` |
| [Grid Image from batch (OFF)](ports-01.md#node-8) | `Grid Image from batch (OFF)` | 9 / 0 | `IMAGE` |
| [Image Crop Fit Node](ports-01.md#node-9) | `Image Crop Fit` | 1 / 0 | `IMAGE` |
| [Image Resize Fit](ports-01.md#node-10) | `Image Resize Fit` | 1 / 1 | `IMAGE` |
| [OFF SEGS to Image](ports-02.md#node-11) | `OFF SEGS to Image` | 1 / 1 | `IMAGE` |
| [Paste Face Segment to Image](ports-02.md#node-12) | `Paste Face Segment to Image` | 3 / 0 | `IMAGE` |
| [Query Gender and Age](ports-02.md#node-13) | `Query Gender and Age` | 2 / 0 | `STRING` · `NUMBER` |
| [Random Seed from List](ports-02.md#node-14) | `RandomSeedfromList` | 1 / 0 | `INT` |
| [Safe Mask to Image](ports-02.md#node-15) | `Safe Mask to Image` | 2 / 0 | `IMAGE` |
| [SEGS to Face Crop Data](ports-02.md#node-16) | `SEGS to Face Crop Data` | 2 / 0 | `IMAGE` · `CROP_DATA` |
| [VAE Encode For Inpaint V2](ports-02.md#node-17) | `VAE Encode For Inpaint V2` | 4 / 0 | `LATENT` · `IMAGE` · `MASK` |
| [Watermarking](ports-02.md#node-18) | `Watermarking` | 2 / 0 | `IMAGE` |
