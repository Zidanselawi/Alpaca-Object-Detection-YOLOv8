# Alpaca Object Detection with YOLOv8

A computer vision project that trains a YOLOv8 object detection model to identify alpacas in images and video, then applies the trained model to video footage with annotated bounding boxes and class labels.

## Project Overview

The project covers the main stages of an object detection workflow:

- Preparing an annotated dataset in YOLO format.
- Training a YOLOv8 Nano detection model.
- Loading the trained alpaca detector.
- Running frame-by-frame inference on video.
- Visualizing detections with bounding boxes and confidence-based filtering.

## Technologies

- Python
- Ultralytics YOLOv8
- OpenCV
- NumPy
- PyTorch (used by the Ultralytics model runtime)

## Repository Structure

```text
.
├── config.yaml
├── main.py
├── predict.py
├── model/
│   └── alpaca_detector.pt
├── data/
│   ├── images/
│   │   └── train/
│   └── labels/
│       └── train/
├── videos/
│   ├── video1.MP4
│   └── video2.MP4
└── runs/
    └── detect/
        └── train/
            ├── results.csv
            ├── results.png
            └── weights/
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Zidanselawi/Alpaca-Object-Detection-YOLOv8.git
   cd Alpaca-Object-Detection-YOLOv8
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```bash
   .venv\\Scripts\\activate
   ```

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Dataset Configuration

The dataset follows the YOLO detection format, with images and corresponding annotation files organized under `data/images/train` and `data/labels/train`.

Before training, set the `path` value in `config.yaml` to the dataset root directory on your machine. The configuration defines the `alpaca` class.

## Model Training

Run the training script:

```bash
python main.py
```

The script initializes a YOLOv8 Nano model and trains it using `config.yaml` for 25 epochs. Ultralytics stores training outputs under `runs/detect/train/`.

## Video Inference

The prediction script loads the trained model from `model/alpaca_detector.pt` and processes the video configured in `predict.py`.

Run:

```bash
python predict.py
```

Detections above the configured confidence threshold are displayed as bounding boxes with the predicted class label. The annotated video is written to the `videos/` directory.

## Author

**Zidan Selawi**

[GitHub Profile](https://github.com/Zidanselawi)
