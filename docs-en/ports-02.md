# off-suite · Node reference

[Node index](nodes.md) · [Previous](ports-01.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `OFF SEGS to Image` · Menu `OFF`

![OFF SEGS to Image · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `segs` | `SEGS` | — |
| Optional | `fallback_image_opt` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-12"></a>

### Paste Face Segment to Image

Workflow ID `Paste Face Segment to Image` · Menu `OFF`

![Paste Face Segment to Image · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `orig_image` | `IMAGE` | Image batch |
| Required | `crop_image` | `IMAGE` | Image batch |
| Required | `crop_data` | `CROP_DATA` | — |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-13"></a>

### Query Gender and Age

Workflow ID `Query Gender and Age` · Menu `OFF`

![Query Gender and Age · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `INSIGHTFACE` | — |
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `NUMBER` | `NUMBER` | — |

<a name="node-14"></a>

### Random Seed from List

Workflow ID `RandomSeedfromList` · Menu `OFF`

![Random Seed from List · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `seed_string` | `STRING` | Text |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-15"></a>

### Safe Mask to Image

Workflow ID `Safe Mask to Image` · Menu `OFF`

![Safe Mask to Image · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-16"></a>

### SEGS to Face Crop Data

Workflow ID `SEGS to Face Crop Data` · Menu `OFF`

![SEGS to Face Crop Data · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `segs` | `SEGS` | — |
| Required | `face_index` | `INT` | Integer |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `CROP_DATA` | `CROP_DATA` | — |

<a name="node-17"></a>

### VAE Encode For Inpaint V2

Workflow ID `VAE Encode For Inpaint V2` · Menu `OFF`

![VAE Encode For Inpaint V2 · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pixels` | `IMAGE` | Image batch |
| Required | `vae` | `VAE` | VAE |
| Required | `mask` | `MASK` | Mask |
| Required | `mask_blur` | `INT` | 0 to 64 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |
| Output 2 | `IMAGE` | `IMAGE` | Image batch |
| Output 3 | `MASK` | `MASK` | Mask |

<a name="node-18"></a>

### Watermarking

Workflow ID `Watermarking` · Menu `OFF`

![Watermarking · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `source` | `IMAGE` | Image batch |
| Required | `watermark` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-01.md)
