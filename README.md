CODrone 无人机航拍图像地面目标检测数据集 如何使用YOLOV8训练无人机地面车辆行人船舶检测数据集 训练好的权重推理识别检测红绿灯 交通标志行人卡车船舶及摩托车
@[toc]
以下文字及代码仅供参考学习使用。

**无人机地面路面目标检测数据集**
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ce43f15be7d54b9facee7f39966b3d22.png)
**数据集文字描述：**

无人机目标检测数据集，捕获自五个城市的真实无人机飞行，涵盖了各种城市和工业环境，包括港口和码头。
[1]包含了10004张高分辨率图像，按照5-2-3进行划分。
[2]包含定向边界框和水平边界框两种标注类型，包含12种标注类型（具体可以看图片）。
[3]标注格式为YOLO，拿到数据集后可以直接训练。(水平标注额外提供了VOC格式标注)
CODrone涵盖了12类典型城市与交通场景目标，包括：

车辆类：car（小车）、truck（卡车）、bus（公交车）
交通设施类：traffic-light（红绿灯）、traffic-sign（交通标志）、bridge（行人天桥）
行人类与轻型交通工具：people（行人）、bicycle（自行车）、motor（摩托车）、tricycle（三轮车）
船只类：boat（小船）、ship（船舶）

**数据集表格描述：**
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e1c0e3282fa4407a969d355c6ad1d989.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e3e9345122414dfbaafa156daeb67012.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/679641501cd8400c87b868e9145fe2cf.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2f80acca6e1b4c789be5e4a957861c7a.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/98b597aa9d5643a89305c7fdb721e218.png)


---

### 📊 一、数据集基本信息表

| 项目 | 详细信息 |
|------|----------|
| **数据集名称** | CODrone（City-Oriented Drone Detection Dataset） |
| **数据类型** | 无人机航拍图像（Aerial Imagery） |
| **标注格式** | YOLO 格式（`.txt` 标签文件 + `.jpg` 图像） |
| **图像总数** | 10,004 张（5002 + 2000 + 3002） |
| **划分比例** | - 训练集：5,002 张<br>- 验证集：2,000 张<br>- 测试集：3,002 张 |
| **图像分辨率** | 高分辨率（常见为 1920×1080 或更高） |
| **标注方式** | **定向边界框（Rotated Bounding Box）** 支持旋转角度 |
| **总标注实例数** | 超过 590,000 个 |
| **适用任务** | 定向目标检测（Rotated Object Detection）、城市环境感知、无人机智能巡检 |

> ✅ 特点：真实场景、多光照条件（白天/低光/夜间）、多视角飞行高度与相机角度。

---

### 🏷️ 二、类别标签说明表（共12类）

| 类别 ID | 类别名称（英文） | 中文含义 | 典型场景 |
|--------|------------------|-----------|------------|
| 0 | `car` | 汽车 | 城市道路、停车场 |
| 1 | `truck` | 卡车 | 工业区、港口货运 |
| 2 | `traffic-sign` | 交通标志 | 道路交叉口、主干道 |
| 3 | `people` | 人 | 行人聚集区、码头作业区 |
| 4 | `motor` | 摩托车 | 道路行驶中 |
| 5 | `bicycle` | 自行车 | 非机动车道、公园 |
| 6 | `traffic-light` | 交通灯 | 信号控制路口 |
| 7 | `tricycle` | 三轮车 | 城市物流、乡村运输 |
| 8 | `bridge` | 桥梁 | 跨江跨河设施 |
| 9 | `bus` | 公交车 | 公共交通线路 |
| 10 | `boat` | 船只 | 港口、河道、湖泊 |
| 11 | `ship` | 船舶 | 大型货轮、集装箱船 |

> ⚠️ 注：原始有13类，处理后合并或删除1类，最终保留12类。

---

### 📁 三、数据目录结构博主建议

```bash
CODrone_dataset/
├── data.yaml                    # YOLO配置文件
├── images/
│   ├── train/                   # 5002张训练图像
│   ├── val/                     # 2000张验证图像
│   └── test/                    # 3002张测试图像
└── labels/
    ├── train/                   # 对应YOLO标签文件 (*.txt)
    ├── val/
    └── test/
```

---

### 📄 四、`data.yaml` 配置文件内容

