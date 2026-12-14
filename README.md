
# Automatic Vehicle Number Plate Detection (ANPR) Web App

> End-to-End Real-Time Automatic Number Plate Recognition system using YOLO + Ultralytics, served via a Flask web app.


##  Overview
This project detects vehicle number plates in uploaded images using a YOLO object detection model (via the Ultralytics platform). It's built as a simple web app so users can upload an image and instantly see detected plates with bounding boxes and confidence scores.

##  Features
- Real-time number plate detection using YOLO (Ultralytics)
- Image upload via web interface
- Bounding boxes + confidence scores displayed on results
- Lightweight Flask backend

## 🛠 Tech Stack
- Python 3.10
- Flask
- Ultralytics (YOLO)
- Pillow

##  Getting Started

### Prerequisites
- Conda installed
- Python 3.10

### Installation
```bash
# Create virtual environment
conda create -n vehicle_detection python=3.10 -y

# Activate environment
conda activate vehicle_detection

# Install dependencies
pip install -r requirements.txt
