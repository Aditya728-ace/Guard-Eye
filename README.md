# 👁️ GuardEye

### AI-Powered Mobile Intruder Detection & Remote Alert System

An intelligent mobile surveillance application that transforms an Android smartphone into a real-time AI security camera. GuardEye uses on-device AI to detect human intrusions, capture photo evidence, and instantly notify the owner via Telegram—all without requiring dedicated CCTV hardware.

> ⚠️ **Project Size Notice**
>
> The complete project exceeds **2 GB**, including the Flutter source code, Android project, AI model, assets, and documentation. Due to GitHub's repository size limitations, the full project is hosted on Google Drive.

## 📥 Download Complete Project

**🔗 Google Drive:**  
**https://drive.google.com/drive/folders/1ns2I7-w48Ssw5ZbbHQqBdZ5iviivKlws?usp=sharing**

### Package Includes

- ✅ Complete Flutter Source Code
- ✅ Android Project
- ✅ TensorFlow Lite AI Model
- ✅ Assets & Resources
- ✅ Documentation
- ✅ Release APK (Optional)

> **Note:** The complete implementation can be downloaded from the Google Drive link above.

---

# 📖 Overview

Traditional surveillance systems often require expensive hardware, cloud subscriptions, and dedicated installation.

**GuardEye** provides an affordable AI-powered alternative by converting an Android smartphone into a smart surveillance device capable of detecting people in real time, capturing evidence, and notifying the owner instantly.

The application performs on-device inference using TensorFlow Lite, eliminating the need for continuous cloud processing while ensuring fast response times.

---

# ✨ Features

- 👁️ Real-Time Person Detection
- 📸 Automatic Evidence Capture
- 🔔 Instant Telegram Alerts
- 🤖 TensorFlow Lite AI Inference
- 📱 Flutter Mobile Application
- 💾 Local SQLite Alert Storage
- 📊 Detection Statistics Dashboard
- ⚙️ Configurable Detection Settings
- 📂 Alert History
- 🔄 Continuous Monitoring

---

# 🏗️ System Workflow

```text
Camera Feed
      │
      ▼
 Motion Detection
      │
      ▼
AI Person Detection
(TensorFlow Lite)
      │
      ▼
Capture Photo
      │
      ▼
Telegram Notification
      │
      ▼
Save Alert
(SQLite)
```

---

# 🏛️ System Architecture

```text
                    GuardEye

             Flutter Mobile App
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼

 Camera Feed     AI Detection     Telegram

      ▼              ▼              ▼

 Motion      TensorFlow Lite     Bot API

      ▼              ▼

   SQLite Database

      ▼

 Alert History Dashboard
```

---

# 🧠 Detection Pipeline

The application follows the following processing pipeline:

1. Open live camera feed.
2. Monitor motion continuously.
3. Trigger AI inference only when movement is detected.
4. Detect human presence using TensorFlow Lite.
5. Capture image automatically.
6. Send Telegram alert with timestamp.
7. Store alert locally in SQLite.
8. Display alert history and statistics.

---

# 📂 Project Structure

```text
GuardEye/

├── lib/
│   ├── screens/
│   ├── services/
│   ├── models/
│   ├── widgets/
│   └── main.dart
│
├── assets/
│   └── models/
│
├── android/
├── pubspec.yaml
└── README.md
```

---

# 📊 Core Features

| Feature | Description |
|----------|-------------|
| AI Detection | Detects people using TensorFlow Lite |
| Motion Trigger | Runs inference only after motion |
| Telegram Alerts | Sends captured images instantly |
| SQLite Database | Stores detection history locally |
| Dashboard | Displays total and daily alerts |
| Settings | Configure sensitivity and notifications |

---

# 💻 Technology Stack

| Technology | Purpose |
|------------|---------|
| Flutter | Mobile Application |
| Dart | Programming Language |
| TensorFlow Lite | AI Person Detection |
| SQLite | Local Database |
| Telegram Bot API | Remote Notifications |
| Android Camera API | Camera Streaming |

---

# 🚀 Installation

Clone the repository.

```bash
git clone https://github.com/<your-username>/GuardEye.git
```

Install dependencies.

```bash
flutter pub get
```

Download the TensorFlow Lite model.

```
assets/models/ssd_mobilenet.tflite
```

Run the application.

```bash
flutter run
```

Build release APK.

```bash
flutter build apk --release
```

---

# 📱 Application Modules

### 🖥️ Monitor

- Live camera feed
- Real-time detection
- Detection status
- Alert statistics

### 📂 History

- Alert timeline
- Captured images
- Date and time
- Local SQLite storage

### ⚙️ Settings

- Telegram configuration
- Camera selection
- Detection sensitivity
- Notification testing

---

# 📸 Screenshots

> Add application screenshots here.

| Monitor | History | Settings |
|---------|----------|----------|
| *(Screenshot)* | *(Screenshot)* | *(Screenshot)* |

---

# 🎯 Key Highlights

- ✅ Fully Offline AI Detection
- ✅ No Cloud Inference Required
- ✅ Low-Cost Surveillance Solution
- ✅ Real-Time Telegram Notifications
- ✅ Local Alert Storage
- ✅ Easy Android Deployment

---

# 🚀 Future Enhancements

- YOLOv8 Nano Integration
- Multi-Person Tracking
- Face Recognition
- Cloud Backup
- Live Video Streaming
- Push Notifications
- Web Dashboard
- Multi-Camera Support

---

# 📄 Research Publication

**Burglar Detection using ML-Trained Microcomputer and Camera Sensors**

Published in **IJMRSET**

Link - https://www.ijmrset.com/upload/14_Burglar%20Detection%20using%20ML-Trained%20Micro%20Computer%20and%20Camera%20Sensors.pdf

---

# 👨‍💻 Author

**Aditya Jayant Ahirrao**

📧 Email: ahirraoaditya728@gmail.com

💻 GitHub: https://github.com/Aditya728-ace

🔗 LinkedIn: https://www.linkedin.com/in/aditya-ahirrao-733b6026b/

---

## ⭐ Support

If you found this project interesting, consider giving the repository a **Star ⭐**.

It helps others discover the project and supports future development.
