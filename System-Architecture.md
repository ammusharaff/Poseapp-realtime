
# System Architecture

## Overview
PoseApp utilizes a **Client-Server** architecture bundled into a single desktop executable. 
- **Backend:** Python (FastAPI) handles hardware access, AI inference, and data processing.
- **Frontend:** React (SPA) handles the UI, visualization, and user controls.
- **Communication:** WebSocket (`ws://localhost:8000/pose/stream`) for real-time video/data streaming.

## 📦 Modules

### 1. Backend (`backend/src/poseapp/`)
* **`pose_engine.py`**: The core singleton class. Manages the OpenCV video capture, loads TFLite models (MoveNet/MediaPipe), and coordinates the analysis pipeline.
* **`main.py`**: FastAPI entry point. Manages WebSocket connections (`active_websockets`), serves static assets, and handles API endpoints (`/camera/start`, `/data/download`).
* **`data_models.py`**: Pydantic definitions for API contracts (Requests/Responses/FramePayloads).
* **`analysis/`**: Contains logic for `rep_detector.py` (zero-crossing logic) and `activity_rules.py` (scoring criteria).

### 2. Frontend (`frontend/src/`)
* **`usePoseWebSocket.jsx`**: Custom hook managing the WebSocket connection, reconnection logic, and incoming frame parsing.
* **`VideoFeed.jsx`**: Renders the Base64 MJPEG stream and draws HTML5 Canvas overlays (skeleton, angles).
* **`AnalyticsPanel.jsx`**: Uses `Chart.js` for real-time plotting and displays gait/rep metrics.

## 🔄 Data Flow
1. **Capture:** `OpenCV` reads a raw frame from the webcam.
2. **Inference:** Frame passed to `tflite_runtime` (MoveNet) or `mediapipe`.
3. **Analysis:** - Keypoints -> `angles.py` -> Raw Angles.
   - Raw Angles -> `AngleSmoother` -> Filtered Angles.
   - Filtered Angles -> `RepCycleDetector` -> Rep Events.
4. **Serialization:** Image encoded to JPEG (Base64). Metrics packed into JSON.
5. **Transport:** JSON sent via WebSocket to Frontend.
6. **Rendering:** Frontend decodes Base64 to `<img>` and updates React state.

## 🧵 Threading Model
* **Main Thread (Event Loop):** Handles FastAPI requests and WebSocket I/O.
* **Streaming Task (`asyncio.create_task`):** Runs the `streaming_loop`.
* **Executor (`ThreadPoolExecutor`):** Offloads the CPU-intensive `engine.process_frame()` (Inference + CV2 operations) to prevent blocking the event loop. This ensures the API remains responsive (e.g., for Stop requests) even under heavy load.

## ⚠️ Error Handling
* **Race Conditions:** The `stop_streaming` function uses an `asyncio.Event` or task awaiting pattern to ensure the inference loop has fully exited before releasing the OpenCV camera resource.
* **Model Switching:** Auto-recovery logic downgrades models (Thunder -> Lightning) if inference time exceeds thresholds (>80ms).