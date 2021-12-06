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

**x_train: 63 point/values that correspond to coordinates in the hand**
- An array with a length of 63 values (21 hand coordinates * 3)

**Example: x-train: 1000 x 63 (in the case we put in 1000 data points)**


**y_train: A label that identifies 1 of 26 letters
- An array consisting of 0s and 1s** 
- Array length of 26 (26 letters in the alphabet)
- A "1" will be placed in the index that corresponds with the correct letter, the rest of the indices in the array will hold "0"

**Example:**
- Array for the letter "a": [1, 0, 0, ...]
- Array for the letter "b": [0, 1, 0, ...]
- Array for the letter "c": [0, 0, 1, ...]

An array with 3 data points holding the first three letters:[ [1, 0, 0], [0, 0, 1], [0, 1, 0] ] = a, c, b

---

### Separating x_train and y_train

1) Take categories and convert them into an array of numbers consisting of 0s and 1s.
"1" will be placed in the correct index of the array, and 0s will take up the remainder of the indices.

2) Shuffle data before you split up x_train and y_train so we can prevent training the data in order
Example: We don't want to train all the "A's" first then "B's", etc... They should be trained in random order

3) Once the x_train and y_train are shuffled and separated, the nth row of x_train should correspond with the y_train

---

## Making Predictions
1) Feeding the model with the testing data to ``model.predict()``. It runs prediction on the testing data which takes data in a tensor format and returns a tensor. 

2) Convert result tensor to an array shaped as number_of_test_inputs x4 store it as prediction.

3) Map through the prediction array to convert it into labels using the encoder function. 
   - i.e from tensor array to [[0,0,1,...,0],[0,1,0...,0]...].

4) Translate one_hot_array label prediction to letter. 
   - i.e from [[0,0,1,...,0],[0,1,0...,0]...] to [c,b,...].

5) Compare one_hot_array prediction with test_labels to see how well the model does.
   - i.e amount of matched/ test labels length.
