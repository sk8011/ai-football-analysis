# ⚽ AI-Powered Football Analysis System Using YOLO

This project implements an end-to-end **computer vision pipeline** to automatically **detect, track, and analyse football match footage** using **YOLO object detection**, **OpenCV**, and **machine learning techniques**.  
The system identifies players, referees, and the ball, assigns team labels based on jersey colour segmentation, and computes real-world movement statistics such as **distance covered**, **speed**, and **ball possession percentage**.

---

## 🚀 Key Features

- 🧠 **YOLO-based object detection** for players, referees, and the football  
- 🎽 **KMeans colour clustering** to assign players to their respective teams  
- 🎥 **Optical Flow** to measure camera motion between consecutive frames  
- 📐 **Perspective Transformation** to project the 2D image plane into real-world coordinates (metres)  
- ⚡ **Speed and distance computation** for each player  
- 📊 **Ball possession analysis** for each team  

---

## 🧩 Tech Stack

| Category | Technologies |
|-----------|---------------|
| **Languages** | Python |
| **Libraries** | OpenCV, NumPy, Pandas, Matplotlib |
| **Machine Learning** | Ultralytics YOLO, KMeans (scikit-learn) |
| **Computer Vision** | Optical Flow, Perspective Transformation |

---

## 🧠 Project Workflow

1. **Object Detection:**  
   YOLO detects players, referees, and the ball from each frame.

2. **Team Assignment:**  
   KMeans clustering segments the t-shirt colours of detected players, classifying them into teams.

3. **Camera Motion Estimation:**  
   Optical flow tracks background movement to compensate for camera shifts.

4. **Perspective Transformation:**  
   Converts the image plane to a bird’s-eye view, allowing distance calculations in real-world units.

5. **Metric Computation:**  
   - Player distance covered (metres)  
   - Player speed estimation (m/s)  
   - Team-wise ball possession percentage  

---

## 📦 Modules Used

- **YOLO:** AI object detection model  
- **KMeans:** Pixel segmentation and colour clustering for team detection  
- **Optical Flow:** Camera motion tracking between frames  
- **Perspective Transformation:** Depth representation for real-world mapping  
- **Speed/Distance Estimation:** Motion analysis per player

---

## 📸 Output Example

![Screenshot](output_videos/screenshot.png)

---

## 🧩 Trained Models

- [Trained YOLOv5 Model](https://drive.google.com/file/d/1DC2kCygbBWUKheQ_9cFziCsYVSRw6axK/view?usp=sharing)

---

## 🎬 Sample Video

- [Sample Input Video](https://drive.google.com/file/d/1t6agoqggZKx6thamUuPAIdN_1zR9v9S_/view?usp=sharing)

---

## ⚙️ Requirements

To run this project, you need the following installed:

```bash
Python 3.x
ultralytics
supervision
opencv-python
numpy
matplotlib
pandas
scikit-learn
```

Install dependencies with:
```bash
pip install -r requirements.txt
```

---

## 🏃‍♂️ How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/sk8011/Football_Analysis_System.git
   cd Football_Analysis_System
   ```

2. Run the main detection and tracking script:
   ```bash
   python main.py
   ```

3. View output results in the `output_videos/` directory.

