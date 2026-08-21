# RK3588 多线程 NPU 复用

这个示例回答一个具体问题：Rockchip 的 YOLOv8-pose 示例已经能跑，怎样在不重写检测与后处理的前提下，让 RK3588 的三个 NPU 核同时处理摄像头帧？仓库保留官方 `rknn_api.h`、模型和后处理，只在外层增加线程调度与 DMA 缓冲池。

先看一帧图像经过哪些环节：

```
摄像头(640×480 BGR) → RGA 硬件缩放(640×640 RGB) → NPU 推理(YOLOv8-pose)
                                                          ↓
                                           官方后处理(关键点+NMS) → 输出
```

6 个 worker 线程通过 `core_mask 1<<(i%3)` 轮转绑定 NPU 3 核（每核 2 线程），`DMAFrameQueue` 管理 6 块 DMA-BUF 轮转。采集与推理各有一次 CPU 拷贝（详见[架构详解](Architecture-Deep-Dive)「内存路径：两处 CPU 拷贝」一节）。

## 快速开始

构建与运行以仓库 `README.md` 为准，最简流程：

```bash
cd <仓库根目录>
mkdir build && cd build
cmake .. && make -j6
cd ..
sudo ./build/npu_pose_demo
```

产物是 `build/npu_pose_demo`（`CMakeLists.txt` 中 `add_executable(npu_pose_demo ...)`）。模型路径在 `thread.cpp` 中写死为 `./yolov8_pose.rknn`，必须在仓库根目录运行。

## 页面导航

- [快速开始](Quick-Start)：依赖、构建、运行、摄像头节点配置
- [架构详解](Architecture-Deep-Dive)：6 worker × 3 核、DMA 池、内存路径（两处 CPU 拷贝）
- [模型说明](Model-Guide)：模型来源、标签文件、换模型步骤
- [性能调优](Performance-Tuning)：core_mask、worker 数量、优化方向
- [软件环境](Software-Setup)：3rdparty 目录、OpenCV、dma_heap
- [常见问题](FAQ-and-Troubleshooting)：编译、摄像头、FPS、模型尺寸

官方代码与自写代码的完整对照见[架构详解](Architecture-Deep-Dive)与仓库 `README.md` 第 3 节。

## 许可

MIT。其中 `rknn_api.h`、`RgaUtils.h`、`dma_alloc.*` 为 Rockchip SDK 版权头（vendored SDK），详见 `README.md` 与 `LICENSE`。
