
# 🏋️ RepSense — AI-Powered Squat Counter

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-green?style=for-the-badge&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Pose_Detection-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active_Development-0077FF?style=for-the-badge)

**An AI-powered real-time squat counter using computer vision and human pose estimation.**

Track your squat repetitions using just your webcam — no wearable devices required.

</div>

---

## 🚀 Overview

RepSense is a beginner-friendly computer vision project that detects human body landmarks through a webcam and automatically counts squat repetitions.

Built using Python, OpenCV and MediaPipe Pose, the application analyzes body positioning and knee angles to identify squat movements.

The goal is to explore how AI and computer vision can be applied to fitness tracking and workout analytics.

## ✨ Key Features

- 🎥 Real-time webcam-based body tracking.
- 🦴 Human pose estimation using MediaPipe.
- 📐 Knee-angle calculation for squat movement detection.
- 🔢 Automatic squat repetition counting.
- 🖥️ Live camera feedback.
- ⚙️ Adjustable camera index and squat angle thresholds.
- 💻 Runs locally without requiring wearable devices.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Webcam capture and image processing |
| MediaPipe Pose | Human body landmark detection |
| NumPy | Numerical calculations |

## ⚙️ How It Works

1. Captures live video through the webcam.
2. Detects body landmarks using MediaPipe Pose.
3. Identifies the hip, knee and ankle positions.
4. Calculates the knee angle.
5. Detects the downward squat movement.
6. Counts a repetition when the user returns to the standing position.

## 📂 Project Structure

```text
RepSense/
│
├── app.py
├── requirements.txt
├── README.md
└── .venv/
```

## 💻 Installation & Setup

### Requirements

- Python 3.10 or 3.11
- Laptop or desktop webcam
- Windows, macOS or Linux

### 1. Clone the repository

```bash
git clone https://github.com/Arjunjai18/RepSense.git
cd RepSense
```

### 2. Create a virtual environment

**Windows:**

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

A webcam window should open. Stand sideways to the camera with your full body visible.

Press `q` to quit.

## 📸 Usage Guidelines

- Position your webcam approximately at hip height.
- Keep your full body visible.
- Stand sideways to the camera.
- Perform controlled squats.
- Return to a standing position to complete each repetition.

The current implementation uses the left hip, left knee and left ankle landmarks.

## 🔧 Troubleshooting

**Webcam not opening?**
- Close other applications using the camera.
- Try changing `CAMERA_INDEX = 0` to `CAMERA_INDEX = 1` in `app.py`.

**Installation errors?**
- Verify Python 3.11 (64-bit) is installed.
- Activate your virtual environment.
- Install dependencies from `requirements.txt`.

**Pose detection issues?**
- Improve lighting.
- Keep your body fully visible.
- Adjust the camera position.

## 🔮 Future Improvements

- [ ] Real-time squat form analysis.
- [ ] Rep and set tracking dashboard.
- [ ] Workout history and analytics.
- [ ] Support for both left and right body landmarks.
- [ ] Additional exercise recognition.
- [ ] Personalized workout tracking.

## ⚠️ Disclaimer

RepSense is an educational learning prototype, not a medical or professional coaching device. Its angle thresholds may require adjustment based on camera placement, body proportions and squat technique. Exercise in a safe environment and stop if you experience pain.

---

<div align="center">

**Built with Python, Computer Vision & AI.**

⭐ If you find this project interesting, consider giving it a star!

</div>
