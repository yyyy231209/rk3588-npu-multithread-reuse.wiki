# RK3588 多线程 NPU 复用 · Wiki

> **Multi-thread NPU Inference Reusing Official rknn_api + YOLOv8-pose**
> 教你把官方 Rockchip 接口「拿来就用」：多线程 NPU 推理 + 三核 `rknn_set_core_mask` + RGA 硬件缩放 + DMA-BUF。

---

## 这是什么 / What This Is

一个面向「想复用官方接口做自己项目」的入门示例：**不自己造轮子**，直接复用 Rockchip 官方 `rknn_api.h` 与官方 YOLOv8-pose 模型，搭一个多线程 NPU 人体姿态推理框架。

核心数据流：

```
摄像头(640×480 BGR) → RGA 硬件缩放(640×640 RGB) → NPU 推理(YOLOv8-pose)
                                                          ↓
                                           官方后处理(关键点+NMS) → 输出
```

6 个 worker 线程 + `core_mask 1<<(i%3)` 轮转绑定 NPU 3 核（每核 2 线程），`DMAFrameQueue` 6 块 DMA-BUF 轮转。

---

## 快速开始 / Quick Start

构建与运行以仓库 `README.md` 为准，最简流程：

```bash
cd <仓库根目录>
mkdir build && cd build
cmake .. && make -j6
cd ..
sudo ./build/npu_pose_demo
```

产物是 `build/npu_pose_demo`（`CMakeLists.txt` 中 `add_executable(npu_pose_demo ...)`），模型路径在 `thread.cpp` 中写死为 `./yolov8_pose.rknn`，因此必须在仓库根目录运行。

---

## 页面导航 / Navigation

| 主题 | 页面 |
|---|---|
| 快速开始（依赖/构建/运行/摄像头节点） | [Quick-Start](Quick-Start) |
| 架构与数据流（6 worker × 3 核 / DMA 池 / 内存路径） | [Architecture-Deep-Dive](Architecture-Deep-Dive) |
| 模型说明（来源 / 标签 / 换模型） | [Model-Guide](Model-Guide) |
| 性能调优（core_mask / worker 数 / 优化方向） | [Performance-Tuning](Performance-Tuning) |
| 软件环境（3rdparty / OpenCV / dma_heap） | [Software-Setup](Software-Setup) |
| 常见问题（编译 / 摄像头 / FPS / 模型尺寸） | [FAQ-and-Troubleshooting](FAQ-and-Troubleshooting) |

> 官方代码 vs 自写代码的完整对照表见 [Architecture-Deep-Dive](Architecture-Deep-Dive) 与仓库 `README.md` 第 3 节。

---

## 许可 / License

MIT。其中 `rknn_api.h`、`RgaUtils.h`、`dma_alloc.*` 为 Rockchip SDK 版权头（vendored SDK），详见 `README.md` 与 `LICENSE`。
