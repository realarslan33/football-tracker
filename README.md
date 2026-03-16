# ⚽ Multi-Object Tracking (MOT) in Football Broadcasts
### Structured Object Detection via YOLOv5 & ByteTrack

This repository features a robust computer vision pipeline designed to autonomously detect and track key entities—**players, referees, goalkeepers, and the ball**—from standard TV broadcast feeds. By integrating **YOLOv5** for high-speed spatial detection and **ByteTrack** for persistent data association, this system maintains identity consistency even during rapid camera pans and player occlusions.

---

## 🚀 Project Overview

The core of this project utilizes a dual-model cascading approach. By leveraging specialized datasets from **Roboflow Universe**, we move beyond simple detection to a granular understanding of match dynamics, including tactical positioning and ball possession heuristics.

### Key Technical Features
* **Role-Based Classification:** Distinguishes between standard players, officials, and specialized roles like goalkeepers.
* **High-Fidelity Tracking:** Employs **ByteTrack** to recover tracks for low-confidence detections, ensuring the ball isn't "lost" during high-velocity motion.
* **Dynamic Visual Overlays:** Generates real-time bounding boxes, unique Track IDs, and tactical annotations.
* **Performance Optimized:** Fully compatible with GPU acceleration (NVIDIA Tesla T4) for seamless video inference.

---

## 🛠️ Implementation Pipeline

1.  **Environment Orchestration:** Configuring the workspace and managing dependencies for Torch and CUDA.
2.  **Dataset Acquisition:** Sourcing and preprocessing diverse football datasets from Roboflow.
3.  **Model Integration:** * Deploying **YOLOv5** for feature extraction and bounding box localization.
    * Implementing **ByteTrack** for temporal consistency and ID persistence.
4.  **Possession Heuristics:** Custom logic layers to detect ball proximity and assign possession.
5.  **Output Rendering:** Compiling frame-by-frame inferences into a stabilized, high-definition annotated video.

---

## 🔗 Technical Resources

* [YOLOv5 Repository](https://github.com/ultralytics/yolov5) – The detection backbone.
* [ByteTrack Repository](https://github.com/ifzhang/ByteTrack) – The tracking algorithm.
* [Roboflow Universe](https://universe.roboflow.com/) – Dataset & Model source.

---

## 📊 Visual Progress & Results

### 1. Sample Input Frame
*The raw broadcast feed before processing.*
![Input Frame](YOUR_IMAGE_LINK_HERE)

### 2. Phase 1: Initial Detection
*Output after the first pre-trained model pass.*
![Phase 1](YOUR_IMAGE_LINK_HERE)

### 3. Phase 2: Refined Classification
*Enhanced detection using the v2 pre-trained model and custom annotations.*
![Phase 2](YOUR_IMAGE_LINK_HERE)

### 4. Phase 3: ByteTrack Integration
*Final result showing persistent tracking IDs and motion stability.*
![Final Tracking](YOUR_IMAGE_LINK_HERE)
