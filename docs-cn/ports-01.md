# ComfyUI-off-suite · 接线图册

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

```mermaid
flowchart LR
    N["GW Number Formatting Node"]
    A["input_number · INT<br/>width · INT"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_number` | `INT` | 整数 |
| 必填 | `width` | `INT` | 0 ～ 10 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-2"></a>

### Apply CLAHE

工作流标识 `Apply CLAHE`　·　菜单 `OFF`

```mermaid
flowchart LR
    N["Apply CLAHE"]
    A["image · IMAGE<br/>clip_limit · FLOAT<br/>grid_size · INT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `clip_limit` | `FLOAT` | 浮点数 |
| 必填 | `grid_size` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Cached Image Load From URL

工作流标识 `Cached Image Load From URL`　·　菜单 `OFF`

```mermaid
flowchart LR
    N["Cached Image Load From URL"]
    A["url · STRING"] -->|必填| N
    B["keep_alpha_channel · BOOLEAN<br/>output_mode · BOOLEAN"] -->|可选| N
    N -->|输出| Z["images · IMAGE<br/>masks · MASK<br/>has_image · BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Calculate mask bound"]
    A["mask · MASK<br/>padding · INT<br/>ratio · FLOAT"] -->|必填| N
    N -->|输出| Z["INT<br/>INT<br/>INT<br/>INT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Crop Center with SEGS"]
    A["segs · SEGS<br/>image · IMAGE"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `segs` | `SEGS` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-6"></a>

### Dilate Mask for Each Face

工作流标识 `Dilate Mask for Each Face`　·　菜单 `OFF`

```mermaid
flowchart LR
    N["Dilate Mask for Each Face"]
    A["mask · MASK<br/>segs · SEGS<br/>dilation_factor · FLOAT"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `segs` | `SEGS` | — |
| 必填 | `dilation_factor` | `FLOAT` | 0.0 ～ 10.0 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-7"></a>

### DONT USE THIS

工作流标识 `Crop Center wigh SEGS`　·　菜单 `OFF`

```mermaid
flowchart LR
    N["DONT USE THIS"]
    A["segs · SEGS<br/>image · IMAGE"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `segs` | `SEGS` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### Grid Image from batch (OFF)

工作流标识 `Grid Image from batch (OFF)`　·　菜单 `OFF`

```mermaid
flowchart LR
    N["Grid Image from batch (OFF)"]
    A["images · IMAGE<br/>border_width · INT<br/>number_of_columns · INT<br/>max_cell_size · INT<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Image Crop Fit Node"]
    A["image · IMAGE"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-10"></a>

### Image Resize Fit

工作流标识 `Image Resize Fit`　·　菜单 `OFF`

```mermaid
flowchart LR
    N["Image Resize Fit"]
    A["image · IMAGE"] -->|必填| N
    B["size · INT"] -->|可选| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 可选 | `size` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
