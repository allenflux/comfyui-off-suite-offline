# off-suite · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [GW Number Formatting Node](#node-1) | `GW Number Formatting` | 2 / 0 | `STRING` |
| [Apply CLAHE](#node-2) | `Apply CLAHE` | 3 / 0 | `IMAGE` |
| [Cached Image Load From URL](#node-3) | `Cached Image Load From URL` | 1 / 2 | `IMAGE` · `MASK` · `BOOLEAN` |
| [Calculate mask bound](#node-4) | `CalcMaskBound` | 3 / 0 | `INT` |
| [Crop Center with SEGS](#node-5) | `Crop Center with SEGS` | 2 / 0 | `IMAGE` |
| [Dilate Mask for Each Face](#node-6) | `Dilate Mask for Each Face` | 3 / 0 | `MASK` |
| [DONT USE THIS](#node-7) | `Crop Center wigh SEGS` | 2 / 0 | `IMAGE` |
| [Grid Image from batch (OFF)](#node-8) | `Grid Image from batch (OFF)` | 9 / 0 | `IMAGE` |
| [Image Crop Fit Node](#node-9) | `Image Crop Fit` | 1 / 0 | `IMAGE` |
| [Image Resize Fit](#node-10) | `Image Resize Fit` | 1 / 1 | `IMAGE` |

<a name="node-1"></a>

### GW Number Formatting Node

Workflow ID `GW Number Formatting` · Menu `GW`

![GW Number Formatting Node · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_number` | `INT` | Integer |
| Required | `width` | `INT` | 0 to 10 |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-2"></a>

### Apply CLAHE

Workflow ID `Apply CLAHE` · Menu `OFF`

![Apply CLAHE · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `clip_limit` | `FLOAT` | Float |
| Required | `grid_size` | `INT` | Integer |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-3"></a>

### Cached Image Load From URL

Workflow ID `Cached Image Load From URL` · Menu `OFF`

![Cached Image Load From URL · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `url` | `STRING` | Text |
| Optional | `keep_alpha_channel` | `BOOLEAN` | Boolean |
| Optional | `output_mode` | `BOOLEAN` | Boolean |
| Output 1 | `images` | `IMAGE` | List |
| Output 2 | `masks` | `MASK` | List |
| Output 3 | `has_image` | `BOOLEAN` | Boolean |

<a name="node-4"></a>

### Calculate mask bound

Workflow ID `CalcMaskBound` · Menu `OFF`

![Calculate mask bound · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `padding` | `INT` | Integer |
| Required | `ratio` | `FLOAT` | 0.7 to 1.5 |
| Output 1 | `INT` | `INT` | Integer |
| Output 2 | `INT` | `INT` | Integer |
| Output 3 | `INT` | `INT` | Integer |
| Output 4 | `INT` | `INT` | Integer |
| Output 5 | `INT` | `INT` | Integer |
| Output 6 | `INT` | `INT` | Integer |

<a name="node-5"></a>

### Crop Center with SEGS

Workflow ID `Crop Center with SEGS` · Menu `OFF`

![Crop Center with SEGS · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `segs` | `SEGS` | — |
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-6"></a>

### Dilate Mask for Each Face

Workflow ID `Dilate Mask for Each Face` · Menu `OFF`

![Dilate Mask for Each Face · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `segs` | `SEGS` | — |
| Required | `dilation_factor` | `FLOAT` | 0.0 to 10.0 |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-7"></a>

### DONT USE THIS

Workflow ID `Crop Center wigh SEGS` · Menu `OFF`

![DONT USE THIS · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `segs` | `SEGS` | — |
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-8"></a>

### Grid Image from batch (OFF)

Workflow ID `Grid Image from batch (OFF)` · Menu `OFF`

![Grid Image from batch (OFF) · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `border_width` | `INT` | 0 to 100 |
| Required | `number_of_columns` | `INT` | 1 to 24 |
| Required | `max_cell_size` | `INT` | 32 to 2048 |
| Required | `border_red` | `INT` | 0 to 255 |
| Required | `border_green` | `INT` | 0 to 255 |
| Required | `border_blue` | `INT` | 0 to 255 |
| Required | `border_radius` | `INT` | 0 to 128 |
| Required | `target_size` | `INT` | 0 to 8192 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-9"></a>

### Image Crop Fit Node

Workflow ID `Image Crop Fit` · Menu `OFF`

![Image Crop Fit Node · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-10"></a>

### Image Resize Fit

Workflow ID `Image Resize Fit` · Menu `OFF`

![Image Resize Fit · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Optional | `size` | `INT` | Integer |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Next](ports-02.md)
