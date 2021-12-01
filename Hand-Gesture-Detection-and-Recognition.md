## Introduction
Mediapipe Hand detects and tracks 21 landmarks on each hand. We use that data to train our machine learning model to recognize ASL letters (A-Z) and numbers (1-10) in real time using TensorFlow.js.
![Mediapipe Hand landmarks](https://google.github.io/mediapipe/images/mobile/hand_landmarks.png)

## Set up

## Data Collection
The data is collected into a .csv file with 64 columns. Columns 0-62 represents the x, y, and z coordinates for each of the 21 landmarks on the hand (3 * 21 = 63). Column 63 holds the label for the letter or number that the coordinates in each row represent. Each row represents 1 frame captured from the video.

Data collection is done using the index.html file in ASL_Trainer. 
* Open index.html in browser
* Enable webcam access
* Open the console
* Click "Start Training"; input labels separated by a comma in the pop-up 
* Click on the button with the label you want to begin capturing data from. When a hand is detected, the x, y, and z coordinates of each of the 21 landmarks will be recorded until the hand is no longer detected or when another button is clicked. 
* Click "Stop training" to output the collected data as a .csv file to your local machine. 

## Data formatting and preparing for training
Shuffle data

Convert data to tensors

Normalize data

#Model architecture
We are using a sequential model with [number] dense layers. 

## Training the model

## Making Predictions

