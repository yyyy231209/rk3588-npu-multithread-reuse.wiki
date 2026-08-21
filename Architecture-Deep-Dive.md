# 架构详解 · Wiki

> **Architecture Deep-Dive** — 6 workers × 3 NPU cores with `core_mask` round-robin, DMA buffer pool rotation, and the full pipeline (capture → RGA resize → NPU inference → post-process → draw).

---

## 总体思想 / Design Philosophy

这个仓库**不自己写 YOLO 检测框架**，而是复用官方三件套：

- 官方 `rknn_api.h`（RKNN Runtime API）；
- 官方 `yolov8_pose.rknn` 模型（来自 `rknn_model_zoo`）；
- 官方后处理（`include_yolo/postprocess.cc`：NMS + 17 关键点解码）。

你自己只写**多线程调度**：`thread.cpp`（主线程）+ `worker.cpp`（worker）+ `dma_queue.cpp`（DMA 池）。

| 环节 | 用谁 | 文件 | 是否自写 |
|------|------|------|----------|
| NPU 初始化/查询/推理 | 官方 | `rknn_api.h` + `yolov8-pose.cc` | ❌ |
| 后处理（解码/NMS/关键点） | 官方 | `include_yolo/postprocess.cc` | ❌ |
| 缩放/letterbox | 官方 | `utils/image_utils.c` | ❌ |
| 画框/画骨架 | 官方 | `utils/image_drawing.c` | ❌ |
| DMA-BUF 分配 | 官方 | `include_yolo/dma_alloc.cpp` | ❌ |
| **多线程调度（6×3 核）** | **你** | `thread.cpp` + `worker.cpp` | ✅ |
| **多核绑定（core_mask）** | **你** | `thread.cpp` + `yolov8-pose.cc` | ✅ |
| **缓冲池轮转** | **你** | `dma_queue.cpp` | ✅ |

---

## 1. 多核绑定：6 worker × 3 NPU 核 / Core Binding

RK3588 的 NPU 有 3 个核心（`CORE_0/1/2`）。主线程创建 6 个 worker，用一行代码做**轮转绑定**：

```cpp
#define NUM_THREADS 6
ctxs[i].core_mask = static_cast<rknn_core_mask>(1 << (i % 3));
```

| 线程 ID | `1 << (i % 3)` | 绑定核心 |
|---------|----------------|----------|
| 0 | 1 | NPU CORE_0 |
| 1 | 2 | NPU CORE_1 |
| 2 | 4 | NPU CORE_2 |
| 3 | 1 | NPU CORE_0 |
| 4 | 2 | NPU CORE_1 |
| 5 | 4 | NPU CORE_2 |

`core_mask` 一路传到官方推理初始化，在 `init_yolov8_pose_model()` 里对官方 demo **只加一行**：

```cpp
ret = rknn_set_core_mask(ctx, core_mask);   // 把本 worker 的推理钉到指定 NPU 核
```

于是 6 个 worker 各占一个核位（每核 2 线程），充分利用 NPU 多核并发。

---

## 2. DMA 缓冲池轮转 / DMA Buffer Pool Rotation

`DMAFrameQueue`（`include_create/dma_queue.h`）在初始化时从 `/dev/dma_heap/system` 分配 6 组 src/dst buffer：

```cpp
#define DMA_HEAP_PATH "/dev/dma_heap/system"
#define DMA_BUF_NUM 6
#define SRC_W 640
#define SRC_H 480          // 摄像头 BGR
#define DST_W 640
#define DST_H 640          // 模型输入 RGB
```

```cpp
// dma_queue.cpp init()
dma_buf_alloc(DMA_HEAP_PATH, sizeof(DMABuffersrc), &src_fd[i], &src_virt[i]);
dma_buf_alloc(DMA_HEAP_PATH, sizeof(DMABufferdst), &dst_fd[i], &dst_virt[i]);
src_rga[i] = wrapbuffer_fd(src_fd[i], SRC_W, SRC_H, RK_FORMAT_BGR_888, ...);
dst_rga[i] = wrapbuffer_fd(dst_fd[i], DST_W, DST_H, RK_FORMAT_RGB_888, ...);
img_src_cpu[i] = cv::Mat(SRC_H, SRC_W, CV_8UC3, src_virt[i]);   // 绑定 DMA 内存
```

