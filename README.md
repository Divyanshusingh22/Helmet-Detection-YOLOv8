<h1 align="center">Helmet Detection System using YOLOv8</h1>

A Python video-processing project that runs YOLO object detection on video frames and saves annotated output.

## Features
- Video frame processing with OpenCV
- YOLO model loading with Ultralytics
- Configurable confidence threshold and output path
- Annotated output video with bounding boxes and confidence scores

## Project structure
```text
Helmet-Detection-YOLOv8/
├── helmet_detector.py
├── yolov8n.pt
├── requirements.txt
├── README.md
├── .gitignore
└── demo/
    └── 30sec_helmet_detected.mp4
```

## Setup
Python 3.8 or newer is required. From the project root:
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Run
```bash
python helmet_detector.py --video path/to/input.mp4 --model yolov8n.pt
```
Optional arguments:
```bash
python helmet_detector.py --video input.mp4 --model yolov8n.pt --conf 0.25 --output output.mp4
```

## Demo
Sample processed video: [demo/30sec_helmet_detected.mp4](demo/30sec_helmet_detected.mp4)

## Notes
The script filters model detections for class names containing helmet-related terms. The standard COCO `yolov8n.pt` model does not have dedicated helmet classes, so a helmet-trained model is recommended for helmet-specific detection. Use `--model` to provide an appropriate model checkpoint.

## Credits
- Ultralytics YOLOv8
- OpenCV
