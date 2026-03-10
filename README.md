Hand Gesture Detection Using Python & MediaPipe

This project implements real-time hand gesture detection using Python and MediaPipe
. It tracks the hand in the webcam feed, detects 21 hand landmarks, and recognizes fingers and gestures like Fist, Palm, One Finger, Two Fingers, and more.

Key Features

Real-Time Detection: Uses your webcam to detect hands live.

Accurate Finger Counting: Counts individual fingers based on landmark positions.

Gesture Recognition: Identifies common hand gestures (Fist, Palm, Thumbs Up, etc.).

MediaPipe Hands: Uses Google’s MediaPipe library for precise hand tracking.

Easy to Run: Works with Python 3.11+ and OpenCV.

How It Works

Captures video from the webcam.

Converts frames to RGB and processes them with MediaPipe Hands.

Detects hand landmarks and draws connections on the video.

Counts the number of extended fingers.

Displays the detected gesture on the video feed in real-time.

Requirements

Python 3.11+

OpenCV (opencv-python)

MediaPipe (mediapipe)

Installation
pip install opencv-python mediapipe
Usage

Run the script:

python hand_gesture_game.py

Press q to quit the application.
