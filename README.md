# MNIST Digit Classification using TensorFlow and Keras

This repository contains a simple Neural Network implementation to classify handwritten digits (0-9) using the **MNIST** dataset. Built with **TensorFlow 2.x** and **Keras**, the model achieves a classification accuracy of **~97.8%** on the test dataset.

## Project Overview

The goal of this project is to build and train a Multi-Layer Perceptron (MLP) neural network to accurately recognize handwritten digits from 28x28 pixel grayscale images.

## Dataset

The **MNIST** dataset consists of 70,000 grayscale images of handwritten digits split into:
- **Training set:** 60,000 images
- **Testing set:** 10,000 images

Each image is of size $28 \times 28$ pixels, with pixel values ranging from 0 (white) to 255 (black).

## Model Architecture

The sequential model consists of the following layers:
1. **Flatten Layer:** Reshapes the input $28 \times 28$ image matrix into a 1D vector of size 784.
2. **Dense Layer (Hidden 1):** 128 units with `ReLU` activation function.
3. **Dense Layer (Hidden 2):** 32 units with `ReLU` activation function.
4. **Dense Layer (Output):** 10 units with `Softmax` activation function to output class probabilities.

## Workflow & Code Structure

1. **Data Loading:** Dataset is imported directly from `keras.datasets`.
2. **Data Visualization:** Matplotlib is used to plot sample digits.
3. **Data Preprocessing:** Input features are normalized by dividing by `255.0` to scale pixel values between 0 and 1.
4. **Model Building & Compilation:**
   - **Optimizer:** Adam
   - **Loss Function:** `sparse_categorical_crossentropy`
   - **Metrics:** Accuracy
5. **Model Training:** The model is trained for 25 epochs with a `validation_split` of 20%.
6. **Evaluation:**
   - Final test accuracy is calculated using Scikit-Learn's `accuracy_score`.
   - Loss and accuracy curves are plotted to monitor training and validation metrics.
7. **Inference:** A test image is reshaped and passed to the trained model to predict the class.

## Results

- **Test Accuracy:** **97.86%**
- **Training History Visualizations:** Loss and Accuracy metrics are plotted to evaluate over-fitting.

## How to Run locally

1. Clone this repository:
   ```bash
   git clone https://github.com/kumarm48759-code/mnist-digit-classification.git
   cd mnist-digit-classification
Install required dependencies:
pip install tensorflow matplotlib scikit-learn numpy
Run the notebook or script to train and test the model.
Technologies Used
TensorFlow & Keras for deep learning
Matplotlib for visualization
Scikit-Learn for evaluation metrics
NumPy for array manipulation
