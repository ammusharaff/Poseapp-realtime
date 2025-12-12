# PoseApp - Real-Time Biomechanical Analysis & Pose Estimation

**PoseApp** is a cross-platform, full-stack desktop application designed for real-time human pose estimation, gait analysis, and guided exercise scoring. It leverages **FastAPI** for high-performance inference (MoveNet/MediaPipe) and **React** for a responsive, interactive visualization.

![PoseApp Screenshot](frontend/public/screenshot_placeholder.png)

## 🚀 Key Features

* **Dual AI Backends:**
    * **MoveNet (Lightning/Thunder):** High-speed, accurate full-body tracking.
    * **MediaPipe Holistic:** Detailed full-body tracking including 21-point hand landmarks.
* **Real-Time Analytics:**
    * **Live Joint Angles:** Calculates Flexion, Abduction, and Tilt angles instantly.
    * **Gait Metrics:** Tracks Cadence (spm), Step Time (L/R), and Symmetry Index during freestyle walking.
* **Modes of Operation:**
    * **Freestyle Mode:** For general motion and gait analysis.
    * **Guided Mode:** Automated repetition counting, phase tracking, and form scoring for exercises like Squats and Arm Abductions.
* **Session Management:**
    * **Auto-Recording:** Automatically saves session video feeds to MP4 (configurable).
    * **Data Export:** One-click export of raw keypoints, angle logs (CSV), and session summaries (JSON).
* **Privacy-First:** Fully offline operation. No data is sent to the cloud.

---

## 🏗️ System Architecture

The application follows a decoupled **Client-Server** architecture bundled into a single executable:

* **Backend (Python 3.10+):**
    * **FastAPI:** Serves the API and manages the WebSocket stream.
    * **OpenCV:** Handles camera I/O and frame processing.
    * **TensorFlow Lite / MediaPipe:** Performs on-device inference.
    * **Engine:** A threaded `PoseEngine` ensures heavy ML tasks do not block the UI.
* **Frontend (React + Vite):**
    * **WebSocket:** Receives high-frequency JSON/Base64 payloads (~30 FPS).
    * **HTML5 Canvas:** Renders video frames and vector overlays (skeletons, angles).
    * **Chart.js:** Visualizes live angle data.

---

## 🛠️ Development Setup

Follow these steps to run the application in **Development Mode** (source code).

### Prerequisites
* **Python 3.10**
* **Node.js v18+** (v20 recommended)
* **Webcam**

### 1. Backend Setup
```bash
# 1. Navigate to backend directory
cd backend

# 2. Create Virtual Environment
python3 -m venv .venv
source .venv/bin/activate   # Linux/macOS
# .venv\Scripts\activate    # Windows

# 3. Install Python Dependencies
pip install -r requirements.txt

# 4. Download Models (Crucial Step!)
# Ensure the following files are present in backend/src/models/:
# - MoveNet_Lightning.tflite
# - MoveNet_Thunder.tflite
# - holistic.tflite (dummy or actual file)
````

### 2\. Frontend Setup

```bash
# 1. Navigate to frontend directory
cd frontend

# 2. Install Node Dependencies
npm install
```

### 3\. Running in Dev Mode

You need two terminal windows running simultaneously.

**Terminal 1 (Backend):**

```bash
cd backend
source .venv/bin/activate
uvicorn app.main:app --reload
```

*Server starts at `http://127.0.0.1:8000`*

**Terminal 2 (Frontend):**

```bash
cd frontend
npm run dev
```

*Client opens at `http://localhost:5173`*

-----

## 📦 Running Packaged Binaries

### 🐧 Linux (AppImage)

We provide a standalone AppImage for Fedora, Ubuntu, and Debian.

1.  **Download:** `PoseApp-x86_64.AppImage`
2.  **Make Executable:**
    ```bash
    chmod +x PoseApp-x86_64.AppImage
    ```
3.  **Run:**
    ```bash
    ./PoseApp-x86_64.AppImage
    ```
    *The application will automatically launch your default web browser connecting to the internal server.*

### 🪟 Windows (.exe)

1.  **Download:** `PoseApp.exe`
2.  **Run:** Double-click the executable.
3.  **Note:** A console window may appear (keeping the server alive); do not close it until you are finished. The UI will open in your browser.

-----

## 🔨 Building from Source

If you want to package the application yourself:

### 1\. Build for Linux (AppImage)

**Requirements:** Linux environment (Fedora/Ubuntu), `pyinstaller`, `wget`.

```bash
# From the project root
chmod +x package_app.sh
./package_app.sh
```

*Output:* `PoseApp-x86_64.AppImage`

### 2\. Build for Windows (.exe)

**Requirements:** Windows environment, Python 3.10, Node.js.

1.  **Build Frontend:**
    ```cmd
    cd frontend
    npm run build
    cd ..
    ```
2.  **Freeze Backend:**
    ```cmd
    cd backend
    .venv\Scripts\activate
    pyinstaller --clean --noconfirm poseapp.spec
    ```

*Output:* `dist\poseapp.exe`

-----

## 📖 User Guide

### 1\. Getting Started

  * Launch the app.
  * **Grant Permissions:** Allow the browser to access your local server (if prompted).
  * **Positioning:** Stand **3-4 feet away** from the camera. Ensure your **head, hands, and hips** are visible.

### 2\. Using the Controls

  * **START/STOP:** Begins or ends the camera session.
  * **Model:**
      * **MoveNet:** Best for fast, full-body movements. Auto-selects Lightning (\>25 FPS) or Thunder (\<25 FPS).
      * **MediaPipe:** Best for detailed hand/finger analysis.
  * **FPS Slider:** Limit the processing framerate to save CPU/Battery.

### 3\. Analytics Modes

  * **Freestyle:** Simply walk or move. Watch the **Gait Metrics** (Cadence, Symmetry) update in real-time.
  * **Guided:**
    1.  Select an Activity (e.g., **Squat**).
    2.  Follow the **Guide GIF** on the right panel.
    3.  Perform the rep. The app will count **"Good Reps"** (Green) or flag errors (Red).

### 4\. Exporting Data

  * Click **Stop Session**.
  * Click **Export Data**.
  * Navigate to the `sessions` folder next to your application executable (or in `~/PoseApp/sessions`) to find:
      * `angles.csv` (Time-series data)
      * `summary.json` (Session report)
      * `session_recording.mp4` (Video replay)

-----

## 📂 Project Structure

```text
PoseApp/
├── backend/
│   ├── app/main.py            # FastAPI Entry Point
│   ├── src/
│   │   ├── poseapp/
│   │   │   ├── pose_engine.py # Core Computer Vision Loop
│   │   │   ├── geometry/      # Angle Calculations
│   │   │   ├── analysis/      # Rep Counting Logic
│   │   │   └── gait/          # Gait Metrics
│   │   ├── models/            # TFLite Model Files
│   │   └── assets/            # Guide GIFs
├── frontend/                  # React Application
│   ├── src/
│   │   ├── components/        # UI Components (VideoFeed, Panels)
│   │   ├── hooks/             # WebSocket Logic
│   │   └── App.jsx            # Main Layout
├── poseapp.spec               # PyInstaller Configuration
└── package_app.sh             # Linux Build Script
```

## 📜 License & Compliance

  * **MoveNet:** Apache 2.0 (Google)
  * **MediaPipe:** Apache 2.0 (Google)
  * **OpenCV:** Apache 2.0
  * **React:** MIT