# OBJECTIQ — AI-Powered Intelligent Surveillance System

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-blue?logo=python\&logoColor=white)" alt="Python" />   \<img src="[https://img.shields.io/badge/YOLOv8-Object%20Detection-purple](https://img.shields.io/badge/YOLOv8-Object%20Detection-purple)" alt="YOLOv8" />   \<img src="[https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv&logoColor=white](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv\&logoColor=white)" alt="OpenCV" />   \<img src="[https://img.shields.io/badge/DeepSORT-Object%20Tracking-orange](https://img.shields.io/badge/DeepSORT-Object%20Tracking-orange)" alt="DeepSORT" />   \<img src="[https://img.shields.io/badge/Flask-Web%20Dashboard-black?logo=flask](https://img.shields.io/badge/Flask-Web%20Dashboard-black?logo=flask)" alt="Flask" />   \<img src="[https://img.shields.io/badge/MongoDB-Atlas-green?logo=mongodb&logoColor=white](https://img.shields.io/badge/MongoDB-Atlas-green?logo=mongodb\&logoColor=white)" alt="MongoDB" />   \<img src="[https://img.shields.io/badge/Arduino-Hardware%20Integration-00979D?logo=arduino&logoColor=white](https://img.shields.io/badge/Arduino-Hardware%20Integration-00979D?logo=arduino\&logoColor=white)" alt="Arduino" />   \<img src="[https://img.shields.io/badge/Research-Published-success](https://img.shields.io/badge/Research-Published-success)" alt="Research Published" />   \<img src="[https://img.shields.io/badge/License-MIT-yellow.svg](https://img.shields.io/badge/License-MIT-yellow.svg)" alt="MIT License" /> \</p>

\<p align="center">   \<b>See Beyond the Camera. Understand What Happens.\</b> \</p>

\<p align="center">   An AI-powered intelligent surveillance platform that combines real-time object detection, multi-object tracking, crowd analytics, threat monitoring, automated notifications, and hardware integration to make video surveillance smarter and more responsive. \</p>

\<p align="center">   \<a href="#-overview">Overview\</a> •   \<a href="#-features">Features\</a> •   \<a href="#-architecture">Architecture\</a> •   \<a href="#-installation">Installation\</a> •   \<a href="#-research-publication">Research\</a> •   \<a href="#-author">Author\</a> \</p>


---

## 📌 Overview

**OBJECTIQ** is an AI-powered smart surveillance system designed to enhance traditional video monitoring through intelligent computer vision and automated event analysis.

Traditional CCTV systems primarily depend on human operators to continuously observe camera feeds. This approach can make it difficult to identify important events consistently, particularly when multiple cameras are involved.

OBJECTIQ addresses this challenge by integrating **YOLOv8, OpenCV, DeepSORT, Flask, MongoDB Atlas, and Arduino UNO** into an intelligent surveillance framework.

The system analyzes video streams, detects humans and weapons, tracks detected objects, monitors crowd activity, captures important detection events, and provides automated notifications through an interactive web dashboard.

It is designed to support surveillance monitoring in environments such as:

- Educational institutions and campuses
- Shopping malls and commercial buildings
- Public spaces and transportation facilities
- Offices and industrial environments
- Restricted-access areas

> **Our vision:** Transform conventional camera monitoring into intelligent, event-driven surveillance.

## ✨ Key Features

| Feature                   | Description                                                            |
| ------------------------- | ---------------------------------------------------------------------- |
| 🎯 Real-Time Detection    | Detects supported objects using YOLOv8.                                |
| 👤 Human Detection        | Identifies people appearing in video streams.                          |
| 🔫 Weapon Detection       | Identifies supported weapon categories.                                |
| 🔄 Object Tracking        | Tracks detected objects using DeepSORT.                                |
| 👥 Crowd Counting         | Monitors the number of detected people.                                |
| 🔥 Heatmap Analytics      | Visualizes spatial activity and crowd distribution.                    |
| 📹 Multiple Video Sources | Supports webcam, CCTV/IP camera streams and recorded videos.           |
| 🚨 Automated Alerts       | Generates alerts for configured detection events.                      |
| 📧 Email Notifications    | Sends notifications with captured detection snapshots.                 |
| 📸 Snapshot Capture       | Saves important detection frames for review.                           |
| ☁️ Cloud Database         | Stores detection and event information using MongoDB Atlas.            |
| 📊 Live Dashboard         | Displays video feeds, statistics, detection results and alert history. |
| 🔌 Hardware Integration   | Supports Arduino UNO-based alert mechanisms.                           |
| 📄 Report Generation      | Supports PDF and CSV reporting.                                        |

## 🧠 How OBJECTIQ Works

OBJECTIQ follows a computer vision pipeline that transforms raw video input into actionable monitoring information.

### Detection Workflow

```mermaid
flowchart TD
    A["📹 Video Input"] --> B["OpenCV Video Acquisition"]
    B --> C["Frame Preprocessing"]
    C --> D["YOLOv8 Object Detection"]
    D --> E["Human & Weapon Identification"]
    E --> F["DeepSORT Object Tracking"]
    F --> G["Crowd Analytics & Event Analysis"]
    G --> H["Detection Event"]
    H --> I["Snapshot Capture"]
    H --> J["MongoDB Atlas"]
    H --> K["Email Notification"]
    H --> L["Arduino Hardware Alert"]
    J --> M["Flask Web Dashboard"]
    I --> M
    G --> M
```

### Processing Stages

1. **Video Acquisition:** OpenCV receives frames from a webcam, CCTV/IP camera or recorded video.
2. **Frame Preprocessing:** Frames are prepared for object detection.
3. **Object Detection:** YOLOv8 identifies supported objects and generates detection results.
4. **Object Tracking:** DeepSORT associates detections across frames and maintains tracking identities.
5. **Crowd Analytics:** The system analyzes detected people and generates crowd-related visualizations.
6. **Event Processing:** Configured detection conditions trigger event handling.
7. **Alert Generation:** Snapshots, email notifications and hardware alerts can be generated.
8. **Data Storage:** Detection and event information is stored in MongoDB Atlas.
9. **Dashboard Visualization:** Flask presents monitoring information and system statistics.

## 🏗️ System Architecture

OBJECTIQ is organized into interconnected software, database, visualization and hardware components.

```mermaid
flowchart TB
    subgraph INPUT["Video Input Layer"]
        A["Webcam"]
        B["CCTV / IP Camera"]
        C["Recorded Video"]
    end

    subgraph AI["AI Processing Layer"]
        D["OpenCV"]
        E["YOLOv8"]
        F["DeepSORT"]
        G["Crowd Analytics"]
    end

    subgraph APP["Application Layer"]
        H["Python Backend"]
        I["Flask Dashboard"]
        J["Flask-SocketIO"]
    end

    subgraph SERVICES["Services & Storage"]
        K["MongoDB Atlas"]
        L["Email Alerts"]
        M["Snapshots & Reports"]
    end

    subgraph HARDWARE["Hardware Layer"]
        N["Arduino UNO"]
        O["Alert Devices"]
    end

    INPUT --> D --> E --> F --> G --> H
    H --> I
    H --> J
    H --> K
    H --> L
    H --> M
    H --> N --> O
```

## 🛠️ Technology Stack

| Technology     | Purpose                                |
| -------------- | -------------------------------------- |
| Python         | Core application and processing logic  |
| YOLOv8         | AI-powered object detection            |
| OpenCV         | Video acquisition and image processing |
| DeepSORT       | Multi-object tracking                  |
| Flask          | Web application and dashboard          |
| Flask-SocketIO | Real-time communication                |
| MongoDB Atlas  | Cloud database                         |
| PyMongo        | MongoDB connectivity                   |
| NumPy          | Numerical operations                   |
| Matplotlib     | Data visualization and heatmaps        |
| Arduino UNO    | Hardware alert integration             |
| ReportLab      | PDF report generation                  |
| PyYAML         | Configuration management               |
| Pytest         | Testing framework                      |

## 📂 Project Structure

```text
Object_IQ/
│
├── Hardware/
│   └── run_with_hardware.py
│
├── config/
│   ├── config.yaml
│   └── objects.yaml
│
├── data/
│   └── logs/
│
├── src/
│   └── run_dashboard.py
│
├── tests/
│
├── LICENSE
├── README.md
└── requirements.txt
```

*Note: The structure above highlights the main repository components. Refer to the source directory for the complete implementation.*

## 🚀 Installation

Follow these steps to run OBJECTIQ locally.

### 1. Clone the repository

```bash
git clone https://github.com/CsWithAk/Object_IQ.git
```

```bash
cd Object_IQ
```

### 2. Create a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**

```cmd
python -m venv venv
venv\Scripts\activate.bat
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure the application

Open the `config/` directory.

**`config/config.yaml`**

Configure the application settings, including:

- Camera/video source
- MongoDB Atlas connection
- Email notification settings
- Other application parameters

**`config/objects.yaml`**

Customize the target object categories and detection rules supported by the application.

Make sure your database and email credentials are configured securely before starting the system.

### 5. Run the software-only version

From the project root:

```bash
cd src
python run_dashboard.py
```

Open the local dashboard at the address and port displayed by the application.

### 6. Run the complete system with hardware

From the project root, use a separate terminal with the virtual environment activated:

```bash
python Hardware/run_with_hardware.py
```

Make sure the Arduino hardware and required connections are configured before running the hardware-enabled version.

## ⚙️ Configuration Guide

| File                  | Responsibility                                                |
| --------------------- | ------------------------------------------------------------- |
| `config/config.yaml`  | General application, camera, database and email configuration |
| `config/objects.yaml` | Target object categories and detection rules                  |
| `requirements.txt`    | Python dependencies                                           |

**Security recommendations:**

- Never commit MongoDB connection strings or email credentials.
- Use environment variables or other secure credential management.
- Restrict access to stored surveillance snapshots and event logs.
- Use authorized camera feeds and obtain appropriate permissions.

## 📊 Dashboard Capabilities

The web dashboard provides a centralized interface for monitoring surveillance activity.

Its documented capabilities include:

- Live video feed with detection overlays
- Real-time detection statistics
- Crowd-count information
- Heatmap visualization
- Detection and alert history
- Responsive dashboard interface

## 🔬 Research Publication

OBJECTIQ is also supported by a published research paper describing its proposed architecture, implementation and intelligent surveillance approach.

\<p align="center">   \<b>AI-powered Smart Surveillance System for Human and Weapon Detection System\</b> \</p>

\<p align="center">   Published in the International Journal of Scientific Research in Engineering and Management (IJSREM) \</p>

**Publication Details**

| Field          | Information                                                  |
| -------------- | ------------------------------------------------------------ |
| Author         | Amit Kumar                                                   |
| Co-author      | Dr. Renu Bagoria                                             |
| Institution    | Jagannath University Jaipur                                  |
| Journal        | IJSREM                                                       |
| Volume / Issue | Volume 10, Issue 06                                          |
| Publication    | June 2026                                                    |
| Pages          | 1–20                                                         |
| Paper ID       | IJSREM65287                                                  |
| DOI            | [10.55041/IJSREM65287](https://doi.org/10.55041/IJSREM65287) |

📖 **Read the Full Research Paper:**
[AI-powered Smart Surveillance System for Human and Weapon Detection System](https://ijsrem.com/download/ai-powered-smart-surveillance-system-for-human-and-weapon-detection-system)

The research discusses:

- YOLOv8-based human and weapon detection.
- Intelligent video surveillance and event monitoring.
- Deep learning and computer vision integration.
- Crowd counting and activity monitoring.
- Automated email and hardware alerts.
- Cloud-based storage and dashboard visualization.

## 🧪 Testing

The repository includes a `tests/` directory and uses Pytest as its testing framework.

Run the available tests using:

```bash
pytest -v
```

For test coverage:

```bash
pytest --cov=src --cov-report=term-missing
```

## ⚠️ Limitations & Considerations

OBJECTIQ is an intelligent surveillance prototype and should be used as a decision-support tool rather than an autonomous security authority.

Potential operational limitations include:

- Detection quality depends on camera resolution, lighting and video quality.
- Small, obscured or partially visible objects may be missed.
- Crowded scenes and occlusion can affect object tracking.
- Real-time performance depends on the available hardware.
- False detections may occur and should be reviewed by authorized personnel.
- Hardware functionality depends on correct device configuration.

**Human verification is essential before taking any security-related action.**

## 🔮 Future Enhancements

Potential directions for further development include:

- Advanced anomaly and suspicious-activity detection.
- Improved object tracking and re-identification.
- Multi-camera centralized monitoring.
- Mobile-based alert notifications.
- Edge AI optimization for resource-constrained devices.
- Advanced analytics and customizable event reports.
- Enhanced hardware and IoT integration.

## 🤝 Contributing

Contributions, suggestions and improvements are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a pull request.

```bash
git checkout -b feature/your-feature
git commit -m "Add: your feature description"
git push origin feature/your-feature
```

For major changes, open an issue first to discuss your proposed improvements.

## 📜 License

This project is distributed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

\<p align="center">   \<b>Amit Kumar\</b>\<br/>   Computer Science & Engineering\<br/>   AI • Computer Vision • Software Development \</p>

\<p align="center">   \<a href="[https://github.com/CsWithAk](https://github.com/CsWithAk)">     \<img src="[https://img.shields.io/badge/GitHub-CsWithAk-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-CsWithAk-181717?style=for-the-badge\&logo=github)" />   \</a>   \<a href="[https://www.linkedin.com/in/cswithak/](https://www.linkedin.com/in/cswithak/)">     \<img src="[https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge\&logo=linkedin)" />   \</a>   \<a href="[https://www.researchgate.net/profile/Amit-Kumar-xxxx](https://www.researchgate.net/profile/Amit-Kumar-xxxx)">     \<img src="[https://img.shields.io/badge/Research-Publication-00CCBB?style=for-the-badge](https://img.shields.io/badge/Research-Publication-00CCBB?style=for-the-badge)" />   \</a> \</p>

---

\<p align="center">
&#x20; \<b>OBJECTIQ — Making Surveillance Intelligent, One Frame at a Time.\</b>
&#x20; \<br/>
&#x20; If you find this project interesting, consider giving it a ⭐ on GitHub!
\</p>











<!-- # Object_IQ 🚀

**Advanced Real-Time Object Detection & Intelligence System**

A powerful YOLOv8-based surveillance system with DeepSORT tracking, crowd analytics, weapon detection, and live web dashboard.

---

## ✨ Features

- Real-time Object Detection (YOLOv8)
- DeepSORT Multi-Object Tracking
- Crowd Counting + Heatmap
- Weapon/Suspicious Object Detection
- Live Web Dashboard
- MongoDB Atlas Storage
- Email Notifications
- Snapshot Capture
- Hardware (Arduino) Ready

---

## 🚀 How to Run on Your Local System (After Cloning)

### Step-by-Step Guide:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/CsWithAk/Object_IQ.git
   cd Object_IQ

2. **Create Virtual Environment (Strongly Recommended)**
   ```bash
   python -m venv venv

   # Windows
   venv\Scripts\activate

   # Linux / macOS
   source venv/bin/activate
   
3. Install Dependencies
   ```bash
   pip install -r requirements.txt

4. Configure the Project
	Copy config/config.yaml and update:
	Camera source (0 for webcam)
	MongoDB connection string
	Email credentials (use App Password for Gmail)

	Customize config/objects.yaml as needed.

5. run only Software
   ```bash
   cd src
   python run_dashboard.py

6. run full system (software + hardware)
   ```bash
   cd Hardware
   python run_with_hardware.py
	
7. project Structure



**Dashboard Features**
```bash
Live video feed with detections
Real-time statistics and crowd count
Heatmap visualization
Alert history
Responsive design

**Note:**

A. Configuration Guide

config/config.yaml → General settings, camera, database, email
config/objects.yaml → Target objects & custom rules
  
B. Troubleshooting
    Common Issues:

Camera not opening → Change camera.source to 0 or correct RTSP URL
MongoDB connection failed → Check your connection string
Email not working → Use Gmail App Password (not normal password)
Port already in use → Change dashboard port in run_dashboard.py



**Contributing**
Contributions are welcome! Feel free to open issues or submit pull requests. -->
