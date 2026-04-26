# Section 2: Develop the Workflow

## Overview

This workflow implements a complete real-time object detection pipeline on an embedded Jetson device using a pre-trained YOLOv8 model optimized with TensorRT.

The objective is to guide a beginner through setting up, modifying, and executing a real-time object detection system using both GPU (TensorRT) and CPU-based approaches, while comparing their performance.

---

## System Pipeline

**Webcam Input → YOLOv8 Model → TensorRT Optimization → GPU/CPU Inference → Output Display**

- Input: Live webcam feed  
- Model: YOLOv8n (pre-trained)  
- Optimization: TensorRT engine  
- Inference: GPU (optimized) vs CPU (baseline)  
- Output: Bounding boxes + labels + confidence  

---

## Step-by-Step Workflow

### Step 1: Install Dependencies

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install cmake wget curl git
```

---

### Step 2: Clone Repository

```bash
git clone https://github.com/Qengineering/YoloV8-TensorRT-Jetson_Nano.git
cd YoloV8-TensorRT-Jetson_Nano
```

---

### Step 3: Verify Repository

```bash
ls
```

You should see folders like:
- models
- src
- build files

---

### Step 4: Switch to TensorRT10 Branch

```bash
git checkout tensorrt10
```

---

### Step 5: Check Models Folder

```bash
cd models
ls
```

Expected:
- yolov8n.onnx  
- yolov8s.onnx  

---

### Step 6: Configure TensorRT

```bash
export PATH=$PATH:/usr/src/tensorrt/bin
source ~/.bashrc
```

Check version:

```bash
trtexec --version
```

---

### Step 7: Build TensorRT Engine

```bash
trtexec --onnx=yolov8n.onnx --saveEngine=yolov8n.engine --fp16
```

---

### Step 8: Verify Engine Created

```bash
ls
```

You should see:

```
yolov8n.engine
```

---

### Step 9: Create Build Directory

```bash
cd ..
mkdir build
cd build
```

---

### Step 10: Build Project

```bash
cmake ..
make -j4
```

---

## Code Modifications (VERY IMPORTANT)

### Step 11: Navigate Back to Project Directory

Make sure you are in the main project folder (YoloV8-TensorRT-Jetson_Nano):

```bash
cd ..
```

---

### Step 12: Open the Code File

```bash
nano src/main.cpp
```

---

### Step 13: Enable VIDEO Mode (CRITICAL STEP)

At the top of the file, find:

```cpp
// #define VIDEO
```

Remove the `//` to uncomment it:

```cpp
#define VIDEO
```

**This step is required to enable webcam/video input, If this is not done, the program will not work with live video**

---

### Step 14: Edit Code for Webcam Input

Find the section below:

```cpp
VideoCapture cap(imagepath);
```

---

### Replace This Line:

```cpp
VideoCapture cap(imagepath);
```

---

### With This:

```cpp
VideoCapture cap;

if (imagepath == "0") {
    cap.open(0);
} else {
    cap.open(imagepath);
}
```
## Screenshots of Code for Reference:

What you will find after opening main.cpp:
<img width="964" height="414" alt="image" src="https://github.com/user-attachments/assets/761192ef-b939-44e3-95ff-45c8924cc53f" />

After implementing Step 14 code should look like:
<img width="1181" height="664" alt="image" src="https://github.com/user-attachments/assets/8cbd08e2-cf68-4a01-8e96-8606ae2ed2e7" />

---

### Save and Exit (VERY IMPORTANT)

Press:

```
Ctrl + O
Press Enter
Ctrl + X
```

---

### Step 15: Recompile

```bash
cd build
cmake ..
make -j4
```

---

### Step 16: Run Program

```bash
cd ..
./YoloV8rt models/yolov8n.engine 0
```

You should now see **real-time object detection using webcam**.
<img width="748" height="602" alt="image" src="https://github.com/user-attachments/assets/4835f493-38c1-49a8-b1a1-f7482ca42e95" />


---

