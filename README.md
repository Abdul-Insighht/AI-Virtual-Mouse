# AI Virtual Mouse — Touchless Hand-Gesture Cursor Control

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-0097A7)](https://developers.google.com/mediapipe)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


Touchless desktop mouse controller driven by real-time **MediaPipe** hand landmark tracking, **OpenCV**, and **AutoPy** with exponential smoothing and active-region clamping.

## Key Features
- **Jitter-Free Cursor Mapping**: Maps a padded camera ROI (`FRAME_REDUCTION = 100`) to full screen coordinates with temporal smoothing (`SMOOTHENING = 9`) for steady pointer control.
- **Pinch-to-Click Gesture**: Measures Euclidean distance between index and middle fingertips (`CLICK_THRESHOLD = 35`) to trigger left clicks cleanly.

## Project Structure
```
AI-Virtual-Mouse/
├── AiVirtualMouseProject.py   # Real-time webcam cursor & click controller
├── HandTrackingModule.py      # Reusable MediaPipe HandDetector module
└── LICENSE                    # MIT License
```

## Tech Stack
Python · OpenCV · MediaPipe · AutoPy · NumPy

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/AI-Virtual-Mouse.git
cd AI-Virtual-Mouse
pip install opencv-python mediapipe autopy numpy
python AiVirtualMouseProject.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
