# AI Student Attendance System Using CCTV

**Developed with I-Fikra.**

A desktop system that detects, tracks and recognizes students live from classroom CCTV (RTSP) cameras, built for school attendance.

## Key Features

- Live student detection and tracking
- Face recognition, with `Unknown` for faces that do not match confidently
- Multi-frame voting to reduce wrong names
- New students are added from photos, without retraining
- GPU-accelerated inference and face matching
- Low-delay video through multithreading and latest-frame capture

## Desktop Application

The app includes login and user management, a dashboard, students, classes, attendance, cameras, settings, and a live view for teachers.

## How It Works

```mermaid
flowchart LR
    A[CCTV camera] --> B[Student detection]
    B --> C[Tracking]
    A --> D[Face detection]
    C --> E[Link face to student]
    D --> E
    E --> F[Face recognition]
    F --> G[Multi-frame voting]
    G --> H[Identified student]
```

## Technologies

| Task | Technology |
|---|---|
| Student detection | RF-DETR Small (pretrained `person` class) |
| Tracking | ByteTrack |
| Face detection | SCRFD |
| Face recognition | GLINTR100 (AuraFace), 512-d embeddings |
| Inference | PyTorch, ONNX Runtime, TensorRT |
| Matching | Cosine similarity with a threshold and margin |
| Video | OpenCV, RTSP |

## Project Structure

```text
cam-detection/
├── main.py              # Live recognition pipeline
├── camera.py            # CCTV / webcam capture
├── person_detector.py   # Student detection
├── face_engine.py       # Face detection and embeddings
├── gallery.py           # Face gallery and matching
├── config.py            # Settings
├── run_gui.py           # Desktop app entry point
└── school_gui/          # Desktop application
    ├── app.py
    ├── auth.py          # Authentication
    ├── store.py         # Data storage
    ├── vision_bridge.py # Connects the GUI to the AI pipeline
    ├── views/           # Dashboard, students, classes, attendance, ...
    └── widgets/         # Shared UI and video components
```

## Configuration (`.env`)

Create a `.env` file in the root directory and configure the following variables based on your setup:

```ini
# Camera (false = CCTV over RTSP, true = local webcam)
USE_LOCAL_CAMERA=
LOCAL_CAMERA_INDEX=
CAMERA_WIDTH=
CAMERA_HEIGHT=

# CCTV / RTSP (used when USE_LOCAL_CAMERA=false)
CAMERA_IP=
CAMERA_PORT=
CAMERA_USERNAME=
CAMERA_PASSWORD=
CAMERA_RTSP_PATH=

# Required model input sizes
RFDETR_INPUT_SIZE=
AURAFACE_DETECTION_SIZE=
AURAFACE_RECOGNITION_SIZE=

# Runtime
INFERENCE_DEVICE=              # auto | cuda | cpu
FACE_RUNTIME_BACKEND=          # onnx | tensorrt
ONNX_ALLOW_CPU_FALLBACK=
TENSORRT_FP16=
USE_FP16=
TORCH_NUM_THREADS=

# Detection and tracking
PERSON_DETECTION_THRESHOLD=
TRACK_ACTIVATION_THRESHOLD=
PROCESS_MAX_WIDTH=             # 0 = no downscaling for person detection

# Face recognition
FACE_DETECTION_THRESHOLD=
FACE_MATCH_THRESHOLD=
FACE_MATCH_MARGIN=
HEAD_REGION_RATIO=
HEAD_REGION_PAD_X=
TRACK_VOTE_WINDOW=
TRACK_MIN_VOTES=
TRACK_MEMORY_TTL_FRAMES=

# Display
DISPLAY_MAX_WIDTH=
DISPLAY_MAX_HEIGHT=
WINDOW_WIDTH=
WINDOW_HEIGHT=
```

## Limitations

- No liveness (anti-spoofing) check yet, so a photo of a face may be accepted.
- Accuracy depends on camera placement, lighting, face size and enrollment photos.

## Privacy

Face images and attendance data are sensitive. They should be collected with consent and accessible only to authorized users.
