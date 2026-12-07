# Helmet Detection System using YOLOv8

A Python video-processing project that runs a YOLO model on video frames and saves annotated output.

## Features

- Video frame processing with OpenCV
- YOLO model loading with Ultralytics
- Configurable confidence threshold and output path
- Annotated output video with bounding boxes and confidence scores

## Project structure

```text
Helmet-Detection-YOLOv8/
├── helmet_detector.py
├── yolov8n.pt                 # Add the model checkpoint locally
├── requirements.txt
├── README.md
├── .gitignore
└── demo/
    └── 30sec_helmet_detected.mp4  # Add the sample output video locally
```

## Setup

Python 3.8 or newer is required. From the project root:

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

Using the included YOLOv8 nano checkpoint:

```bash
python helmet_detector.py --video path/to/input.mp4 --model yolov8n.pt
```

Optional arguments:

```bash
python helmet_detector.py --video input.mp4 --model yolov8n.pt --conf 0.25 --output output.mp4
```

You can also pass a helmet-trained model checkpoint with `--model`.

## Important model note

The standard COCO-pretrained `yolov8n.pt` model does not contain dedicated helmet classes. The script only treats detections whose class names contain helmet-related terms as helmet detections. For reliable helmet-specific detection, use a model trained with helmet / no-helmet classes.

## Demo and model files

The demo video and model checkpoint were supplied as binary files. The connected GitHub file-publishing action in this session supports text files, not binary uploads, so these two assets are **not yet committed**. To add them from the prepared local project folder, run:

```bash
mkdir -p demo
# Copy 30sec_helmet_detected.mp4 into demo/
# Copy yolov8n.pt into the project root/
git add yolov8n.pt demo/30sec_helmet_detected.mp4
git commit -m "Add YOLO model and detection demo"
git push
```

## Credits

- Ultralytics YOLOv8
- OpenCV
