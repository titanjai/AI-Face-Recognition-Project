Face Recognition System using OpenCV

Overview

This project is a real-time Face Recognition System developed using Python and OpenCV. The system captures face images through a webcam, creates a dataset, trains a recognition model using the FisherFace algorithm, and identifies known faces in real time.

Features

- Face Detection using Haar Cascade Classifier
- Face Dataset Creation
- Automatic Image Storage
- Model Training using FisherFace Recognizer
- Real-Time Face Recognition through Webcam
- Unknown Person Detection

Technologies Used

- Python
- OpenCV
- NumPy

Project Workflow

1. Capture face images using webcam.
2. Store face images in the dataset folder.
3. Train the model using the collected images.
4. Detect faces from webcam input.
5. Compare detected faces with trained data.
6. Display the recognized person's name.
7. Mark unrecognized faces as Unknown.

Folder Structure

Face-Recognition-System/

├── create_data.py

├── face_recognize.py

├── haarcascade_frontalface_default.xml

├── README.md

How to Run

Step 1: Create Dataset

Run the dataset creation script and capture face images.

python create_data.py

Step 2: Train and Recognize

Run the recognition script.

python face_recognize.py

Future Improvements

- Attendance Management Integration
- Deep Learning-based Face Recognition
- Database Connectivity
- Multi-user Recognition
- Cloud Deployment

Note

Dataset images are not included in this repository because they contain personal face data.

Author

V. Jaiganesh

B.Sc Artificial Intelligence and Machine Learning

Swami Dayananda College of Arts and Science
