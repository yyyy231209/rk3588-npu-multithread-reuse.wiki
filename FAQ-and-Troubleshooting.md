# 常见问题 · Wiki

> **FAQ & Troubleshooting** — 3rdparty not found, camera permission, low FPS, and model size mismatch.

---

## 1. 3rdparty 找不到 / 3rdparty Not Found

**现象**：`cmake ..` 阶段报 `FATAL_ERROR`：

```
Cannot find RGA headers (RgaApi.h).
Cannot find librga.
Cannot find librknnrt.
Cannot find libturbojpeg.
```

**原因**：`CMakeLists.txt` 在 `3rdparty/` 与系统路径里都找不到对应库。

**排查**：

1. 确认目录结构严格一致（见 [Software-Setup](Software-Setup)）：

   ```
   3rdparty/librga/include/        # RgaApi.h
   3rdparty/librga/Linux/aarch64/  # librga.so
   3rdparty/rknpu2/include/        # rknn_api.h
   3rdparty/rknpu2/Linux/aarch64/  # librknnrt.so
   3rdparty/jpeg_turbo/include/    # turbojpeg.h
   3rdparty/jpeg_turbo/Linux/aarch64/  # libturbojpeg.so
   3rdparty/stb_image/             # stb_image.h
   ```

2. 或改用系统包：`sudo apt install librga2 librknnrt libturbojpeg0-dev`（板子源支持时），CMake 会自动退回 `/usr/lib`、`/usr/lib/aarch64-linux-gnu`。

3. 若 `stb_image` 头缺失，从 [stb](https://github.com/nothings/stb) 复制 `stb_image.h`、`stb_image_write.h` 放入目录。

---

## 2. 摄像头打不开 / Camera Won't Open

**现象**：启动打印 `无法打开摄像头: /dev/video21`。

**排查**：

```bash
ls -l /dev/video*            # 确认节点是否存在
sudo ./build/npu_pose_demo   # 尝试 root 权限
```

- 程序写死 `/dev/video21`（`thread.cpp` 两处 `cap.open`），节点不同就改成实际节点。
- 确认用户对 `/dev/video*` 有读写权限，或直接 `sudo` 运行。
- 确认摄像头分辨率支持 640×480（`cap.set(cv::CAP_PROP_FRAME_WIDTH/HEIGHT)`），不支持时改 `SRC_W/SRC_H`。

---

## 3. FPS 很低 / Low FPS

**现象**：`FPS:` 明显低于预期（例如只有个位数）。

**排查顺序**：

1. **worker 是否都起来**：启动时应有 6 次 `model input num: 1, output num: ...`，缺 worker 说明线程没建全。
2. **dma_heap 是否可用**：`ls -l /dev/dma_heap/system`；缺失时 `dma_buf_alloc` 直接失败（打印 `open /dev/dma_heap/system fail!`），程序无法正常采集，没有软降级路径。
3. **core_mask 是否生效**：确认 `rknn_set_core_mask` 未报错，多核没绑上会退化到单核调度。
4. **是否被推理拷贝拖累**：推理前的 letterbox CPU 拷贝是当前实现边界（见 [Performance-Tuning](Performance-Tuning) 第 3 节）。
5. **worker 是否全忙丢帧**：FPS 是派发帧率，全忙时主循环丢帧，可适当增加 worker（同步改 `NUM_THREADS` 与 `DMA_BUF_NUM`）。

---

## 4. 模型尺寸不符 / Model Size Mismatch

**现象**：`rknn_inputs_set fail!` 或推理结果框/关键点整体错位。

**排查**：

1. 看启动日志 `model input height=..., width=..., channel=...`（`init_yolov8_pose_model` 打印）。
2. 与 `include_create/dma_queue.h` 的 `DST_H/DST_W` 对比，必须与 `.rknn` 输入一致（默认 640×640）。
3. 换模型后若类别数变了，同步改 `include_yolo/postprocess.h` 的 `OBJ_CLASS_NUM` 与 `model/yolov8_pose_labels_list.txt`。

---

## 5. 其它 / Miscellaneous

- **启动即退出**：确认在**仓库根目录**运行——模型路径 `./yolov8_pose.rknn` 与标签路径 `./model/yolov8_pose_labels_list.txt` 都是相对路径。
- **`open /dev/dma_heap/system fail!`**：内核未启用 dma_heap，需用 RK 官方 BSP 内核或开启 `CONFIG_DMABUF_HEAPS`。
- **退出方式**：直接 `Ctrl-C` 终止进程（线程与 DMA 内存由内核回收）；代码里的 `q`/`Esc` 按键检测只在所有 worker 忙、主循环轮询按键时才会执行。

---

**回首页**：[Home](Home)
