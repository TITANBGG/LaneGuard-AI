# LaneGuard AI

Real-time lane and object perception system for low-power embedded devices.

LaneGuard AI is a lightweight ADAS-style perception module designed to detect lanes and objects in real-time on edge hardware.  
It adapts and simplifies components from the open-source **Self-Driving-ish Computer Vision System**, restructuring the pipeline for Python-based embedded deployment.

> Focus: reliable perception on affordable boards — not full self-driving.
![result](https://github.com/user-attachments/assets/7d919da8-75ec-4f0e-8c74-052831d0556a)


https://github.com/user-attachments/assets/2e2a7eaa-56b5-410b-89af-5883a7373c32



---

## ✨ Key Features

- Real-time lane detection  
- Object detection (YOLO-based)  
- Embedded-friendly pipeline  
- Live camera input support  
- Modular and configurable design  
- Lightweight architecture for SBCs (Single-Board Computers)

---

## 📦 Project Scope

LaneGuard AI aims to prototype ADAS-style perception using:
- Practical vision models
- Minimal compute resources
- Simple and transparent design
- Rapid experimentation on hobby-grade or low-cost hardware

It’s a **learning + prototyping project**, not a production autonomous system.

---

## 🧱 Architecture

```text
Camera
  ↓
Frame Preprocessing
  ↓
Lane Detection ───┐
                  ├─ Overlay & Output
Object Detection ─┘
<img width="1152" height="476" alt="image" src="https://github.com/user-attachments/assets/fe09ae83-8fbf-4015-8a6b-8a8afcfeaa8b" />

<img width="891" height="647" alt="image" src="https://github.com/user-attachments/assets/7673d6c6-000c-413a-8813-878dbd64b6de" />

Future extension goal:

Perception → Decision Layer → MCU / CAN Output

🛠 Tech Stack

Python

OpenCV

ONNX Runtime

YOLO (ONNX models)

Linux-based SBC (Raspberry Pi / Jetson / etc.)

git clone https://github.com/TITANBGG/LaneGuard-AI
cd LaneGuard-AI
pip install -r requirements.txt
python main.py


📁 Model Setup

Place your ONNX model in:

models/
 └── yolox_nano.onnx

🎥 Demo (Coming Soon)

Embedded board camera demo

Lane and object overlay samples

FPS / latency benchmarks


| Feature                                | Status  |
| -------------------------------------- | ------- |
| Hardware acceleration (NPU / TensorRT) | Planned |
| MCU / CAN interface                    | Planned |
| Telemetry UI                           | Planned |
| Dataset refinement for road scenarios  | Planned |
| Docker / install scripts               | Planned |



🤝 Acknowledgment & License

This project builds upon and adapts ideas from:
https://github.com/iwatake2222/self-driving-ish_computer_vision_system

Original work © 2021 iwatake2222 — Apache-2.0 License

LaneGuard AI modifications include:

Python port & restructuring for edge usage

Simplified inference pipeline

Embedded-friendly configuration and runtime logic

This repository is licensed under Apache-2.0.


📌 Status

Active learning & experimentation project for embedded computer vision and early-stage ADAS systems.

🌱 Personal Note

This project reflects my exploration into edge AI, embedded perception, and intelligent mobility systems — building from fundamentals, step by step.