- 每个 worker 独占一组 `src_rga[i]` / `dst_rga[i]`，互不争抢。
- `cv::Mat` 绑定 `src_virt[i]` 虚拟地址后，`cap >> img` 由 OpenCV V4L2 后端把采集帧从内部 mmap 缓冲 **memcpy 写入**这块内存（一次 CPU 拷贝，不是驱动级零拷贝）；真正的零拷贝从 RGA `wrapbuffer_fd()` fd 透传才开始。
- 除 6 组外，还额外分配 1 块 `red_fd/red_buf`（结果池），`get_frame()` 用 RGA `imcopy` 把完成帧按 `frame_id` 顺序拷出。

**轮转机制**：主线程轮询 `ctx.idle`，谁空闲就把下一帧交给谁；worker 处理完置 `idle=true` 交还调度权。帧在被 worker 占用期间，其专属 buffer 不会被复用，天然无锁、无竞争。

---

## 3. 数据流 / Data Flow

```
V4L2 摄像头 (/dev/video21, 640×480 BGR)
        │  cap >> idle_ctx->img   OpenCV 拷贝写入 src DMA
        ▼
RGA 硬件 imresize (BGR→RGB, 640×480→640×640, fd 透传)
        │
        ▼
NPU rknn_run (worker 按 core_mask 钉核)
        │
        ▼
官方后处理 post_process (NMS + 17 关键点解码)
        │
        ▼
官方绘图 draw_rectangle/draw_line/draw_circle → 直接画到 dst DMA buffer
```

**主线程**（`thread.cpp`）每轮：

```cpp
frame_id++;
for (auto& ctx : ctxs) {
    if (ctx.idle.load()) {
        idle_ctx = &ctx;
        idle_ctx->idle.store(false);   // 立即锁定，防重选
        break;
    }
}
if (idle_ctx == nullptr) { std::this_thread::yield(); continue; }  // 全忙则丢帧
cap >> idle_ctx->img;                  // OpenCV 采集（memcpy 进 DMA 内存）
idle_ctx->cv.notify_one();             // 唤醒 worker
```

**worker**（`worker.cpp`）每轮：

```cpp
ctx.cv.wait(lk, [&ctx]{ return ctx.wakeup || ctx.stop; });
dma_sync_cpu_to_device(ctx.src_rga.fd);
imresize(ctx.src_rga, ctx.dst_rga);                       // RGA 硬件缩放（零拷贝）
inference_yolov8_pose_model(&ctx.rknn_app_ctx, &src_image, &od_results);
for (...) { draw_rectangle(...); draw_line(...); draw_circle(...); }
ctx.idle.store(true);                                     // 交还调度权
```

---

## 4. 内存路径：CPU 拷贝发生在哪里 / Memory Path

| 阶段 | 机制 | CPU 是否搬运 |
|------|------|--------------|
| 摄像头 → src DMA | `cap >> img`：OpenCV V4L2 后端 memcpy | **1 次拷贝** |
| src → RGA | `wrapbuffer_fd()` 透传 fd | 零 |
| RGA → dst DMA | RGA2 DMA 引擎直传 | 零 |
| dst → NPU 输入 | `rknn_inputs_set` 只传 `virt_addr`（未传 `fd`） | **1 次拷贝** |

⚠️ **当前实现边界**：全链路共有两处 CPU 拷贝。① 采集——`cap >> img` 经 OpenCV V4L2 后端 memcpy 进 DMA 内存（OpenCV 内部机制，非驱动级零拷贝）；② 推理——`inference_yolov8_pose_model()` 内部 `malloc` 一块临时 buffer，经 `convert_image_with_letterbox()`（letterbox，`bg_color=114`）拷贝一次后，由 RKNN 运行时搬进 NPU。其余环节（RGA `wrapbuffer_fd` fd 透传、DMA 池轮转）为零拷贝。优化方向见 [Performance-Tuning](Performance-Tuning)。

---

## 5. 文件模块映射 / Module Map

| 流程节点 | 文件 | 关键代码 |
|---------|------|---------|
| 主调度循环 | `thread.cpp` | `main()` 的 idle 轮询 + `frame_id++` |
| 多核绑定 | `thread.cpp` | `ctxs[i].core_mask = 1 << (i % 3)` |
| DMA 池初始化 | `include_create/dma_queue.cpp` | `DMAFrameQueue::init()` |
| RGA 硬件缩放 | `include_create/worker.cpp` | `imresize(ctx.src_rga, ctx.dst_rga)` |
| NPU 钉核 | `include_create/yolov8-pose.cc` | `rknn_set_core_mask(ctx, core_mask)` |
| letterbox 拷贝 | `include_create/yolov8-pose.cc` | `convert_image_with_letterbox(...)` |
| 后处理 + 绘制 | `include_create/worker.cpp` | `draw_rectangle/draw_line` |
| 结果回收 | `include_create/dma_queue.cpp` | `get_frame()` |

---

**回首页**：[Home](Home)
