# AI Dashcam 
# 👁️ AI Dashcam System: Real-time ADAS & DMS

This repository hosts an Artificial Intelligence project focused on enhancing vehicle safety and driver awareness using a standard dashboard camera setup and real-time computer vision.

## Project Goal

To develop a robust system that uses machine learning algorithms (like YOLO or SSD) to analyze both the road view (ADAS) and the driver's state (DMS) in real-time, providing immediate safety alerts.

## Key AI-Powered Features

### 1. Advanced Driver Assistance Systems (ADAS)
Analyzes the road ahead to prevent forward collisions. 
* **Forward Collision Warning (FCW):** Detects vehicles ahead and calculates the Time-to-Collision (TTC), alerting the driver if a rear-end crash is imminent due to closing distance.
* **Lane Departure Warning (LDW):** Monitors lane markings and alerts the driver if the vehicle drifts out of its lane without an explicit turn signal.
* **Traffic Sign Recognition:** Identifies speed limit signs, stop signs, and other important road indicators.

### 2. Driver Monitoring Systems (DMS)
Analyzes the driver's face and actions to combat distracted driving.
* **Distraction Detection:** Identifies behaviors like cell phone use, smoking, or turning away from the road.
* **Fatigue/Drowsiness Detection:** Monitors eye closure (PER: Eye Aspect Ratio) and yawning frequency to detect signs of driver fatigue, triggering an audible alert.

## 🛠 Technology Stack

* **Programming Language:** Python 3.x
* **Computer Vision:** OpenCV
* **AI/ML Framework:** PyTorch / TensorFlow (using models like YOLO or EfficientDet)
* **Edge Deployment:** Designed for deployment on embedded systems (e.g., Raspberry Pi, Jetson Nano) for on-device processing.

## Getting Started

### Prerequisites

1.  Python 3.x installed.
2.  A large dataset of annotated road and driver footage for model training (if you intend to train your own model).

### Installation and Setup

1.  Clone the repository:
    ```bash
    git clone [https://github.com/YourUsername/AI-Dashcam-System.git](https://github.com/YourUsername/AI-Dashcam-System.git)
    cd AI-Dashcam-System
    ```
2.  Install required Python packages:
    ```bash
    pip install -r requirements.txt
    ```

### Running the System

To run the real-time analysis on a video file or live camera feed:

```bash
python src/main_dashcam_app.py --source /path/to/video.mp4 
# OR
python src/main_dashcam_app.py --source 0  # For live camera feed (if supported)

