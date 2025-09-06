🖐️ Hand Gesture Recognition with Deep Learning
📌 Overview

This project implements a Hand Gesture Recognition System using the LeapGestRecog dataset
.
It trains a Convolutional Neural Network (CNN) to classify 10 gesture categories, and supports:

✅ Model training from dataset

✅ Saving & loading trained model

✅ Predicting gestures from custom images

✅ Real-time gesture recognition using webcam
📂 Dataset

We used the LeapGestRecog dataset, which contains 200,000+ gesture images across 10 categories:

Palm

L

Fist

Fist Moved

Thumb

Index

OK

Palm Moved

C

Down
## ✨ Features

### 1. Dataset Handling
- Loads **LeapGestRecog dataset** (10 gesture classes).
- Preprocesses images into **64x64 grayscale**.
- Allows balancing dataset with `max_per_class` setting.

### 2. Model Training
- Implements a **CNN (Convolutional Neural Network)** using TensorFlow/Keras.
- Trains on **10 different gestures**: Palm, L, Fist, Fist Moved, Thumb, Index, OK, Palm Moved, C, Down.
- Saves trained model as `.h5` for later use.

### 3. Evaluation
- Splits dataset into **training & testing sets**.
- Evaluates with **accuracy, loss, confusion matrix**.
- Provides **visualization of training history** (accuracy & loss curves).

### 4. Custom Image Prediction
- Load and test with **any custom image**.
- Preprocess and predict with **confidence score (%)**.
- Displays prediction result with **Matplotlib**.

### 5. Real-Time Gesture Recognition
- Uses **webcam live feed** for gesture recognition.
- Defines a **Region of Interest (ROI)** for hand detection.
- Preprocesses ROI (grayscale, blur, thresholding).
- Predicts gesture in **real-time**.
- Displays predicted gesture name on the video feed.

### 6. Prediction Smoothing
- Uses a **prediction history buffer** (deque) to stabilize results.
- Reduces flickering between gesture predictions.
- Provides smoother real-time output.

### 7. User Interaction
- Press **`q`** to quit real-time recognition.
- ROI box and prediction label displayed on screen.
- Simple and intuitive interface.

---

🚀 **Future Enhancements**
- Replace ROI with **MediaPipe Hand Tracking** for higher accuracy.
- Add **more gesture classes** and expand dataset.
- Deploy as a **desktop or web application**.
- Add **voice feedback** (e.g., "Palm detected").
