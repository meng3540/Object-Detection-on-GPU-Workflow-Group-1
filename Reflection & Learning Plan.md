# Section 3: Reflection & Learning Plan

---

## Individual Reflection

### Daud Adhami

This project provided a comprehensive introduction to deploying deep learning models on embedded systems, particularly using GPU acceleration through TensorRT. One of the most valuable concepts learned was how parallel computing significantly improves inference performance compared to traditional CPU-based execution. Working with the Jetson platform exposed me to a real-world embedded AI environment, where hardware constraints and optimization techniques play a critical role. Additionally, I strengthened my understanding of Linux-based development, command-line workflows, and C++ programming, especially when modifying and compiling source code.

Another major learning outcome was understanding the full pipeline of AI deployment rather than just model usage. Before this project, my experience with machine learning was mostly limited to high-level implementations. However, this project required working with ONNX models, converting them into TensorRT engines, and ensuring compatibility with the system. This gave me insight into how models are actually deployed in industry, particularly in performance-critical applications such as robotics, automation, and computer vision systems.

Several aspects of the project went particularly well. One key success was successfully modifying the original repository to support real-time webcam input instead of static image processing. This required understanding how the existing code handled inputs and identifying the correct areas to modify. The process of debugging and testing each step incrementally was an effective strategy that ensured stability and correctness. Using tools such as `jtop` to monitor system performance also helped validate that the GPU was being utilized efficiently, confirming that the optimization was successful.

At the same time, the project presented multiple challenges that required problem-solving and persistence. One of the most significant challenges was dealing with runtime errors and understanding why the webcam input was not working initially. This led to the discovery that the `#define VIDEO` line needed to be uncommented, which was a small but critical detail. Other challenges included resolving compilation errors, navigating the repository structure, and understanding unfamiliar code. These issues were addressed through careful debugging, reading documentation, and experimenting with different approaches. My individual contribution focused heavily on debugging the system, modifying the core logic in `main.cpp`, and ensuring that the final implementation worked reliably with live video input.

Overall, this project significantly improved my confidence in working with complex systems that combine software, hardware, and AI. It demonstrated the importance of attention to detail, systematic debugging, and understanding how different components interact within a system. These skills will be directly applicable to my future work in mechatronics and automation, especially in areas involving real-time processing and intelligent systems.

---

### Mohammad Zaid Quadri

This project was an important learning experience in understanding how artificial intelligence models are deployed and optimized for real-world applications. It introduced key concepts such as model conversion, GPU acceleration, and performance benchmarking, which are essential in modern engineering systems. Working with YOLOv8 and TensorRT provided practical insight into how pre-trained models can be adapted and optimized to meet real-time requirements. Additionally, the project strengthened my familiarity with Linux environments, command-line tools, and system-level programming.

One of the most valuable aspects of the project was observing the performance difference between GPU and CPU implementations. Running the same object detection model on both platforms clearly demonstrated the advantages of parallel processing and hardware acceleration. The ability to achieve real-time performance on the GPU compared to the slow and laggy CPU output highlighted the importance of optimization in embedded systems. This experience reinforced theoretical knowledge of parallel computing with a practical, hands-on example.

The project also had several successful elements. The team was able to follow a structured workflow, starting from repository setup to final execution, which ensured steady progress. Successfully converting the ONNX model into a TensorRT engine and running it with a live webcam feed was a major milestone. The use of performance monitoring tools such as `jtop` allowed us to verify that the system was functioning as expected and provided valuable data for analysis.

However, there were also challenges encountered throughout the project. Understanding how the original repository was structured and identifying the correct modifications required careful examination of the code. Debugging errors related to video capture and execution required multiple attempts and testing different configurations. These challenges were overcome through collaboration, persistence, and systematic troubleshooting. My individual contribution included assisting with system setup, validating outputs, and contributing to performance analysis, ensuring that the system met the project objectives.

Overall, this project enhanced my understanding of embedded AI systems and the importance of optimization in achieving real-time performance. It also improved my problem-solving skills and ability to work with complex technical systems, which will be beneficial in future engineering projects and professional work.

---

## Individual Learning Plan

### Daud Adhami

While this project was successful, it also highlighted several areas where further learning is required. One key gap is a deeper understanding of GPU programming and how TensorRT performs optimizations internally. Although the project used TensorRT effectively, gaining insight into how it manages memory, schedules operations, and optimizes computation would allow for more advanced and efficient implementations in the future. Additionally, improving knowledge of OpenCV and real-time image processing techniques would enhance the ability to develop more complex computer vision applications.

If this solution were to be scaled for a larger project or implemented in an industry setting, additional expertise would be required in system architecture and deployment pipelines. This includes learning tools such as Docker for containerization, ROS (Robot Operating System) for robotics integration, and cloud platforms for scalable AI deployment. Understanding how to optimize latency, manage large-scale data processing, and ensure system reliability would also be essential. Furthermore, knowledge of multi-threading and advanced parallel programming techniques would improve system performance even further.

To address these gaps, I plan to focus on a combination of theoretical learning and practical application. This includes studying official NVIDIA documentation for CUDA and TensorRT, completing online courses on GPU programming, and working on additional projects that involve real-time AI systems. Hands-on experimentation will be key to reinforcing these concepts. I also plan to explore more advanced topics such as model quantization, pruning, and optimization techniques to further improve performance.

In addition to technical skills, this project highlighted the importance of structured problem-solving and debugging. Continuing to develop these skills through more complex projects will be essential for future success. Overall, this learning plan focuses on building deeper technical expertise while also improving the ability to design and implement efficient, real-world systems.

---

### Mohammad Zaid Quadri

This project revealed several areas where further learning and improvement are needed, particularly in the domain of AI model deployment and optimization. While the implementation was successful, gaining a deeper understanding of how models are trained, converted, and optimized would provide a stronger foundation for future work. Additionally, improving familiarity with debugging tools and performance profiling techniques would make it easier to identify and resolve issues in complex systems.

Scaling this solution to a larger or industry-level application would require additional knowledge in system design and integration. This includes understanding how to design scalable architectures, manage real-time data processing, and integrate AI models with other system components. Knowledge of cloud computing platforms and distributed systems would also be valuable for handling larger workloads and more complex applications. Furthermore, improving programming skills in both C++ and Python would allow for more efficient and flexible implementations.

To develop these skills, I plan to pursue structured learning through online courses, technical documentation, and hands-on projects. Resources such as Ultralytics YOLO documentation, NVIDIA developer resources, and embedded systems tutorials will be particularly useful. Working on additional projects that involve different models, datasets, and optimization techniques will help reinforce these concepts and build practical experience.

Another important focus will be improving problem-solving and debugging skills. This project demonstrated that many issues arise from small but critical details, and developing the ability to quickly identify and resolve these issues is essential. By continuing to work on challenging projects and experimenting with different approaches, I aim to build a stronger understanding of both the theoretical and practical aspects of AI and embedded systems.

---
