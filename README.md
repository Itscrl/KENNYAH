# KENNY — Hand Gesture-Controlled Autonomous Robot (KENNY-YOLO)

[![Model](https://img.shields.io/badge/Model-YOLO11n--cls%20(96.80%25)-16a34a)](models/README.md)
[![Hardware](https://img.shields.io/badge/Hardware-ESP32%20%2B%20L298N%20%2B%202S3P%20LiPo-2563eb)](#hardware-used)
[![Classes](https://img.shields.io/badge/Gestures-5%20Classes-db2777)](dataset/README.md)

---

## Quick Links to Required Final Submission Materials

| Requirement | Location in Repository |
| --- | --- |
| **1. Project Overview & Setup** | [README.md](README.md) (this file) · [ESP32 Firmware Guide](src/robot/README.md) |
| **2. Complete Source Code** | [src/vision/](src/vision/) · [src/training/](src/training/) · [src/testing/](src/testing/) · [src/robot/](src/robot/) |
| **3. Dataset Documentation & Samples** | [dataset/README.md](dataset/README.md) · [dataset/samples/](dataset/samples/) |
| **4. Trained Model & Weights** | [models/README.md](models/README.md) · [models/best.pt](models/best.pt) · [models/metadata.json](models/metadata.json) |
| **5. Project Demonstration Evidence** | [demonstration/README.md](demonstration/README.md) · [results/test_1/](results/test_1/README.md) · [results/test_2/](results/test_2/README.md) |

---

## Project Information

- **Project Title:** KENNY — Hand Gesture-Controlled Autonomous Robot (`KENNY-YOLO`)
- **Group Members / Contributors:**
  - **John Patrick D. Panoy** — [@johnpatrick1518](https://github.com/johnpatrick1518)
  - **Arabella N. Bayta** — [@arabyte-src](https://github.com/arabyte-src)
  - **Jasmin B. Francisco** — [@jasscs](https://github.com/jasscs)
  - **Carl James D. Poopalaretnam** — [@Itscarl25](https://github.com/Itscrl)
  - **Feliah Hadassah R. Salvamante** — [@pwengpong](https://github.com/pwengpong)
  - **C-jay B. Lavapie** — [@EruzaDev](https://github.com/EruzaDev)
- **Assigned Group Project Specialization:** Real-Time Hand Gesture Recognition & Wireless Robot Control using Computer Vision (`YOLO11n-cls` + MediaPipe Hand Landmarker + ESP32 Wi-Fi HTTP API)

---

## Project Description

**KENNY (KENNY-YOLO)** is a computer-vision-powered, hand-gesture-controlled mobile robot engineered around the **SEE → DECIDE → ACT** pipeline. A live camera feed (desktop webcam or Android smartphone running `KennyCamera`) detects the operator's hand using **MediaPipe Hand Landmarker**, classifies the hand pose across **5 directional/action gestures** using a custom-trained **YOLO11n-cls** deep learning classifier (`96.80%` test accuracy), maps the recognized gesture into a validated motion command, and transmits it wirelessly over Wi-Fi HTTP to an **ESP32-WROOM-32** controller driving **2 DC brushless motors** through a single **L298N** dual H-bridge motor driver powered by a **2S3P LiPo battery pack**.

---

## System Overview (SEE → DECIDE → ACT)

1. **SEE (Perception):**
   - Captures real-time video frames via the Kenny Vision Lab web dashboard (`src/vision/frontend/`) or Android camera app (`src/robot/android_camera_app/`).
   - Localizes the hand with **MediaPipe Hand Landmarker** (21 3D hand landmarks) to gate valid hand presence and extract clean hand crops.
   - Runs **YOLO11n-cls** (`models/best.pt`, `224 × 224` input) via FastAPI (`src/vision/app/services/detector.py`) to classify the gesture.
2. **DECIDE (Gesture-to-Command Mapping & Confidence Gating):**
   - Applies confidence thresholding (default `0.80`) and gesture stabilization (`src/vision/app/core/gestures.py` & `src/vision/app/services/inference.py`) before dispatching a command:

| Recognized Gesture | Label | ESP32 Command | Robot Action |
| --- | --- | :---: | --- |
| `thumbs_up` | Thumbs Up 👍 | `MOVE_FORWARD` | Drive both motors forward |
| `open_palm` | Open Palm ✋ | `STOP` | Stop both motors immediately |
| `point_left` | Point Left 👈 | `TURN_LEFT` | Rotate left in place |
| `point_right` | Point Right 👉 | `TURN_RIGHT` | Rotate right in place |
| `circle` | Circle 👌 | `SWAY` | Continuously sway left & right (`450 ms` step) until `STOP` |

3. **ACT (ESP32 Wi-Fi HTTP → L298N → 2× DC Brushless Motors):**
   - Dispatches `POST http://192.168.4.1/api/command` with JSON payload `{"command", "speed", "gesture", "seq"}` to the **ESP32** hosting Wi-Fi AP `KENNY-ESP32`.
   - The ESP32 drives both **DC brushless motors** at 20 kHz 8-bit PWM via the **L298N** dual H-bridge powered by the **2S3P LiPo battery**.

---

## Hardware Used

| Component | Qty | Role / Specification |
| --- | :---: | --- |
| **ESP32-WROOM-32** | 1 | Main microcontroller hosting Wi-Fi AP (`KENNY-ESP32` / `192.168.4.1`), HTTP command server, and 20 kHz PWM motor control |
| **L298N Dual H-Bridge Driver** | 1 | Dual-channel motor driver (`ENA`/`IN1`/`IN2` for Left motor, `ENB`/`IN3`/`IN4` for Right motor) |
| **2S3P LiPo Battery Pack** | 1 | Main power source (`7.4 V` nominal / `8.4 V` full charge) powering the L298N and ESP32 (common `GND`) |
| **DC Brushless Motors** | 2 | Left and Right differential-drive actuation |
| **Laptop Webcam / Android Smartphone** | 1 | Captures live hand gestures and runs Kenny Vision Lab / `KennyCamera` |

### Verified ESP32 → L298N Pinout (`src/robot/kenny_esp32_wifi/kenny_esp32_wifi.ino`)

| Motor Channel | ESP32 GPIO | L298N Pin | Function |
| --- | :---: | :---: | --- |
| **Left Motor (Ch A)** | `GPIO32` | `ENA` | Left PWM (20 kHz, 8-bit; remove jumper) |
| **Left Motor (Ch A)** | `GPIO23` / `GPIO13` | `IN1` / `IN2` | Left direction control |
| **Right Motor (Ch B)** | `GPIO27` | `ENB` | Right PWM (20 kHz, 8-bit; remove jumper) |
| **Right Motor (Ch B)** | `GPIO19` / `GPIO4` | `IN3` / `IN4` | Right direction control |
| **Power / Ground** | `GND` | `GND` | Shared ground across ESP32, L298N, and 2S3P LiPo |

---

## Software & Tools Used

- **Deep Learning & Training:** Python 3, PyTorch, Ultralytics **YOLO11n-cls** (`ultralytics==8.4.189`), TorchVision, OpenCV, NumPy, Pillow, Matplotlib
- **Dataset Preparation:** **Kenny-YOLO Dataset Creator** (`src/vision/frontend/dataset-creator.html`, `dataset_creator.js`, FastAPI `/dataset/capture` endpoint, and `src/training/training/prepare_gesture_capture_dataset.py`) using **MediaPipe Hand Landmarker** (`@mediapipe/tasks-vision`)
- **Inference Server & Dashboard:** FastAPI, Uvicorn, WebSockets, Vanilla HTML5/CSS/JS
- **Mobile Camera Companion:** Android WebView APK (`src/robot/android_camera_app/`)
- **Embedded Firmware:** Arduino-ESP32 3.x (C++), `WiFi.h`, `WebServer.h`

---

## Computer Vision Methodology

1. **Hand Localization & Gating (`src/vision/frontend/js/hand_gate.js`, `hand_overlay.js`):**
   - Runs MediaPipe Hand Landmarker in real time to detect 21 hand landmarks, verify hand presence, draw live joint overlays, and pass clean frames to the backend.
2. **Dataset Creation & Preparation (`src/vision/frontend/dataset-creator.html`, `src/training/training/prepare_gesture_capture_dataset.py`):**
   - Captures clean JPEGs paired with 21-landmark JSON annotations at up to 3 FPS per gesture, then splits sessions chronologically (`70%` train / `15%` val / `15%` test) with directional augmentation (preserving left vs. right orientation).
3. **Gesture Classification (`models/best.pt`, `src/vision/app/services/detector.py`):**
   - `YOLO11n-cls` (`224 × 224` full-frame letterbox input, `AdamW`, cosine LR, `dropout = 0.15`, `10` epochs) classifies the 5 gestures with confidence gating (`≥ 0.80`) before triggering ESP32 HTTP commands.

---

## Dataset Overview

- **Dataset Source:** Custom-collected using the **Kenny-YOLO Dataset Creator** (`dataset_captures_v4`).
- **Target Classes (5):** `circle`, `open_palm`, `point_left`, `point_right`, `thumbs_up`
- **Total Samples:** **2,500 images** (`500` per class)
  - **Training Set (70%):** `1,750` images (`350` per class)
  - **Validation Set (15%):** `375` images (`75` per class)
  - **Testing Set (15%):** `375` images (`75` per class)

Full per-class table, sample gallery, and access instructions are in **[dataset/README.md](dataset/README.md)**.

---

## Model / Algorithm Used

- **Architecture:** **YOLO11n-cls** (Ultralytics image classification backbone, pretrained & fine-tuned on `gesture_captures_v4`)
- **Model File:** [`models/best.pt`](models/best.pt) (`3.1 MB`) + [`models/metadata.json`](models/metadata.json)
- **Test Performance (`n = 375`):** **96.80% Top-1 Accuracy** (`circle`: 100% F1, `point_right`: 98.67% F1, `thumbs_up`: 98.67% F1, `open_palm`: 93.62% F1, `point_left`: 93.08% F1)

Full model card and loading instructions are in **[models/README.md](models/README.md)**.

---

## System Architecture / Workflow

```mermaid
flowchart TD
    subgraph SEE["1. SEE — Vision & Hand Detection"]
        CAM["Webcam / Android KennyCamera"]
        MP["MediaPipe Hand Landmarker<br/>21 Landmarks + Hand Presence Gate"]
        YOLO["YOLO11n-cls Classifier (models/best.pt)<br/>circle, open_palm, point_left, point_right, thumbs_up"]
        CAM --> MP --> YOLO
    end

    subgraph DECIDE["2. DECIDE — Confidence Gate & Command Mapping"]
        GATE{"Confidence >= 0.80?"}
        MAP["Gesture to Command<br/>thumbs_up: MOVE_FORWARD<br/>open_palm: STOP<br/>point_left: TURN_LEFT<br/>point_right: TURN_RIGHT<br/>circle: SWAY"]
        HOLD["Ignore / Hold Safe State"]
        GATE -->|Yes| MAP
        GATE -->|No| HOLD
    end

    subgraph ACT["3. ACT — Robot Hardware"]
        ESP32["1x ESP32-WROOM-32<br/>Wi-Fi AP: KENNY-ESP32 (192.168.4.1)"]
        L298N["1x L298N Dual H-Bridge<br/>20 kHz 8-bit PWM (ENA/ENB + IN1-IN4)"]
        MOTORS["2x DC Brushless Motors<br/>Left & Right Differential Drive"]
        LIPO["1x 2S3P LiPo Battery Pack<br/>7.4V Nominal Power"]
        LIPO --> L298N
        ESP32 --> L298N --> MOTORS
    end

    YOLO --> GATE
    MAP -->|"Wi-Fi HTTP POST /api/command"| ESP32
```

---

## Repository Structure

```text
KENNY-Gesture-Control/
├── README.md                          # Main project overview (this file)
├── requirements.txt                   # Runtime & inference dependencies
├── requirements-training.txt          # Optional offline training dependencies
│
├── src/
│   ├── vision/                        # FastAPI server, YOLO detector, ESP32 Wi-Fi client, Web UI & Dataset Creator
│   ├── training/                      # Dataset preparation, YOLO11n-cls training, evaluation & YAML configs
│   ├── testing/                       # Automated unit & integration tests
│   └── robot/                         # ESP32 Wi-Fi HTTP + L298N firmware & Android Camera App
│
├── dataset/
│   ├── README.md                      # Dataset source, 5 classes, split counts, and access links
│   └── samples/                       # Representative sample images for all 5 gesture classes
│
├── models/
│   ├── README.md                      # Model card, architecture, and loading instructions
│   ├── best.pt                        # Trained YOLO11n-cls weights (gesture_captures_v4, 3.1 MB)
│   └── metadata.json                  # Training config, SHA-256 hashes, and summary metrics
│
├── results/
│   ├── README.md                      # Summary of Test 1 & Test 2 results
│   ├── test_1/                        # Test 1: Figure-8 Line Detection and Tracking
│   └── test_2/                        # Test 2: Hand Gesture Control Specialization (plots, metrics, confusion matrix)
│
└── demonstration/
    ├── README.md                      # Robot photos, CV outputs, Test 1 & Test 2 video links, SEE->DECIDE->ACT
    ├── cv_samples/                    # Sample gesture frames & validation prediction grids
    └── photos/                        # Completed robot hardware photographs
```

---

## Installation and Setup Instructions

### 1. Python Environment
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
# Optional for offline MediaPipe crop preparation:
pip install -r requirements-training.txt
```

### 2. Flash ESP32 Firmware
1. Open `src/robot/kenny_esp32_wifi/kenny_esp32_wifi.ino` in **Arduino IDE** with **ESP32 by Espressif Systems 3.x** (`ESP32 Dev Module`).
2. Wire the **ESP32** to the **L298N** (`ENA=32, IN1=23, IN2=13, ENB=27, IN3=19, IN4=4`) and connect the **2S3P LiPo battery** and **2 DC brushless motors** (common `GND`).
3. Upload the sketch. By default (`USE_AP_MODE = true`), the ESP32 broadcasts Wi-Fi AP **`KENNY-ESP32`** (password: **`kenny1234`**, IP: `http://192.168.4.1`).

---

## Instructions for Running the System

### A. Run Kenny Vision Lab & Gesture Control Server
```bash
cd src/vision
GESTURE_MODEL=../../models/best.pt uvicorn app.main:app --host 0.0.0.0 --port 8000
```
1. Connect your PC/phone to Wi-Fi **`KENNY-ESP32`** (`kenny1234`).
2. Open `http://127.0.0.1:8000/` in your browser.
3. Click **Ping** in the **ESP32 Wi-Fi Link** panel (`http://192.168.4.1`), verify motors with manual buttons, then click **Start camera** to control the robot with hand gestures.

### B. Capture New Gesture Data (Kenny-YOLO Dataset Creator)
Open `http://127.0.0.1:8000/dataset-creator` while the server is running, select a gesture class, and click **Start camera** to capture clean JPEGs + 21-landmark JSON annotations locally.

### C. Retrain the Model
```bash
python3 -m src.training.training.prepare_gesture_capture_dataset
python3 -m src.training.training.train --config src/training/configs/gesture_captures_v4.yaml --output-dir models
```

---

## Sample Results

### Held-Out Test Set Performance (`n = 375`, Overall Top-1 Accuracy = **96.80%**)

| Gesture Class | Precision | Recall | F1-Score | Support |
| --- | :---: | :---: | :---: | :---: |
| `circle` | **100.00%** | **100.00%** | **100.00%** | 75 |
| `open_palm` | **100.00%** | 88.00% | 93.62% | 75 |
| `point_left` | 88.10% | **98.67%** | 93.08% | 75 |
| `point_right` | **98.67%** | **98.67%** | **98.67%** | 75 |
| `thumbs_up` | **98.67%** | **98.67%** | **98.67%** | 75 |
| **Overall / Total** | **97.09%** | **96.80%** | **96.81%** | **375** |

| Training & Validation Curves | Confusion Matrix |
| :---: | :---: |
| ![Training Results](results/test_2/results.png) | ![Confusion Matrix](results/test_2/confusion_matrix.png) |

For full evaluation results, validation prediction grids, and demonstration evidence, see **[results/README.md](results/README.md)** and **[demonstration/README.md](demonstration/README.md)**.

---

## Related GitHub Repositories Used

This final submission consolidates and builds upon the following team repositories developed across the project lifecycle:

| Repository | Role / Contribution |
| --- | --- |
| [EruzaDev/KENNY-YOLO](https://github.com/EruzaDev/KENNY-YOLO) | Hand gesture recognition (`YOLO11n-cls`), MediaPipe hand gating, Kenny-YOLO Dataset Creator, FastAPI inference dashboard, Android `KennyCamera` APK, and ESP32 Wi-Fi HTTP + L298N firmware |
| [EruzaDev/CV-FP](https://github.com/EruzaDev/CV-FP) | Computer vision prototypes (ArUco fiducial guidance, black-tape floor-ROI detection, MobileNetV3-Small classifier, and mobile CV architecture) |
| [EruzaDev/Kenny---Automotive-self-driving-trash-can](https://github.com/EruzaDev/Kenny---Automotive-self-driving-trash-can) | Foundational KENNY autonomous robot platform and verified ESP32 + L298N motor wiring reference |
| [EruzaDev/KENNY-NEW-API](https://github.com/EruzaDev/KENNY-NEW-API) | Robot control & telemetry backend API iteration |
| [EruzaDev/Kenny-NEW-App](https://github.com/EruzaDev/Kenny-NEW-App) | Companion mobile/web frontend app iteration |

