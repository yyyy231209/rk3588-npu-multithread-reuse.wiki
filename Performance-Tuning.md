# 性能调优 · Wiki

> **Performance Tuning** — core_mask multi-core binding, worker count, FPS observation and how to push it higher.

---

## FPS 是怎么算出来的 / How FPS Is Measured

主循环每成功派发一帧就 `fps_frames++`，每秒结算一次（`thread.cpp`）：

```cpp
fps_frames++;
auto fps_t1 = std::chrono::steady_clock::now();
auto elapsed_ms = std::chrono::duration_cast<std::chrono::milliseconds>(fps_t1 - fps_t0).count();
if (elapsed_ms >= 1000) {
    double fps = fps_frames * 1000.0 / static_cast<double>(elapsed_ms);
    printf("FPS: %.2f\n", fps);
    fps_frames = 0;
    fps_t0 = fps_t1;
}
```

⚠️ 注意：这个 FPS 是**主循环派发帧率**（每找到空闲 worker 就 +1），不是端到端「推理完成」帧率。当 6 个 worker 全忙时，主循环 `yield()` 直接丢帧且不计数，因此 FPS 反映的是整条流水线的**吞吐上限**。

---

## 1. core_mask 多核绑定 / Core Mask Binding

这是本项目最核心的性能开关（`thread.cpp`）：

```cpp
ctxs[i].core_mask = static_cast<rknn_core_mask>(1 << (i % 3));
```

- RK3588 NPU 有 3 个核（`CORE_0/1/2`），`1 << (i % 3)` 把 worker 0,3 → 核0、1,4 → 核1、2,5 → 核2。
- 关键在 `init_yolov8_pose_model()` 里的 `rknn_set_core_mask(ctx, core_mask)`，把每个 worker 的推理钉到指定核。
- 官方 demo 默认单线程跑 `RKNN_NPU_CORE_AUTO`，这里显式轮转绑定后，3 核并行接近 3× 单核吞吐。

**调法**：把 `core_mask` 改成 `RKNN_NPU_CORE_AUTO`（让运行时自行调度）跑一次对比 FPS，验证多核绑定的收益。

---

## 2. worker 数量 / Worker Count

worker 数量由 `NUM_THREADS`（`thread.cpp`）与 `DMA_BUF_NUM`（`include_create/dma_queue.h`）**两处共同决定，必须保持一致**：

```cpp
// thread.cpp
#define NUM_THREADS 6
// include_create/dma_queue.h
#define DMA_BUF_NUM 6
```

- 默认 6 = 3 核 × 每核 2 线程。
- **调大**：例如 9 worker（3 核 × 3 线程）需同时改两处为 9，并确认 NPU 各核支持该并发度；过度订阅可能反而因抢核下降。
- **调小**：低端摄像头或单核场景可降到 3，观察 FPS 是否持平（说明瓶颈不在 NPU）。

> 两处不一致会导致 worker 拿到未分配的 DMA buffer，直接出错，务必同步修改。

---

## 3. 当前实现边界：推理链路有一处 CPU 拷贝 / Current Implementation Boundary

全链路有两处 CPU 拷贝（README 6.4 节已点明推理侧）：采集侧 `cap >> img` 是 OpenCV V4L2 后端的 memcpy（见 [Architecture-Deep-Dive](Architecture-Deep-Dive) 第 4 节），推理侧如下：

```cpp
// include_create/yolov8-pose.cc  inference_yolov8_pose_model()
dst_img.virt_addr = (unsigned char*)malloc(dst_img.size);          // 临时 buffer
convert_image_with_letterbox(img, &dst_img, &letter_box, bg_color); // 一次 CPU 拷贝
inputs[0].buf = dst_img.virt_addr;                                  // 只传 virt_addr，未传 fd
```

`rknn_inputs_set` 只传 `virt_addr` 而非 `fd`，所以 dst DMA 里的数据要经 CPU 拷到 malloc 缓冲再进 NPU。**这是推理侧最直接的优化点**：改用 `inputs[0].pass_through = 0` + `inputs[0].buf` 传 DMA fd（参考 rknn_model_zoo 的零拷贝示例），可消除这次拷贝。

---

## 4. 其它观察与提升点 / Other Levers

| 维度 | 现状 | 可调方向 |
|------|------|----------|
| 采集（`cap >> img`） | OpenCV V4L2 后端 memcpy | 如需消除，改用原生 V4L2 mmap 采集（本仓库用 OpenCV 保持简单） |
| RGA 缩放 | `wrapbuffer_fd` fd 透传（真零拷贝） | 640×480→640×640 拉伸；若模型允许，改 `SRC_H` 保持宽高比可减少形变 |
| letterbox | 对已 640×640 的图 scale≈1、无 padding | 已在 RGA 阶段完成尺寸变换 |
| 全忙丢帧 | `std::this_thread::yield()` | 可加 `usleep` 降 CPU 空转 |
| 后处理 | 官方 NMS+DFL，CPU 侧 | 极端场景可考虑把 NMS 也放 NPU，但不在本仓库范围 |
| 绘制 | 直接画到 dst DMA | 无中间搬运，无需优化 |

---

## 5. 调优建议顺序 / Tuning Checklist

1. 先确认 6 个 worker 全部正常启动（启动时每个 worker 会打印 `model input num: ...`）。
2. 记录默认 `core_mask` 轮转下的稳定 FPS。
3. 临时改 `RKNN_NPU_CORE_AUTO` 对比，确认多核绑定收益。
4. 尝试 3 / 9 worker（同步改 `NUM_THREADS` 与 `DMA_BUF_NUM`），观察 FPS 曲线。
5. 消除 letterbox 的 CPU 拷贝（改零拷贝输入），这是收益最大的单点。

---

**回首页**：[Home](Home)
