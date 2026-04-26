# Object-Detection-on-GPU-Workflow-Group-1
Daud and Zaid Workflow

# Section 1: Identify Software Frameworks, Libraries, and Pre-trained Model

## Problem Statement

The goal of this project is to develop a real-time object detection workflow on an embedded GPU edge device. The system must take input from a live webcam feed, run object detection inference, and display the output with bounding boxes and class labels for detected objects such as people, laptops, phones, and other common items.

Since the project is being implemented on a Jetson embedded platform, the solution must be efficient enough to run in real time on limited hardware. Unlike a desktop computer with a high-end GPU, an embedded device has restricted processing power, memory, and power availability. Because of this, the selected model and software stack must be lightweight, optimized, and suitable for real-time inference.

Object detection is a parallel computing problem because deep learning inference requires many repeated mathematical operations, especially matrix multiplications and convolution operations. These operations can be executed much faster on a GPU because GPUs contain many cores that can process data in parallel. This makes GPU acceleration highly suitable for AI workloads such as object detection.

The main challenge in this project is not only running a pre-trained model, but creating a complete workflow that includes selecting the model, preparing the environment, converting the model into an optimized format, running inference on the Jetson GPU, and evaluating performance.

---

## Possible Hardware Platforms

Several hardware platforms could have been used for for real-time edge AI inference:

| Hardware Platform | Description | Suitability |
|---|---|---|
| CPU-only computer | Runs inference using only the processor | Simple, but too slow for real-time object detection |
| Desktop GPU computer | Powerful GPU system for AI workloads | High performance, but not embedded or portable |
| Raspberry Pi | Small embedded device | Limited AI acceleration unless paired with external accelerator |
| NVIDIA Jetson Nano / Orin Nano | Embedded GPU platform with CUDA and TensorRT support | Best fit for this project |

The NVIDIA Jetson platform was selected because it is designed for embedded AI applications and supports GPU acceleration using NVIDIA CUDA and TensorRT. This makes it suitable for real-time object detection while still representing an edge device environment.

---

## Possible Software Frameworks and Libraries

Several software frameworks and libraries were researched for this project:

| Tool / Framework | Purpose | Notes |
|---|---|---|
| PyTorch | Deep learning framework used to train and export models | Useful for model development and exporting YOLO models |
| TensorFlow | Deep learning framework used for AI model development | Also supports object detection, but setup can be more complex |
| ONNX | Open Neural Network Exchange format | Allows models to be transferred between frameworks and optimized runtimes |
| TensorRT | NVIDIA inference optimization engine | Optimizes models for fast GPU inference on Jetson |
| CUDA | NVIDIA parallel computing platform | Allows GPU acceleration on NVIDIA hardware |
| OpenCV | Computer vision library | Used for webcam input, frame handling, and displaying output |
| CMake | Build tool for compiling C++ projects | Required to build the selected repository |
| jtop / jetson-stats | Jetson monitoring tool | Used to evaluate CPU, GPU, memory, and power usage |

---

## Selected Software Stack

The final software stack selected for this project was:

- **Hardware:** NVIDIA Jetson Orin Nano
- **Model:** YOLOv8n
- **Model Format:** ONNX converted to TensorRT engine
- **Inference Engine:** NVIDIA TensorRT
- **Programming Language:** C++
- **Computer Vision Library:** OpenCV
- **Build Tool:** CMake
- **Performance Monitoring Tool:** jtop

This stack was selected because it directly supports real-time GPU-accelerated inference on Jetson hardware. TensorRT is specifically designed to optimize deep learning models for NVIDIA GPUs, making it more suitable for real-time embedded deployment compared to running the model directly on the CPU.

---

## Possible Pre-trained Models

Several object detection models were considered:

| Model | Advantages | Limitations |
|---|---|---|
| Faster R-CNN | High accuracy | Too slow for real-time embedded inference |
| SSD MobileNet | Lightweight and fast | Lower accuracy compared to newer YOLO models |
| YOLOv5 | Fast and widely used | Older YOLO version |
| YOLOv8 | Fast, accurate, modern, and supports ONNX export | Requires conversion/optimization for best Jetson performance |
| YOLOX | Good accuracy and performance | More complex setup compared to YOLOv8 |

YOLOv8 was selected because it provides a strong balance between speed and accuracy. It is designed for real-time object detection and supports export to ONNX, which can then be converted into a TensorRT engine for optimized inference on Jetson.

---

## Selected Pre-trained Model: YOLOv8n

The selected model was **YOLOv8n**, where “n” stands for nano. This is the smallest and fastest YOLOv8 model variant.

YOLOv8n was chosen because:

- It is lightweight and suitable for embedded devices.
- It supports real-time object detection.
- It is pre-trained, so no custom training was required.
- It can detect common object classes such as person, laptop, cell phone, mouse, and TV.
- It can be exported to ONNX and converted into a TensorRT engine.
- It provides much better real-time performance than running detection on the CPU.

A larger model such as YOLOv8s or YOLOv8m may provide higher accuracy, but it would require more processing power and may reduce FPS on the Jetson. Since the main goal of this project is real-time detection on an embedded platform, YOLOv8n was the most practical choice.

---

## Selected GitHub Repository

The repository used for this project was:

https://github.com/Qengineering/YoloV8-TensorRT-Jetson_Nano

This repository was selected because it is specifically designed for running YOLOv8 with TensorRT on Jetson devices. It provides a lightweight C++ implementation and includes support for converting an ONNX model into a TensorRT engine.

The repository was useful because it already provided the main TensorRT-based detection pipeline. However, the original implementation was mainly designed to run object detection on existing image or video files. For this project, the code was modified to support live webcam input so that object detection could run in real time from a camera feed.

---

## Rationale for Final Selection

The final approach uses YOLOv8n with TensorRT on the Jetson GPU because it satisfies the main project requirements:

- Uses an embedded GPU platform
- Uses a pre-trained object detection model
- Supports real-time object detection
- Uses GPU acceleration through TensorRT
- Allows live webcam detection with bounding boxes and class labels
- Enables performance comparison between GPU and CPU execution
- Provides a repeatable workflow suitable for documentation on GitHub

This approach demonstrates how AI inference can benefit from parallel computing and GPU acceleration. The GPU version using TensorRT achieved much higher FPS compared to the CPU-only version, showing that hardware acceleration is essential for real-time AI workloads on embedded systems.