```yaml
# data.yaml
train: ./images/train
val: ./images/ val
test: ./images/test

nc: 12
names: ['car', 'truck', 'traffic-sign', 'people', 'motor',
        'bicycle', 'traffic-light', 'tricycle', 'bridge',
        'bus', 'boat', 'ship']
```

> ✅ 使用方法：
> ```bash
> yolo detect train data=data.yaml model=yolov8n.pt epochs=100 imgsz=640
> ```

---

### 🔍 五、数据采集与增强特性表

| 特性 | 描述 |
|------|------|
| **城市来源** | 5个不同城市的真实飞行数据 |
| **光照条件** | 正常光线、低光、夜间三种照明环境 |
| **飞行高度** | 三种不同高度（如 50m、100m、150m） |
| **相机角度** | 两种常用俯视角度（如 45° 和 90°） |
| **视角组合** | 6 种不同的拍摄配置（3 高度 × 2 角度） |
| **数据增强** | 内置多种增强策略（可选）：<br>• HSV调整<br>• 旋转/缩放<br>• 翻转<br>• Mosaic混合 |

> ✅ 提升模型在复杂真实场景下的泛化能力。

---

### 📈 六、推荐训练参数（YOLOv8）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| `model` | `yolov8m.pt` | 平衡精度与速度 |
| `epochs` | 100 | 数据量大，需充分训练 |
| `batch_size` | 32 | 显存充足时使用 |
| `imgsz` | 640 | 输入尺寸统一 |
| `device` | 0（GPU） | 加速训练 |
| `optimizer` | AdamW | 更稳定收敛 |
| `lr0` | 0.001 | 初始学习率 |
| `patience` | 30 | 早停机制 |
| `save_period` | 10 | 每10轮保存一次模型 |

---

### 🚀 七、应用场景与价值

| 应用方向 | 实现功能 |
|---------|----------|
| **智慧城市管理** | 自动识别车辆、行人、交通设施状态 |
| **港口监控** | 检测船只、货车、集装箱分布 |
| **应急救援** | 快速定位人员位置（如灾后搜救） |
| **交通流量分析** | 统计道路车辆密度与类型 |
| **无人机自动巡检** | 实现自动驾驶路径规划与障碍物规避 |
| **军事侦察** | 远程目标识别与跟踪 |

---

以下是针对 **CODrone 无人机航拍目标检测数据集**（YOLO格式，12类，训练/验证/测试集已划分）的 **完整 YOLOv8 训练与推理代码体系**，包含：

- ✅ 数据准备
- ✅ `data.yaml` 配置
- ✅ 完整训练脚本
- ✅ 模型评估
- ✅ 实时检测与视频分析
- ✅ 可视化结果保存

---

## 📁 一、项目结构建议

```
codrone_uav_detection/
├── data/
│   ├── images/
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   └── labels/
│       ├── train/
│       ├── val/
│       └── test/
├── data.yaml                  # YOLO配置文件
├── train.py                   # 主训练脚本
├── evaluate.py                # 模型评估
├── detect.py                  # 推理与可视化
└── runs/
    └── detect/                # 自动输出训练日志和模型
```

---

## 📄 二、`data.yaml` 配置文件

```yaml
# data.yaml
train: ./data/images/train
val: ./data/images/val
test: ./data/images/test

nc: 12
names: ['car', 'truck', 'traffic-sign', 'people', 'motor',
        'bicycle', 'traffic-light', 'tricycle', 'bridge',
        'bus', 'boat', 'ship']
```

> ⚠️ 确保路径正确。如果运行脚本在根目录下，则使用相对路径即可。

---

## 🚀 三、YOLOv8 完整训练代码：`train.py`

