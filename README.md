# Alpaca Object Detection & Video Inference with YOLOv8

A computer vision project that trains a **YOLOv8 Nano** object detection model to identify alpacas in images and applies the trained model to video footage. The workflow covers dataset organization, model training, inference, and annotated video output.

## Project Overview

The project includes the following stages:

1. Organize annotated images using the YOLO detection dataset format.
2. Configure dataset paths and the alpaca class in `config.yaml`.
3. Train a YOLOv8 Nano model for 25 epochs.
4. Load the trained alpaca detector.
5. Run frame-by-frame object detection on video.
6. Annotate detections with bounding boxes and class labels, using a confidence threshold.

## Features

- Alpaca object detection with Ultralytics YOLOv8.
- YOLO-format image and annotation dataset.
- YOLOv8 Nano model training.
- Video inference using OpenCV.
- Confidence-based detection filtering.
- Bounding-box and class-label visualization.
- Annotated video output.
- Saved model weights and training results.

## Technology Stack

- Python
- Ultralytics YOLOv8
- PyTorch
- OpenCV
- NumPy

## Repository Structure

```text
Alpaca-Object-Detection-YOLOv8/
├── config.yaml
├── main.py
├── predict.py
├── requirements.txt
├── .gitattributes
├── .gitignore
├── data/
│   ├── images/
│   │   └── train/
│   └── labels/
│       └── train/
├── model/
│   └── alpaca_detector.pt
├── videos/
│   ├── video1.MP4
│   ├── video1.mp4_out.mp4
│   ├── video2.MP4
│   └── video2.mp4_out.mp4
└── runs/
    └── detect/
        └── train/
            ├── args.yaml
            ├── results.csv
            ├── results.png
            └── weights/
                └── last.pt
```

The `runs/detect/train/` directory also contains additional training plots, label visualizations, and validation outputs.

## Installation

1. Install [Git LFS](https://git-lfs.com/) if it is not already installed.

2. Initialize Git LFS:

   ```bash
   git lfs install
   ```

3. Clone the repository:

   ```bash
   git clone https://github.com/Zidanselawi/Alpaca-Object-Detection-YOLOv8.git
   cd Alpaca-Object-Detection-YOLOv8
   ```

4. Create and activate a virtual environment:

   **Windows (PowerShell):**

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

5. Install the Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Dataset Configuration

The dataset follows the YOLO object detection format:

- Images: `data/images/train/`
- Labels: `data/labels/train/`

Before training, update the `path` value in `config.yaml` to the dataset root directory on your machine. The configuration defines the `alpaca` class and the image directories used for training and validation.

## Model Training

Run the training script:

```bash
python main.py
```

The script initializes a YOLOv8 Nano model from `yolov8n.yaml` and trains it using `config.yaml` for 25 epochs.

Ultralytics saves the training outputs under:

```text
runs/detect/train/
```

The trained model weights are also available at `model/alpaca_detector.pt` for the inference workflow.

## Video Inference

Run the prediction script:

```bash
python predict.py
```

The script:

1. Loads the trained weights from `model/alpaca_detector.pt`.
2. Reads the configured video from the `videos/` directory.
3. Runs YOLO inference on each frame.
4. Filters detections using a confidence threshold of `0.4`.
5. Draws bounding boxes and predicted class labels.
6. Writes the annotated video to the `videos/` directory.

## Main Files

- **`main.py`** — initializes and trains the YOLOv8 Nano detection model.
- **`predict.py`** — performs video inference and saves the annotated output.
- **`config.yaml`** — defines the dataset location, image paths, and class names.
- **`model/alpaca_detector.pt`** — trained model weights.
- **`requirements.txt`** — Python package dependencies.

## Author

**Zidan Selawi**

[GitHub Profile](https://github.com/Zidanselawi)
