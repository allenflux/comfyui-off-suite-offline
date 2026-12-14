# off-suite · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [OFF SEGS to Image](#node-11) | `OFF SEGS to Image` | 1 / 1 | `IMAGE` |
| [Paste Face Segment to Image](#node-12) | `Paste Face Segment to Image` | 3 / 0 | `IMAGE` |
| [Query Gender and Age](#node-13) | `Query Gender and Age` | 2 / 0 | `STRING` · `NUMBER` |
| [Random Seed from List](#node-14) | `RandomSeedfromList` | 1 / 0 | `INT` |
| [Safe Mask to Image](#node-15) | `Safe Mask to Image` | 2 / 0 | `IMAGE` |
| [SEGS to Face Crop Data](#node-16) | `SEGS to Face Crop Data` | 2 / 0 | `IMAGE` · `CROP_DATA` |
| [VAE Encode For Inpaint V2](#node-17) | `VAE Encode For Inpaint V2` | 4 / 0 | `LATENT` · `IMAGE` · `MASK` |
| [Watermarking](#node-18) | `Watermarking` | 2 / 0 | `IMAGE` |

<a name="node-11"></a>

### OFF SEGS to Image

工作流标识 `OFF SEGS to Image`　·　菜单 `OFF`

![OFF SEGS to Image · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `segs` | `SEGS` | — |
| 可选 | `fallback_image_opt` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-12"></a>

### Paste Face Segment to Image

工作流标识 `Paste Face Segment to Image`　·　菜单 `OFF`

![Paste Face Segment to Image · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `orig_image` | `IMAGE` | 图像批次 |
| 必填 | `crop_image` | `IMAGE` | 图像批次 |
| 必填 | `crop_data` | `CROP_DATA` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-13"></a>

### Query Gender and Age

工作流标识 `Query Gender and Age`　·　菜单 `OFF`

![Query Gender and Age · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `INSIGHTFACE` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `NUMBER` | `NUMBER` | — |

<a name="node-14"></a>

### Random Seed from List

工作流标识 `RandomSeedfromList`　·　菜单 `OFF`

![Random Seed from List · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `seed_string` | `STRING` | 文本 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-15"></a>

### Safe Mask to Image

工作流标识 `Safe Mask to Image`　·　菜单 `OFF`

![Safe Mask to Image · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-16"></a>

### SEGS to Face Crop Data

工作流标识 `SEGS to Face Crop Data`　·　菜单 `OFF`

![SEGS to Face Crop Data · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `segs` | `SEGS` | — |
| 必填 | `face_index` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `CROP_DATA` | `CROP_DATA` | — |

<a name="node-17"></a>

### VAE Encode For Inpaint V2

工作流标识 `VAE Encode For Inpaint V2`　·　菜单 `OFF`

![VAE Encode For Inpaint V2 · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pixels` | `IMAGE` | 图像批次 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `mask_blur` | `INT` | 0 ～ 64 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 2 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 3 | `MASK` | `MASK` | 遮罩 |

<a name="node-18"></a>

### Watermarking

工作流标识 `Watermarking`　·　菜单 `OFF`

![Watermarking · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source` | `IMAGE` | 图像批次 |
| 必填 | `watermark` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)