```python
# train.py
from ultralytics import YOLO
import torch
import os
from datetime import datetime

# ========================
# 参数设置
# ========================
MODEL_NAME = "yolov8m.pt"              # 推荐 m 版本，精度与速度平衡
DATA_CONFIG = "data.yaml"
PROJECT_NAME = "runs/codrone_uav"
EXPERIMENT_NAME = f"exp_{datetime.now().strftime('%Y%m%d_%H%M%S')}"
EPOCHS = 100                          # 已知性能良好，100轮足够收敛
BATCH_SIZE = 32                       # 根据GPU显存调整（≥16为佳）
IMG_SIZE = 640                        # 输入尺寸统一为640x640
DEVICE = 0 if torch.cuda.is_available() else 'cpu'  # 使用GPU加速

# ========================
# 检查环境
# ========================
print("🚁 开始训练 CODrone 无人机航拍目标检测模型...")
print(f"🔧 使用预训练模型: {MODEL_NAME}")
print(f"📊 数据集配置: {DATA_CONFIG}")
print(f"🎯 图像尺寸: {IMG_SIZE}, Batch Size: {BATCH_SIZE}, Epochs: {EPOCHS}")
print(f"📍 运行设备: {'GPU' if DEVICE != 'cpu' else 'CPU'}")

# 加载模型
model = YOLO(MODEL_NAME)

# ========================
# 开始训练
# ========================
results = model.train(
    data=DATA_CONFIG,
    epochs=EPOCHS,
    batch=BATCH_SIZE,
    imgsz=IMG_SIZE,
    device=DEVICE,
    project=PROJECT_NAME,
    name=EXPERIMENT_NAME,
    save=True,
    save_period=10,                    # 每10轮保存一次
    exist_ok=False,

    # 数据增强（适合航拍场景）
    hsv_h=0.015,                       # 色调扰动
    hsv_s=0.7,                         # 饱和度增强
    hsv_v=0.5,                         # 明度变化（应对夜间图像）
    degrees=10.0,                      # 小角度旋转
    translate=0.2,
    scale=0.5,
    shear=2.0,
    flipud=0.0,                        # 上下翻转无意义（航拍）
    fliplr=0.5,                        # 左右翻转有效
    mosaic=1.0,                        # Mosaic增强提升小目标检测
    mixup=0.1,                         # MixUp增强鲁棒性

    # 优化器设置
    optimizer='AdamW',
    lr0=0.001,                         # 初始学习率
    lrf=0.1,                           # 最终学习率为 lr0 * lrf
    momentum=0.937,
    weight_decay=0.0005,

    # 提前停止机制
    patience=30,                       # 若30轮无提升则停止

    # 其他参数
    seed=42,
    workers=8,                         # 数据加载线程数
    close_mosaic=20,                   # 前20轮启用Mosaic，后期关闭稳定收敛
    val=True,                          # 每轮验证
    verbose=True                       # 显示详细日志
)

print("✅ 训练完成！")
print(f"📈 日志和模型保存在: {os.path.join(PROJECT_NAME, EXPERIMENT_NAME)}")
print(f"📁 最佳模型路径: {os.path.join(PROJECT_NAME, EXPERIMENT_NAME)}/weights/best.pt")
print(f"💾 最终模型路径: {os.path.join(PROJECT_NAME, EXPERIMENT_NAME)}/weights/last.pt")
```

---

## 📊 四、模型评估代码：`evaluate.py`

```python
# evaluate.py
from ultralytics import YOLO

# 加载最佳模型
model = YOLO("runs/codrone_uav/exp_*/weights/best.pt")  # 自动匹配最新实验

# 在测试集上评估
metrics = model.val(
    data="data.yaml",
    split="test",               # 使用独立测试集
    plots=True,                 # 生成 PR 曲线、混淆矩阵、特征图等
    save_json=True,             # 输出 COCO 格式 results.json（用于官方评测）
    batch=16,
    imgsz=640,
    device=0 if torch.cuda.is_available() else 'cpu'
)

# 打印关键指标
print("🔍 模型评估结果:")
print(f"mAP@0.5:      {metrics.box.map:.4f}")       # 应 > 0.75
print(f"mAP@0.5:0.95: {metrics.box.map50:.4f}")
print(f"Precision:    {metrics.box.p:.4f}")
print(f"Recall:       {metrics.box.r:.4f}")
print(f"F1-Score:     {metrics.box.f1.mean():.4f}")

# 可选：绘制部分样例
for i in range(3):
    metrics.plot(confusion_matrix=True)
```

---

## 🔍 五、推理与检测代码：`detect.py`

