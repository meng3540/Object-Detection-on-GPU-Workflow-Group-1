# Step 2: Develop the Workflow

## Overview

This workflow implements a complete real-time object detection pipeline on an embedded Jetson device using a pre-trained YOLOv8 model optimized with TensorRT.

The workflow integrates system setup, model optimization, code modification, and performance evaluation. The goal is to create a structured and repeatable pipeline for real-time AI inference on an embedded system.

---

## System Pipeline

The overall system follows the pipeline below:

Webcam Input -> YOLOv8 Model -> TensorRT Optimization -> GPU/CPU Inference -> Output Display

- Input: Live webcam feed  
- Model: YOLOv8n (pre-trained)  
- Optimization: TensorRT engine conversion  
- Inference: GPU (TensorRT) or CPU (baseline)  
- Output: Bounding boxes with object labels and confidence scores  

---

## Workflow Steps

### Step 1: System Setup

Commands used:
```bash
sudo apt-get update  
sudo apt-get upgrade  
sudo apt-get install cmake wget curl  
```
Verify TensorRT:

dpkg -l | grep nvinfer  

---

### Step 2: Clone Repository

Commands used:
```bash
git clone https://github.com/Qengineering/YoloV8-TensorRT-Jetson_Nano.git  
cd YoloV8-TensorRT-Jetson_Nano  

git checkout tensorrt10  
```
---

### Step 3: Verify Model Files

Commands used:

cd models  
ls  

Expected files:
- yolov8n.onnx  
- yolov8s.onnx  

---

### Step 4: Configure TensorRT Environment

Commands used:

export PATH=$PATH:/usr/src/tensorrt/bin  
source ~/.bashrc  

---

### Step 5: Convert ONNX Model to TensorRT Engine

Command used:

trtexec --onnx=yolov8n.onnx --saveEngine=yolov8n.engine --fp16  

This step optimizes the model for GPU inference.

---

### Step 6: Compile the Application

Commands used:

cd ..  
mkdir build  
cd build  
cmake ..  
make -j4  

Executable created: YoloV8rt  

---

## Code Modifications

### Original Code

VideoCapture cap(imagepath);

This only allows processing of static image or video files.

---

### Modified Code

VideoCapture cap;

if (imagepath == "0") {
    cap.open(0);
} else {
    cap.open(imagepath);
}

---

### Frame Capture

cap >> image;

---

### Purpose of Changes

The original repository was designed for offline processing using stored image or video files.

The modifications enabled:
- Real-time webcam input  
- Continuous frame capture  
- Live object detection  

This converts the application into a real-time embedded AI system.

---

### Step 7: Run GPU Inference

Commands used:

cd ..  
./YoloV8rt models/yolov8n.engine 0  

0 specifies webcam input. The model runs using GPU acceleration via TensorRT.

---

## Performance Evaluation

### GPU Performance

Commands used:

sudo apt-get install python3-pip  
sudo -H pip3 install -U jetson-stats  
sudo reboot  

jtop  

Observed results:
- GPU Usage: ~50–65%  
- CPU Usage: ~15–20%  
- FPS: ~70+  
- Smooth real-time performance  

---

### CPU Baseline

Command used:

python3 ~/yolo_cpu_test.py  

Observed results:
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

The GPU implementation significantly outperforms the CPU version due to parallel processing and TensorRT optimization. The CPU becomes a bottleneck due to sequential execution, resulting in very low FPS.

This demonstrates the importance of GPU acceleration for real-time AI inference on embedded systems.

---

## References

https://github.com/Qengineering/YoloV8-TensorRT-Jetson_Nano  
NVIDIA TensorRT Documentation  
Ultralytics YOLOv8 Documentation  

---

## Code

All modified and implemented files are available in the /code directory.
