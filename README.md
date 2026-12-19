# Real-Time YOLOv8 Object Detection with ONNX Runtime (CPU)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-CPU-005CED?logo=onnx&logoColor=white)
![YOLOv8](https://img.shields.io/badge/Model-YOLOv8n-00FFFF)
![OpenCV](https://img.shields.io/badge/OpenCV-Live%20Webcam-5C3EE8?logo=opencv&logoColor=white)
![OS](https://img.shields.io/badge/Tested%20On-Ubuntu%2026.04%20LTS-E95420?logo=ubuntu&logoColor=white)

A lightweight, real-time webcam object detection project adapted from the **AMD AI Academy: Introduction to AI & AMD AI PC** course.

While the original course tutorial targets an AMD Ryzen AI NPU using `VitisAIExecutionProvider`, this repository adapts the full **YOLOv8n + ONNX Runtime** pipeline to run smoothly on a **standard laptop CPU** (`CPUExecutionProvider`) with a native **OpenCV window** (eliminating browser flickering inside Jupyter Notebook).

---

## Key Features

- **Hardware-Agnostic ONNX Pipeline:** Runs on any standard CPU out of the box—no dedicated GPU or NPU required.
- **Lightweight `320×320` Inference:** Cuts pixel computation by 4× compared to `640×640` for smoother live FPS on low-power laptop CPUs.
- **Zero-Flicker Display:** Uses a native desktop `cv2.imshow()` window instead of constantly clearing/redrawing Jupyter cell outputs.
- **CPU-Only Setup:** Includes instructions to install CPU-only PyTorch, saving **2+ GB** of unnecessary NVIDIA CUDA downloads on non-GPU systems.
- **Cross-Platform Ready:** Includes quick provider notes for Linux/Windows CPUs, Apple Silicon (`CoreMLExecutionProvider`), and NVIDIA GPUs (`CUDAExecutionProvider`).

---

## 🖥️ Tested Hardware & Performance

| Specification | Details |
| :--- | :--- |
| **Operating System** | Ubuntu 26.04.1 LTS (64-bit) |
| **Processor** | Intel® Core™ i3-10110U (2 cores / 4 threads @ 2.10 GHz) |
| **Memory** | 8.0 GiB RAM |
| **Graphics / NPU** | Intel® UHD Graphics (No dedicated GPU / NPU) |
| **Execution Provider** | `CPUExecutionProvider` |
| **Model & Input Size** | `yolov8n.onnx` (`320 × 320`, ~12.1 MB) |
| **Session Load Time** | `~68.33 ms` |

---

## 📁 Repository Structure

```text
.
├── YOLOv8_practice.ipynb   # Main step-by-step Jupyter Notebook
├── requirements.txt        # Clean project dependencies
├── .gitignore              # Excludes venv, model weights, caches, and videos
└── README.md               # Project documentation
