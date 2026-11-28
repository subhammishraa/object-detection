# YOLOv8 Real-Time Object Detection Using OpenCV

## 📌 Project Overview

This project implements a real-time object detection system using **YOLOv8 (You Only Look Once)** and **OpenCV**.

The application captures live video from a webcam, processes each frame using a pretrained YOLOv8 model, identifies objects, and displays bounding boxes around detected objects along with their class labels.

The system can recognize up to 80 different object categories from the COCO dataset.

## 🚀 Features

- Real-time object detection through a webcam.
- YOLOv8n pretrained deep-learning model.
- Detection of 80 COCO object categories.
- Bounding boxes around detected objects.
- Object classification with confidence scores.
- Live video processing using OpenCV.
- Press `Q` to exit the webcam window.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| YOLOv8 | Object detection model |
| Ultralytics | YOLO model implementation |
| OpenCV | Webcam access and image processing |
| COCO Dataset | Object classification categories |

## 📂 Project Structure

```text
object detection/
│
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
│
└── yolo-Weights/
    └── yolov8n.pt
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate into the project folder

```bash
cd object detection
```

### 3. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the project

```bash
python main.py
```

Make sure your webcam is connected and the YOLO model weights are available at the configured path.

## 🧠 How It Works

1. **Webcam Initialization:** OpenCV accesses the system webcam and captures live video frames.
2. **Model Loading:** The pretrained YOLOv8n model is loaded using the Ultralytics library.
3. **Object Detection:** Each frame is passed to YOLOv8 for object detection.
4. **Bounding Box Generation:** The model returns object coordinates, class IDs, and confidence scores.
5. **Object Classification:** Detected class IDs are mapped to their corresponding object names.
6. **Display Output:** OpenCV draws bounding boxes and object labels on the video frame.
7. **Exit:** Press `Q` to close the webcam window.

## 🎯 Supported Object Categories

The model recognizes 80 COCO categories, including:

- Person
- Bicycle
- Car
- Motorcycle
- Bus
- Truck
- Dog
- Cat
- Bird
- Bottle
- Laptop
- Mobile Phone
- Keyboard
- Chair
- And many more.

## 📸 Project Output

The application displays a live webcam feed with detected objects surrounded by bounding boxes and their corresponding labels.

*![alt text](image.png)*

## 🔮 Future Improvements

- Display confidence scores directly on bounding boxes.
- Add object tracking.
- Display real-time FPS.
- Save detection results.
- Build a graphical user interface.
- Support video file input.

## 👨‍💻 Author

**Subham Mishra**

a fun project that i did in my internship just for sake of understanding of project and real world problems, hope i'll improve thi sis future phases...

## 📜 License

This project is intended for educational and learning purposes.
