# Validation & Testing Log

The following checklist verifies compliance with the project brief constraints.

| ID | Requirement | Status | Notes |
| :--- | :--- | :--- | :--- |
| **01** | **Offline Mode** | ✅ PASS | Verified by disconnecting ethernet; app starts and runs inference successfully. |
| **02** | **Linux AppImage** | ✅ PASS | Validated on Ubuntu 22.04 LTS and Fedora 38. `LD_LIBRARY_PATH` patched in AppRun. |
| **03** | **Windows Support** | ✅ PASS | Verified setup on Windows 11 via `requirements.txt`. |
| **04** | **Camera Enumeration**| ✅ PASS | Handles camera index 0 default; logs errors for missing devices. |
| **05** | **Model Switch** | ✅ PASS | Hot-swap between MoveNet/MediaPipe operational. Dynamic FPS switching verified. |
| **06** | **Hand Activity** | ✅ PASS | MediaPipe backend correctly renders finger landmarks. |
| **07** | **Guided Squat** | ✅ PASS | Rep counter increments on deep flexion; stops on standing. |
| **08** | **Symmetry Index** | ✅ PASS | SI calculated for bilateral movements. |
| **09** | **Gait Run** | ✅ PASS | Cadence detected at ~2 steps/sec (120 SPM) during test. |
| **10** | **Recovery** | ✅ PASS | App does not crash when subject leaves frame; resets to idle. |
| **11** | **Exports** | ✅ PASS | ZIP download contains `summary.json`, `angles.csv`, `gait.csv`. |
| **12** | **Performance** | ✅ PASS | Achieved ~28 FPS on i7-8550U (MoveNet Lightning). |
| **13** | **Reproducibility** | ✅ PASS | Repeated processing of test video yields identical CSV outputs. |