```python
# detect.py
from ultralytics import YOLO
import cv2
import numpy as np

# 加载训练好的模型
model = YOLO("runs/codrone_uav/exp_*/weights/best.pt")
names = model.names  # 获取类别名列表

# 颜色映射（每类不同颜色）
colors = [
    (0, 255, 0), (255, 0, 0), (0, 0, 255), (255, 255, 0),
    (0, 255, 255), (255, 0, 255), (128, 64, 255), (64, 128, 255),
    (64, 255, 128), (128, 255, 64), (255, 128, 64), (64, 64, 128)
]
cls_colors = {name: colors[i] for i, name in enumerate(names)}

def draw_boxes(frame, results):
    """绘制检测框和标签"""
    for r in results:
        boxes = r.boxes
        for box in boxes:
            xyxy = box.xyxy[0].cpu().numpy().astype(int)
            cls_id = int(box.cls[0])
            conf = float(box.conf[0])
            cls_name = names[cls_id]
            color = cls_colors[cls_name]

            # 绘制边界框
            cv2.rectangle(frame, (xyxy[0], xyxy[1]), (xyxy[2], xyxy[3]), color, 2)

            # 添加标签
            label = f"{cls_name}: {conf:.2f}"
            cv2.putText(frame, label, (xyxy[0], xyxy[1] - 10),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.6, color, 2)
    return frame

def live_detection(source=0):
    """实时摄像头检测（可用于无人机FPV流）"""
    cap = cv2.VideoCapture(source)
    assert cap.isOpened(), "❌ 无法打开视频源"

    while True:
        ret, frame = cap.read()
        if not ret:
            break

        # 推理
        results = model(frame, conf=0.4, iou=0.5)

        # 绘图
        annotated_frame = draw_boxes(frame.copy(), results)

        # 显示帧率
        fps = cap.get(cv2.CAP_PROP_FPS)
        cv2.putText(annotated_frame, f"FPS: {fps:.1f}", (10, 30),
                    cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 2)

        cv2.imshow("🚁 CODrone UAV Detection", annotated_frame)

        if cv2.waitKey(1) & 0xFF == ord('q'):
            break

    cap.release()
    cv2.destroyAllWindows()

def video_inference(video_path, output_path=None):
    """视频文件推理并保存结果"""
    cap = cv2.VideoCapture(video_path)
    fps = int(cap.get(cv2.CAP_PROP_FPS))
    width = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
    height = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))

    if output_path:
        fourcc = cv2.VideoWriter_fourcc(*'mp4v')
        out = cv2.VideoWriter(output_path, fourcc, fps, (width, height))

    frame_count = 0
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break

        results = model(frame, conf=0.4)
        annotated_frame = draw_boxes(frame, results)

        if output_path:
            out.write(annotated_frame)

        cv2.imshow("Video Inference", annotated_frame)
        if cv2.waitKey(1) & 0xFF == ord('q'):
            break

        frame_count += 1
        if frame_count % 50 == 0:
            print(f"处理帧: {frame_count}")

    cap.release()
    if output_path:
        out.release()
    cv2.destroyAllWindows()

def image_inference(image_path, save_path=None):
    """单张图像检测"""
    results = model(image_path, conf=0.4)
    result = results[0]
    orig_img = result.orig_img.copy()

    annotated_img = draw_boxes(orig_img, results)

    if save_path:
        cv2.imwrite(save_path, annotated_img)
        print(f"✅ 结果已保存至: {save_path}")

    cv2.imshow("Detection Result", annotated_img)
    cv2.waitKey(0)
    cv2.destroyAllWindows()

if __name__ == "__main__":
    # 示例1：检测单张图像
    image_inference("test_images/uav_001.jpg", "output/uav_result.jpg")

    # 示例2：视频推理
    # video_inference("videos/drone_flight.mp4", "output/detection_output.mp4")

    # 示例3：实时检测（连接无人机摄像头或本地摄像头）
    # live_detection(0)
```

---

## 🧪 六、命令行快速训练（可选）

```bash
yolo detect train \
  data=data.yaml \
  model=yolov8m.pt \
  epochs=100 \
  batch=32 \
  imgsz=640 \
  device=0 \
  project=runs/codrone_uav \
  name=exp_v1 \
  optimizer=AdamW \
  lr0=0.001 \
  patience=30
```

---

## 📈 七、推荐部署方式

| 部署平台 | 方法 |
|--------|------|
| **PC端监控系统** | Python + OpenCV + PyQt 构建桌面应用 |
| **边缘设备（Jetson Nano/Orin）** | 导出为 TensorRT 加速推理 |
| **Web平台** | Flask/FastAPI + HTML5 + JavaScript 展示实时画面 |
| **无人机嵌入式系统** | 使用 ONNX 或 CoreML 模型进行轻量化部署 |

---

## 📦 模型导出（ONNX/TensorRT）

```python
# 导出为 ONNX 格式（用于跨平台部署）
model.export(format='onnx', dynamic=True, opset=13)

# 导出为 TensorRT（需安装 tensorrt）
# model.export(format='engine', device=0)
```

---


