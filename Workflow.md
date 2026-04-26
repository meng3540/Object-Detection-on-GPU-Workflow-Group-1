# Step 2: Develop the Workflow

## Overview

This workflow implements a complete real-time object detection pipeline on an embedded Jetson device using a pre-trained YOLOv8 model optimized with TensorRT.

The workflow integrates system setup, model optimization, code modification, and performance evaluation. The goal is to create a structured and repeatable pipeline that demonstrates real-time AI inference on an embedded system.

---

## System Pipeline

The overall system follows the pipeline below:

**Webcam Input → YOLOv8 Model → TensorRT Optimization → GPU/CPU Inference → Output Display**

- **Input:** Live webcam feed  
- **Model:** YOLOv8n (pre-trained)  
- **Optimization:** TensorRT engine conversion  
- **Inference:** GPU (TensorRT) or CPU (baseline)  
- **Output:** Bounding boxes with object labels and confidence scores  

---

## Workflow Steps

### Step 1: System Setup

Update the system and install required dependencies:

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install cmake wget curl
```

Verify TensorRT installation:

```bash
dpkg -l | grep nvinfer
```

---

### Step 2: Clone Repository

Clone the GitHub repository:

```bash
git clone https://github.com/Qengineering/YoloV8-TensorRT-Jetson_Nano.git
cd YoloV8-TensorRT-Jetson_Nano
```

Switch to correct TensorRT branch:

```bash
git checkout tensorrt10
```

---

### Step 3: Verify Model Files

Navigate to models folder:

```bash
cd models
ls
```

Expected files:
- `yolov8n.onnx`  
- `yolov8s.onnx`  

---

### Step 4: Configure TensorRT Environment

Add TensorRT tools to PATH:

```bash
export PATH=$PATH:/usr/src/tensorrt/bin
source ~/.bashrc
```

---

### Step 5: Convert ONNX Model to TensorRT Engine

Convert the YOLOv8 model:

```bash
trtexec --onnx=yolov8n.onnx --saveEngine=yolov8n.engine --fp16
```

This step optimizes the model and enables fast GPU inference.

---

### Step 6: Compile the Application

Build the project:

```bash
cd ..
mkdir build
cd build
cmake ..
make -j4
```

Executable generated:

```
YoloV8rt
```

---

## Code Modifications

### Original Behavior

The original repository was designed to process static image or video files using:

```cpp
VideoCapture cap(imagepath);
```

This only supports offline detection.

---

### Modified Code for Webcam Input

To enable real-time detection, the code was modified:

```cpp
VideoCapture cap;

if (imagepath == "0") {
    cap.open(0);
} else {
    cap.open(imagepath);
}
```

---

### Frame Capture Loop

```cpp
cap >> image;
```

---

### Purpose of Modifications

The original implementation only supported detection on stored files.

These changes enabled:
- Real-time webcam input  
- Continuous frame capture  
- Live object detection  

This transformed the application into a real-time embedded AI system.

---

### Step 7: Run GPU Inference

Run the program:

```bash
cd ..
./YoloV8rt models/yolov8n.engine 0
```

- `0` selects webcam  
- Runs using GPU (TensorRT)

---

## Installing jtop (Performance Monitoring Tool)

The `jtop` tool is used to monitor system performance including CPU, GPU, memory, and power usage on the Jetson device.

Install `jtop` using the following steps:

```bash
sudo apt-get update
sudo apt-get install python3-pip
sudo -H pip3 install -U jetson-stats
sudo reboot
```

After reboot, run:

```bash
jtop
```

---

## Performance Evaluation

### GPU Performance (TensorRT)

Run monitoring:

```bash
jtop
```

**Observed Results:**
- GPU Usage: ~50–65%  
- CPU Usage: ~15–20%  
- FPS: ~70+  
- Smooth real-time performance  

---

### CPU Baseline Implementation

Run CPU version:

```bash
python3 ~/yolo_cpu_test.py
```

**Observed Results:**
- CPU Usage: ~40–55%  
- GPU Usage: ~0%  
- FPS: ~1–2  
- Slow performance  

---

## Results Comparison

| Metric | GPU (TensorRT) | CPU |
|------|---------------|------|
| FPS | ~70+ | ~1–2 |
| GPU Usage | 50–65% | 0% |
| CPU Usage | 15–20% | 40–55% |
| Performance | Real-time | Slow |

---

## Discussion

The GPU-based implementation significantly outperforms the CPU-only version. TensorRT optimizes inference by leveraging GPU parallelism, resulting in high FPS and efficient resource usage.

The CPU implementation becomes a bottleneck due to sequential processing, leading to low FPS and reduced responsiveness. This demonstrates that GPU acceleration is essential for real-time AI applications on embedded systems.

---

## References

- https://github.com/Qengineering/YoloV8-TensorRT-Jetson_Nano  
- NVIDIA TensorRT Documentation  
- Ultralytics YOLOv8 Documentation  

---

## Code

All modified and implemented source files are available in the `/code` directory.
