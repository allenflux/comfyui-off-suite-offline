# off-suite · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `GW Number Formatting`　·　菜单 `GW`

![GW Number Formatting Node · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_number` | `INT` | 整数 |
| 必填 | `width` | `INT` | 0 ～ 10 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-2"></a>

### Apply CLAHE

工作流标识 `Apply CLAHE`　·　菜单 `OFF`

![Apply CLAHE · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `clip_limit` | `FLOAT` | 浮点数 |
| 必填 | `grid_size` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Cached Image Load From URL

工作流标识 `Cached Image Load From URL`　·　菜单 `OFF`

![Cached Image Load From URL · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `url` | `STRING` | 文本 |
| 可选 | `keep_alpha_channel` | `BOOLEAN` | 布尔值 |
| 可选 | `output_mode` | `BOOLEAN` | 布尔值 |
| 输出 1 | `images` | `IMAGE` | 列表 |
| 输出 2 | `masks` | `MASK` | 列表 |
| 输出 3 | `has_image` | `BOOLEAN` | 布尔值 |

<a name="node-4"></a>

### Calculate mask bound

工作流标识 `CalcMaskBound`　·　菜单 `OFF`

![Calculate mask bound · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `padding` | `INT` | 整数 |
| 必填 | `ratio` | `FLOAT` | 0.7 ～ 1.5 |
| 输出 1 | `INT` | `INT` | 整数 |
| 输出 2 | `INT` | `INT` | 整数 |
| 输出 3 | `INT` | `INT` | 整数 |
| 输出 4 | `INT` | `INT` | 整数 |
| 输出 5 | `INT` | `INT` | 整数 |
| 输出 6 | `INT` | `INT` | 整数 |

<a name="node-5"></a>

### Crop Center with SEGS

工作流标识 `Crop Center with SEGS`　·　菜单 `OFF`

![Crop Center with SEGS · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `segs` | `SEGS` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-6"></a>

### Dilate Mask for Each Face

工作流标识 `Dilate Mask for Each Face`　·　菜单 `OFF`

![Dilate Mask for Each Face · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `segs` | `SEGS` | — |
| 必填 | `dilation_factor` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-7"></a>

### DONT USE THIS

工作流标识 `Crop Center wigh SEGS`　·　菜单 `OFF`

![DONT USE THIS · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `segs` | `SEGS` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### Grid Image from batch (OFF)

工作流标识 `Grid Image from batch (OFF)`　·　菜单 `OFF`

![Grid Image from batch (OFF) · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `border_width` | `INT` | 0 ～ 100 |
| 必填 | `number_of_columns` | `INT` | 1 ～ 24 |
| 必填 | `max_cell_size` | `INT` | 32 ～ 2048 |
| 必填 | `border_red` | `INT` | 0 ～ 255 |
| 必填 | `border_green` | `INT` | 0 ～ 255 |
| 必填 | `border_blue` | `INT` | 0 ～ 255 |
| 必填 | `border_radius` | `INT` | 0 ～ 128 |
| 必填 | `target_size` | `INT` | 0 ～ 8192 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-9"></a>

### Image Crop Fit Node

工作流标识 `Image Crop Fit`　·　菜单 `OFF`

![Image Crop Fit Node · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-10"></a>

### Image Resize Fit

工作流标识 `Image Resize Fit`　·　菜单 `OFF`

![Image Resize Fit · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 可选 | `size` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
