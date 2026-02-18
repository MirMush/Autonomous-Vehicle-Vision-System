Autonomous Vehicle Vision & Tracking System

This project implements a robust computer vision pipeline for real-time detection, classification, and tracking of urban actors (pedestrians, cyclists, and cars). Developed as part of the Perception for Autonomous Systems course at DTU, the system is designed to handle real-world challenges like object occlusions and varying camera perspectives.
+2

Key Features

High-Accuracy Classification: Utilizes YOLOv11 trained on the KITTI dataset to achieve a 95% detection accuracy.


State Estimation & Tracking: Integrated a Kalman filter to maintain consistent object tracking during occlusions (obstructions) and to estimate the state of moving actors in real-time.

Camera Calibration: Implemented camera calibration to correct lens distortion, ensuring precise spatial mapping of detected objects.

Optimized Data Handling: Leveraged NumPy for high-speed processing of high-dimensional image frames, ensuring low-latency performance.

Obstruction Testing: Rigorously validated using video recordings featuring physical obstructions to test the reliability of the tracking recovery.

 Tech Stack

Language: Python 
+1


Libraries: OpenCV, NumPy, PyTorch 
+1


Models: YOLOv11 


Algorithms: Kalman Filter 

 Repository Structure
data/: Sample video recordings used for testing with obstructions.

scripts/: Core logic for YOLOv11 inference and Kalman filter state estimation.

calibration/: Camera calibration parameters and scripts.

notebooks/: Exploratory data analysis and performance benchmarking.

Performance
The system was tested against live-stream conditions and recorded data, demonstrating:

95% Accuracy in multi-class classification.

Robust tracking maintenance through short-term occlusions using linear state-space models.
