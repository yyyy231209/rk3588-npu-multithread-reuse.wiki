# 快速开始

第一次运行时，先把 `3rdparty/` 放到 CMake 能找到的位置，再编译 `npu_pose_demo`。程序能打开摄像头后，终端会按秒输出派发帧率。后面的步骤按这个顺序展开。

## 前置条件

- 硬件：RK3588 开发板（或任意带 RKNPU2 的 RK 平台）+ USB 摄像头。
- 系统：Linux（aarch64），内核支持 `dma_heap`（RK 官方 BSP 默认支持）。
- 工具链：`cmake`（≥3.10）、`g++`（C++17）、`make`。

## 1. 准备 3rdparty

项目默认在根目录 `3rdparty/` 下查找三套 Rockchip SDK 与两套图像库，找不到时退回 `/usr/include`、`/usr/lib` 等系统路径。推荐目录结构：

```
3rdparty/
├── librga/        # RGA 硬件缩放：include/ + Linux/aarch64/
├── rknpu2/        # NPU 推理：include/ + Linux/aarch64/
├── jpeg_turbo/    # JPEG 解码：include/ + Linux/aarch64/
└── stb_image/     # stb_image.h + stb_image_write.h
```

CMake 查找的关键路径（`CMakeLists.txt`）：

| 依赖 | 头文件查找路径 | 库文件查找路径 |
|------|----------------|----------------|
| librga | `3rdparty/librga/include` | `3rdparty/librga/Linux/aarch64` |
| rknpu2 | `3rdparty/rknpu2/include` | `3rdparty/rknpu2/Linux/aarch64` |
| jpeg_turbo | `3rdparty/jpeg_turbo/include` | `3rdparty/jpeg_turbo/Linux/aarch64` |

完整获取方式见[软件环境](Software-Setup)。

## 2. 构建

```bash
cd rk3588-npu-multithread-reuse
mkdir build && cd build
cmake .. && make -j6
```

产物为可执行文件 `build/npu_pose_demo`（`CMakeLists.txt` 中 `add_executable(npu_pose_demo ...)`）。

> 若提示 `Cannot find librga` / `Cannot find librknnrt` / `Cannot find libturbojpeg`，
> 说明 3rdparty 目录结构或系统路径不对，参见[常见问题](FAQ-and-Troubleshooting)。

## 3. 运行

模型路径是相对路径（`./yolov8_pose.rknn`），因此必须在仓库根目录运行：

```bash
cd ..                              # 回到仓库根目录
sudo ./build/npu_pose_demo
```

运行后终端每秒打印一次：

```
FPS: 28.35
FPS: 29.12
```

- headless 模式：无 GUI 窗口，纯终端 FPS 输出。
- 退出：`Ctrl-C` 终止进程。

## 4. 摄像头节点配置

程序写死了摄像头设备 `/dev/video21`（`thread.cpp`）：

```cpp
cv::VideoCapture cap;
cap.open("/dev/video21", cv::CAP_V4L2);
if (!cap.isOpened()) {
    cap.open("/dev/video21");
}
```

采集分辨率由 `include_create/dma_queue.h` 的宏决定：

```cpp
#define SRC_W 640
#define SRC_H 480
```

摄像头不是 `/dev/video21` 时：

1. `ls -l /dev/video*` 找到你的 USB 摄像头节点；
2. 改 `thread.cpp` 里两处 `cap.open("/dev/video21", ...)` 为实际节点；
3. 确认当前用户对 `/dev/video*` 有读写权限（或直接 `sudo` 运行）。

## 5. 验证清单

- [ ] `3rdparty/` 四个子目录齐全，`cmake ..` 无 `FATAL_ERROR`。
- [ ] `make -j6` 产出 `build/npu_pose_demo`。
- [ ] 在仓库根目录执行，终端每秒出现一行 `FPS:`。
- [ ] `dmesg | grep -i dma_heap` 或 `ls /dev/dma_heap/` 能看到 `system` 节点。
- [ ] 摄像头节点 `ls -l /dev/video21` 存在且有权限。

返回[首页](Home)。