## Installing jtop (Performance Monitoring)

```bash
sudo apt-get install python3-pip
sudo -H pip3 install -U jetson-stats
sudo reboot
```

Run:

```bash
jtop
```

---

## GPU Performance Analysis (TensorRT)

** Screenshot of GPU Profiling Result: **
<img width="1248" height="668" alt="image" src="https://github.com/user-attachments/assets/3dc58fc8-5ae0-4e46-bf34-b0d245b9014f" />


The GPU performance was evaluated using the jtop monitoring tool while running the YOLOv8 TensorRT model on a live webcam feed.

- GPU utilization fluctuated between **50% to 65%**
- CPU usage remained low at **~18%**
- GPU handled most computation
- Memory usage: **~2.9 GB out of 7.4 GB**

This indicates:
- Efficient GPU utilization  
- Balanced system performance  
- Real-time capability  

---

## CPU Implementation Setup

Check Python version:

```bash
python3 --version
```

Install YOLOv8:

```bash
pip3 install ultralytics
```

Create file:

```bash
nano ~/yolo_cpu_test.py
```

Paste:

```python
from ultralytics import YOLO
import cv2
import time

model = YOLO("yolov8n.pt")
cap = cv2.VideoCapture(0)

prev_time = time.time()

while True:
    ret, frame = cap.read()
    if not ret:
        break

    results = model(frame, device="cpu")
    annotated = results[0].plot()

    curr_time = time.time()
    fps = 1 / (curr_time - prev_time)
    prev_time = curr_time

    cv2.putText(annotated, f"FPS: {fps:.2f}", (20, 40),
                cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 2)

    cv2.imshow("YOLOv8 CPU", annotated)

    if cv2.waitKey(1) & 0xFF == 27:
        break

cap.release()
cv2.destroyAllWindows()
```

Run:

```bash
python3 ~/yolo_cpu_test.py
```

You should now see **real-time object detection using webcam**.
<img width="883" height="772" alt="image" src="https://github.com/user-attachments/assets/ee3f3e12-175e-464a-8eec-61b2eb09ec4e" />

---

## CPU Performance Analysis

** Screenshot of CPU Performance Analysis: **
<img width="1385" height="774" alt="image" src="https://github.com/user-attachments/assets/81c7efef-fac3-47a4-81be-f4cb918aab9d" />

- CPU usage: **40–55%**
- GPU usage: **0%**
- Memory usage: **~4.2 GB**
- FPS: **very low (~1–2)**

This shows:
- CPU handles all processing  
- No hardware acceleration  
- Slow and not real-time  

---

## GPU vs CPU Comparison

The following table summarizes the performance differences observed between the GPU (TensorRT) and CPU implementations:

| Metric | GPU (TensorRT) | CPU (Ultralytics - CPU) |
|--------|----------------|------------------------|
| Inference Device | Jetson GPU (TensorRT) | CPU Only |
| GPU Utilization | ~50–65% | ~0% |
| CPU Utilization | ~15–20% | ~40–55% |
| Memory Usage | ~2.9 GB | ~4.0–4.2 GB |
| FPS (Approx.) | High (Real-time, smooth) | Low (laggy, slow) |
| System Load | Balanced | CPU Bottleneck |

---

## Comparison Analysis

A clear performance difference was observed between GPU and CPU implementations.

- GPU achieved **real-time detection with high FPS**
- CPU resulted in **slow and delayed detection**
- GPU used balanced resources
- CPU became a bottleneck

Overall:

**TensorRT GPU acceleration is significantly more efficient and suitable for real-time embedded AI applications.**

---

## Code Availability

All source code used in this workflow is obtained directly from the original repository:

https://github.com/Qengineering/YoloV8-TensorRT-Jetson_Nano

The modifications described in this document are applied on top of this repository.

---

## References

- https://github.com/Qengineering/YoloV8-TensorRT-Jetson_Nano  
- NVIDIA TensorRT Docs  
- Ultralytics YOLOv8 Docs  
