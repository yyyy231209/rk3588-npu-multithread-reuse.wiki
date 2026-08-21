# 软件环境 · Wiki

> **Software Setup** — 3rdparty directory layout (librga / rknpu2 / jpeg_turbo / stb_image), OpenCV, and the dma_heap device with where to get each piece.

---

## 依赖总览 / Dependency Overview

| 依赖 | 用途 | 获取方式 |
|------|------|----------|
| OpenCV (≥3.4) | V4L2 摄像头采集 | `sudo apt install libopencv-dev` |
| librga (im2d) | RGA 硬件缩放 | Rockchip [librga](https://github.com/airockchip/librga) |
| rknpu2 (librknnrt) | NPU 推理 | Rockchip [rknpu2](https://github.com/airockchip/rknpu2) |
| libturbojpeg | JPEG 解码（工具库用） | `sudo apt install libturbojpeg0-dev` |
| stb_image | PNG/JPEG 解码 | [stb](https://github.com/nothings/stb) 头文件 |
| dma_heap | DMA-BUF 分配 | 内核驱动（RK 官方 BSP 自带） |

---

## 1. 3rdparty 目录结构 / 3rdparty Layout

`CMakeLists.txt` 默认在项目根目录 `3rdparty/` 下查找，找不到再退回系统路径。推荐布局：

```
3rdparty/
├── librga/                       # librga 库 + 头文件
│   ├── include/                  # RgaApi.h、im2d.h 等
│   └── Linux/aarch64/            # librga.so
├── rknpu2/                       # RKNPU2 SDK
│   ├── include/                  # rknn_api.h
│   └── Linux/aarch64/            # librknnrt.so
├── jpeg_turbo/                   # libjpeg-turbo
│   ├── include/                  # turbojpeg.h
│   └── Linux/aarch64/            # libturbojpeg.so
└── stb_image/                    # 纯头文件库
    ├── stb_image.h
    └── stb_image_write.h
```

CMake 查找路径对照（`CMakeLists.txt`）：

| 库 | 变量 | 头文件 PATHS | 库文件 PATHS |
|----|------|--------------|--------------|
| rga | `RGA_INCLUDE_DIR` / `RGA_LIB` | `3rdparty/librga/include` | `3rdparty/librga/Linux/aarch64` |
| rknnrt | `RKNNRT_LIB` | `3rdparty/rknpu2/include` | `3rdparty/rknpu2/Linux/aarch64` |
| turbojpeg | `TURBOJPEG_LIB` | `3rdparty/jpeg_turbo/include` | `3rdparty/jpeg_turbo/Linux/aarch64` |
| stb_image | （仅 include） | `3rdparty/stb_image` | — |

---

## 2. OpenCV / OpenCV

```bash
sudo apt install libopencv-dev
```

CMake 用标准 `find_package(OpenCV REQUIRED)` 定位，链接到 `${OpenCV_LIBS}`。本项目只用到它的 V4L2 采集（`cv::VideoCapture`、`cv::Mat`），对版本要求宽松（≥3.4 即可）。

---

## 3. librga / librga

- 来源：`https://github.com/airockchip/librga`，取其 `include/` 与 `Linux/aarch64/`。
- 用途：`imresize()` 硬件缩放 + `wrapbuffer_fd()` fd 透传，实现 BGR→RGB 与 640×480→640×640 的零拷贝转换。
- 头文件入口：`rga/RgaApi.h`、`rga/im2d.h`（代码里 `#include "rga/RgaApi.h"`）。

> 若系统里已用 `apt` 或板子自带 librga，CMake 也能从 `/usr/lib`、`/usr/lib/aarch64-linux-gnu` 找到 `librga`，无需手动放 3rdparty。

---

## 4. rknpu2 / rknpu2

- 来源：`https://github.com/airockchip/rknpu2`，取其 `include/` 与 `Linux/aarch64/`。
- 用途：`librknnrt.so` 提供 `rknn_init` / `rknn_run` / `rknn_set_core_mask` / `rknn_inputs_set` 等运行时接口。
- 头文件：`rknn_api.h`（仓库 `include_create/rknn_api.h` 即 SDK 自带头）。

---

## 5. jpeg_turbo 与 stb_image / jpeg_turbo & stb_image

这两个只被官方工具库（`utils/file_utils.c`、`utils/image_utils.c`）用到，主推理链路不直接依赖：

- `libturbojpeg`：`sudo apt install libturbojpeg0-dev`，或把 libjpeg-turbo 的 `include/` + `Linux/aarch64/` 放进 `3rdparty/jpeg_turbo/`。
- `stb_image`：纯头文件，从 `https://github.com/nothings/stb` 复制 `stb_image.h`、`stb_image_write.h` 到 `3rdparty/stb_image/`。

---

## 6. dma_heap / dma_heap

DMA-BUF 由内核 `dma_heap` 子系统提供，程序用到的设备节点是：

```cpp
#define DMA_HEAP_PATH "/dev/dma_heap/system"
```

- **来源**：RK 官方 BSP 内核默认启用 `dma_heap`，无需单独安装。
- **验证**：

```bash
ls -l /dev/dma_heap/
# 预期能看到 system、system-uncached 等节点
```

- **原理**（`include_yolo/dma_alloc.cpp`）：`open("/dev/dma_heap/system")` → `ioctl(DMA_HEAP_IOCTL_ALLOC)` 拿 fd → `mmap` 到用户态拿虚拟地址 → `wrapbuffer_fd` 交给 RGA / NPU 使用。缓冲的 cache 一致性靠 `dma_sync_cpu_to_device` / `dma_sync_device_to_cpu`（`DMA_BUF_IOCTL_SYNC`）维护。

> 若节点缺失（`open /dev/dma_heap/system fail!`），说明内核未开启 dma_heap，需要换用 RK 官方 BSP 内核或启用 `CONFIG_DMABUF_HEAPS`。

---

**回首页**：[Home](Home)
