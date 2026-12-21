# Real-Time YOLOv8 Object Detection with ONNX Runtime

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Model-YOLOv8n-00FFFF" alt="YOLOv8">
  <img src="https://img.shields.io/badge/Runtime-ONNX%20Runtime-005CED?logo=onnx&logoColor=white" alt="ONNX Runtime">
  <img src="https://img.shields.io/badge/Computer%20Vision-OpenCV-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Execution-CPU%20Only-success" alt="CPU Only">
</p>

A lightweight real-time object detection project using **YOLOv8n**, **ONNX Runtime**, and **OpenCV**. It demonstrates how to run object detection on a standard laptop CPU without requiring a dedicated GPU or AI accelerator.

This project was developed as a practical adaptation of the **AMD AI Academy – Introduction to AI & AMD AI PC** course. The original approach targets AMD Ryzen AI hardware; this implementation adapts the inference pipeline to use ONNX Runtime's `CPUExecutionProvider`.

## Overview

The project follows a simple workflow:

1. Download the pretrained YOLOv8 Nano model.
2. Export the model to ONNX format with a `320 × 320` input size.
3. Load the exported model using ONNX Runtime.
4. Capture live webcam frames using OpenCV.
5. Run object detection and display the results in a native OpenCV window.

The implementation uses a native desktop window rather than repeatedly refreshing notebook output, providing a cleaner webcam demonstration.

## Key Features

- **CPU-Based Inference:** Run object detection without a dedicated GPU or NPU.
- **ONNX Model Deployment:** Export YOLOv8n and perform inference using ONNX Runtime.
- **Lightweight Model:** Use YOLOv8 Nano with a `320 × 320` input resolution.
- **Live Webcam Detection:** Detect and label objects from a webcam feed.
- **OpenCV Visualization:** Display bounding boxes and class labels in a native window.
- **Reproducible Setup:** Automatically download and export the model when running the notebook.

## Tested Environment

The project was tested on the following hardware:

| Component | Specification |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS (64-bit) |
| Processor | Intel Core i3-10110U |
| CPU | 2 Cores / 4 Threads |
| RAM | 8 GB |
| Graphics | Intel UHD Graphics |
| Dedicated GPU / NPU | Not Available |
| Execution Provider | `CPUExecutionProvider` |
| Model | YOLOv8n |
| Input Resolution | 320 × 320 |
| ONNX Model Size | Approximately 12.1 MB |
| ONNX Session Load Time | Approximately 68.33 ms |

*Performance measurements are from the tested system and may vary depending on hardware, camera resolution, and system load.*

## Project Structure

```text
yolov8-onnx-cpu-demo/
│
├── YOLOv8_practice.ipynb   # Main Jupyter Notebook
├── requirements.txt        # Project dependencies
├── .gitignore              # Ignored files and folders
└── README.md               # Project documentation
```

**Note:** The `yolov8n.pt` and `yolov8n.onnx` model files are generated locally when you run the notebook. They are not included in this repository.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Abu-Bakor-Siddik/yolov8-onnx-cpu-demo.git

cd yolov8-onnx-cpu-demo
```

### 2. Create a Virtual Environment

**Linux / macOS**

```bash
python3 -m venv venv

source venv/bin/activate
```

**Windows**

```bash
python -m venv venv

venv\Scripts\activate
```

### 3. Install Dependencies

For Linux users running on a CPU, install the CPU-only PyTorch build first. This avoids downloading unnecessary NVIDIA CUDA libraries.

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu

pip install -r requirements.txt
```

For other environments, install a compatible PyTorch build before installing the remaining dependencies.

### 4. Launch Jupyter Notebook

```bash
jupyter notebook YOLOv8_practice.ipynb
```

### 5. Run the Notebook

Execute the notebook cells in order:

| Step | Description |
|---|---|
| Cell 1 | Install the required dependencies, if not already installed. |
| Cell 2 | Download YOLOv8n and export it to ONNX format (`320 × 320`). |
| Cell 3 | Load the ONNX model using `CPUExecutionProvider` and define preprocessing and postprocessing functions. |
| Cell 4 | Start live webcam detection using OpenCV. |

Once the webcam window opens, detected objects will appear with bounding boxes and class labels.

**Press `q` while the webcam window is focused to stop the detection.**

## Hardware Acceleration (Optional)

The default configuration uses CPU inference. You can explore other execution providers depending on your hardware.

**Apple Silicon (M1 / M2 / M3 / M4)**

For supported macOS environments, you can try Apple's Core ML execution provider:

```python
providers = [
    'CoreMLExecutionProvider',
    'CPUExecutionProvider'
]
```

**NVIDIA GPU**

For compatible NVIDIA systems, install `onnxruntime-gpu` instead of `onnxruntime` and configure:

```python
providers = [
    'CUDAExecutionProvider',
    'CPUExecutionProvider'
]
```

These are optional configurations and have not been benchmarked as part of the reported CPU test.

## Observations and Limitations

This project uses the pretrained YOLOv8 Nano model trained on the **80 standard COCO object classes**.

Consequently, it can recognize objects included in those classes but may struggle with objects outside the dataset.

Examples observed during testing:

| Object | Detection Result |
|---|---|
| Person | `person` |
| Smartphone | `cell phone` |
| Shinchan plush toy | `teddy bear` |
| Rubik's Cube | May be classified as `kite` |
| Small toy gun | Not reliably detected |

These results demonstrate an important limitation of pretrained object detection models: the model can only recognize the classes it was trained to detect.

## Troubleshooting

**1. Webcam is not opening**

Check whether your webcam is available:

```bash
ls /dev/video*
```

If necessary, change the camera index in the notebook:

```python
cap = cv2.VideoCapture(0)
```

**2. Missing `libGL.so.1` on Ubuntu**

Install the required system library:

```bash
sudo apt install libgl1
```

**3. OpenCV window is not working**

Make sure you have installed `opencv-python`, not `opencv-python-headless`.

```bash
pip uninstall opencv-python-headless

pip install opencv-python
```

## Learning Outcomes

Through this project, I explored:

- Object detection using YOLOv8.
- Exporting pretrained models to ONNX format.
- Running inference with ONNX Runtime.
- Understanding execution providers.
- Image preprocessing and postprocessing.
- Real-time webcam processing using OpenCV.
- Running AI inference on CPU-only hardware.

## Acknowledgements

- **AMD AI Academy** — Introduction to AI & AMD AI PC.
- **Ultralytics** — YOLOv8 model and tools.
- **ONNX Runtime** — Model inference engine.
- **OpenCV** — Computer vision and webcam processing.

## 📜 Certificate

This project was developed while learning and exploring
YOLOv8, ONNX, and CPU-based object detection.

**Course:** [Introduction to AI and AMD AI PC]  
**Platform:** [AMD AI Academy]

![Course Completion Certificate](certificates/Introduction to AI and AMD AI PC.png)

## Author

**Abu Bakor Siddik**

- GitHub: [@Abu-Bakor-Siddik](https://github.com/Abu-Bakor-Siddik)
- Portfolio: [Developer Portfolio](https://abu-bakor-siddik-developer-portfoli.vercel.app/)

---

<p align="center">
  If you find this project useful, consider giving it a ⭐ on GitHub!
</p>
