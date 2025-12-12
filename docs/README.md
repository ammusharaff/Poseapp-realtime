# PoseApp - Offline Pose Estimation & Analysis

A cross-platform, offline desktop application for real-time pose estimation, gait analysis, and guided movement tracking. Built with **Python (FastAPI)** and **React**.

## 🚀 Quick Start

### Prerequisites
- **OS:** Linux (Fedora/Ubuntu preferred) or Windows 10/11.
- **Hardware:** Webcam required. CPU-only inference supported (GPU optional).
- **Dependencies:** Python 3.10+, Node.js 18+.

### 1. Build & Run (Source)

**Backend Setup:**
```bash
cd backend
python -m venv .venv
# Linux/Mac:
source .venv/bin/activate
# Windows:
.venv\Scripts\activate

pip install -r requirements.txt
````

**Frontend Setup:**

```bash
cd frontend
npm install
npm run build
```

**Run Development Mode:**

1.  Start Backend: `uvicorn app.main:app --reload`
2.  Start Frontend: `npm run dev` (or serve `dist/` statically)

### 2\. Packaging

#### 🐧 Linux (AppImage)

To create a standalone portable executable:

```bash
chmod +x package_app.sh
./package_app.sh
```

Output: `PoseApp-x86_64.AppImage`

#### 🪟 Windows (.exe)

To create a standalone executable on Windows:

1.  Ensure requirements are installed:
    ```powershell
    pip install pyinstaller
    ```
2.  Build using the spec file:
    ```powershell
    # Run from the project root
    pyinstaller --clean --noconfirm poseapp.spec
    ```
3.  The executable will be located at:
    `dist\poseapp\poseapp.exe`

-----

## 🏃 Run Instructions

**Linux:**

```bash
chmod +x PoseApp-x86_64.AppImage
./PoseApp-x86_64.AppImage
```

**Windows:**
Navigate to the `dist\poseapp` folder and double-click **`poseapp.exe`**.

  * *Note:* You can create a shortcut to this `.exe` on your desktop for easy access.

**MacOS (Optional):**
If running an unsigned build on macOS, you may need to right-click the app and select **Open** to bypass Gatekeeper.

-----

## 📐 Conventions & Metrics

**Anatomical Conventions:**
Joint angles follow the standards defined by **Norkin & White** [Measurement of Joint Motion: A Guide to Goniometry].

  - **Flexion/Extension:** Measured relative to the anatomical position (0°).
  - **2D Assumption:** Angles are projected onto the camera plane. Please ensure the subject is orthogonal to the camera view (sagittal/frontal) for accuracy.

**Gait Metrics Note:**
Gait parameters (Step Length, Vertical Excursion) are **relative units** derived from pixel measurements normalized by hip width. They represent symmetry and cadence patterns rather than absolute metric distances unless a calibration scale is provided.

-----

## 🛠 Troubleshooting

  * **Crash on Stop:** Ensure you wait for the "Session Complete" modal before closing the app.
  * **Low FPS:** Switch the Model to "MoveNet (Auto)" or explicitly "MoveNet Lightning" in the toolbar.
  * **Webcam Error:** Ensure no other application (Zoom/Teams) is using the camera.
