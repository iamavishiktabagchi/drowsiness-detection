# 😴 Drowsiness Detection System using OpenCV & MediaPipe

A real-time Driver Drowsiness Detection System that uses facial landmarks to monitor eye closure and yawning behavior. The system triggers alerts when signs of fatigue are detected, helping prevent accidents.

## 🚀 Features
#### 👁️ Eye Closure Detection using Eye Aspect Ratio (EAR)
#### 😮 Yawn Detection using Mouth Aspect Ratio (MAR)
#### 🔊 Smart Alert System
#### Continuous alarm when eyes remain closed
## One-time alert when yawning is detected
#### 🎥 Real-time webcam monitoring
#### ⚡ Fast and lightweight (no heavy ML model required)
## 🧠 Technologies Used
#### OpenCV – video capture and visualization
#### MediaPipe – facial landmark detection
#### (NumPy, threading, platform)
## 📌 How It Works
#### 🔹 Eye Aspect Ratio (EAR)
Measures eye openness using 6 facial landmarks
If EAR drops below a threshold for a sustained time → Drowsiness Alert ⚠🔴
#### 🔹 Mouth Aspect Ratio (MAR)
Measures mouth opening
If MAR stays high for longer duration →  Yawn Detected⚠🔴
