## Introduction
Mediapipe Hand detects and tracks 21 landmarks on each hand. We use that data to train our machine learning model to recognize ASL letters (A-Z) and numbers (1-10) in real time using TensorFlow.js.
![Mediapipe Hand landmarks](https://google.github.io/mediapipe/images/mobile/hand_landmarks.png)

## Set up

## Data Collection
The data is collected into a .csv file with 64 columns. Columns 0-62 represents the x, y, and z coordinates for each of the 21 landmarks on the hand (3 * 21 = 63). Column 63 holds the label for the letter or number that the coordinates in each row represent. Each row represents 1 frame captured from the video.

## Data formatting and preparing for training

## Training the model

## Making Predictions

