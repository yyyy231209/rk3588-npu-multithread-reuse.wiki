# 模型说明 · Wiki

> **Model Guide** — where `yolov8_pose.rknn` comes from (official rknn_model_zoo yolov8-pose), the label file, and how to swap in your own model.

---

## 模型概况 / Model Overview

| 项 | 值 |
|----|----|
| 文件 | `yolov8_pose.rknn`（随仓库附带，约 5 MB） |
| 模型类型 | YOLOv8-pose（人体姿态估计） |
| 检测类别 | 仅 `person` 1 类 |
| 输入 | 640×640 RGB（UINT8，NHWC） |
| 输出 | 3 个检测头 + 1 个关键点头（17 关键点，DFL=16，8400 anchor） |

输入尺寸由 `include_create/dma_queue.h` 的 `DST_W/DST_H` 写死为 640×640，必须与 `.rknn` 的输入一致。

---

## 1. 模型来源 / Model Origin

`yolov8_pose.rknn` 来自 Rockchip 官方 **rknn_model_zoo** 的 `yolov8-pose` 示例：

- 仓库：`https://github.com/airockchip/rknn_model_zoo`
- 该示例自带转换脚本与后处理代码；
- 模型由 YOLOv8-pose 的 ONNX 用 **RKNN-Toolkit2**（`https://github.com/airockchip/rknn-toolkit2`）转换而来。

本仓库把官方的后处理（`include_yolo/postprocess.cc`）与推理封装（`include_create/yolov8-pose.cc`）一并 vendored 进来，只加了 `core_mask` 一行支持多核。

> 随附的 `yolov8_pose.rknn` 仅作演示用途，商用请自行确认授权。

---

## 2. 标签文件 / Label File

后处理通过硬编码路径读取标签：

```cpp
// include_yolo/postprocess.cc
#define LABEL_NALE_TXT_PATH "./model/yolov8_pose_labels_list.txt"
```

文件内容每行一个类别名，当前只有一行：

```
person
```

运行前请确保标签文件相对当前工作目录可达（因此程序要在仓库根目录运行）。

---

## 3. 关键结构 / Key Structures

```cpp
// include_yolo/postprocess.h
#define OBJ_CLASS_NUM 1
#define NMS_THRESH    0.4
#define BOX_THRESH    0.5

typedef struct {
    image_rect_t box;
    float keypoints[17][3];   // x, y, conf
    float prop;
    int cls_id;
} object_detect_result;
```

骨架连接顺序在 `worker.cpp` 里写死（`skeleton[38]`，即 19 条边），对应 COCO 17 关键点。

---

## 4. 换成你自己的模型 / Swap Your Own Model

按 README 第 7 节的步骤，多线程框架不用动，只改模型相关部分：

1. **导出 `.rknn`**：用 RKNN-Toolkit2 把 YOLOv8（detect / pose / seg）或任意 ONNX 转成 `.rknn`，放到仓库根目录。
2. **换模型文件**：`thread.cpp` 里 `ctxs[i].model_path = "./yolov8_pose.rknn"` 改成你的文件名。
3. **换类别**：把 `model/yolov8_pose_labels_list.txt` 换成你的类别名（每行一个）。
4. **换输入尺寸**：改 `include_create/dma_queue.h` 的 `DST_W/DST_H`（必须和 `.rknn` 输入一致）；摄像头侧 `SRC_W/SRC_H` 按需调整。
5. **换类别数**：改 `include_yolo/postprocess.h` 的 `OBJ_CLASS_NUM`。
6. **非 pose 模型**：后处理输出结构不同，参考 rknn_model_zoo 对应模型的 `postprocess`，替换 `include_yolo/postprocess.cc`。

---

## 5. 输入尺寸不匹配的典型症状 / Size Mismatch Symptoms

- `rknn_inputs_set` 返回错误或推理结果乱码；
- 框/关键点坐标整体偏移或比例失真；
- 控制台 `dump_tensor_attr` 打印的 `dims` 与 640×640 不符。

对照方法：看 `init_yolov8_pose_model()` 启动时打印的 `model input height=/width=`，确保与 `DST_H/DST_W` 一致。

---

**回首页**：[Home](Home)
