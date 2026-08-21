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

以仓库 `README.md` 为准：

```bash
cmake -B build && cmake --build build -j
./build/rk3588_npu_multithread_reuse <model.rknn>
```

---

## 页面导航 / Navigation

| 主题 | 位置 |
|---|---|
| 架构与数据流 | `README.md`「架构」 |
| 官方接口复用对照表（官方 vs 自写） | `README.md`「官方接口复用」 |
| 模型来源 | `README.md`「模型」 |
| 内存路径（拷贝 vs 零拷贝） | `README.md`「内存路径」 |

---

## 相关仓库 / Related

- [zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference) — 三核 NPU 检测生产版
- [learn-rk3588](https://github.com/yyyy231209/learn-rk3588) — RK3588 开发教程

---

## 许可 / License

MIT。其中 `rknn_api.h`、`RgaUtils.h`、`dma_alloc.*` 为 Rockchip SDK 版权头（vendored SDK），详见 `README.md` 与 `LICENSE`。
