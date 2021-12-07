## Introduction
Mediapipe Hand detects and tracks 21 landmarks on each hand. We use that data to train our machine learning model to recognize ASL letters (A-Z) and numbers (1-10) in real time using TensorFlow.js.
![Mediapipe Hand landmarks](https://google.github.io/mediapipe/images/mobile/hand_landmarks.png)

## Terms
* Tensors
* One-hot
* 
* 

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

---

### **Data formatting and preparing for training**
1) Load the data from the csv file

2) Shuffle data

3) Convert data to tensors

4) Normalize data

**Model architecture:** A sequential model with [number] dense layers are used.

---

### **Building the model**

After the data is shuffled,  a Sequential model is created. A linear stack of layers is added to the model through the add() method where each layer has **exactly one input tensor and one output tensor**.

An input layer with 64 weights for each of the 63 input features of the data is added to the model.

The output layer is normalized to **align the probability distributions of adjusted values.

---

### Preparing Data

**1) Shuffling and splitting data**

The shuffled data is split into two separate categories with a ratio of 80:20: 

- A training set (80%)

- A test set (20%)

**2) Defining input and label data: x_train(input data) and y_train(labels)**

- The hand coordinate values(columns 0 - 62) in each row of data is separated from the labels of the letters(column 63)

**x_train: 63 point/values that correspond to coordinates in the hand**

- An array with a length of 63 values (21 hand coordinates * 3)

**y_train: letter labels**

- One hot encoding is used to generate and output an array with a length of 26, consisting of 0s and 1s accordingly which indicates the appropriate letter label.

- A "1" is placed in the index that corresponds with the correct letter, the rest of the indices in the array will hold "0".

**Example:**

- Array for the letter "a": [1, 0, 0, ...]
- Array for the letter "b": [0, 1, 0, ...]
- Array for the letter "c": [0, 0, 1, ...]

---

### **Training the model**

First, the following arguments specifying a loss, metrics, and an optimizer are passed to the compile() method:

- **Optimizer:** Adam Algorithm (a stochastic gradient descent method that is based on adaptive estimation of first-order and second-order moments)

- **Loss:** MeanSquaredError (Computes the mean of squares of errors between labels and predictions) 

- **Metrics:** 'mse' (Mean Squared Error)

**Other metrics:**

- **Batch size (Total number of input data values introduced to the model at once):** 32

- **Epochs (Number of times the ENTIRE dataset is passed forward and backward through the neural network):** 50 

Input data and labels are passed to the fit() method which trains the model in batches and iterated for the given number of epochs defined previously.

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
