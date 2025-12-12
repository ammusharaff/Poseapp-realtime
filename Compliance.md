# Compliance & Attribution

## Third-Party Licenses
This application bundles and uses the following open-source software. Full license texts are available in `third_party_licenses.txt`.

| Component | License | Notes |
| :--- | :--- | :--- |
| **MoveNet** (Google) | Apache 2.0 | Bundled via TensorFlow Hub / Kaggle Models. |
| **MediaPipe** (Google) | Apache 2.0 | Used for holistic tracking. |
| **OpenCV** | Apache 2.0 | Video I/O and image processing. |
| **FastAPI** | MIT | Backend framework. |
| **React** | MIT | Frontend library. |
| **Chart.js** | MIT | Data visualization. |

## Model Distribution
* **MoveNet Lightning/Thunder (`.tflite`):** Distributed under Apache 2.0.
* **MediaPipe Holistic (`.task`):** Distributed under Apache 2.0.
* **Offline Requirement:** Models are vendored in `backend/src/models/` to satisfy the offline operational constraint. No network calls are made to fetch models at runtime.

## Redistribution
This software is provided "AS IS". The relative gait metrics provided are estimates and should not be used for medical diagnosis without clinical validation.