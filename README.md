# Food Recognition and Calorie Estimation Using Deep Learning

## Overview

This project implements a Food Recognition and Calorie Estimation System using Convolutional Neural Networks (CNN). The model is trained to identify different food categories from images and estimate their calorie content, helping users track dietary intake and make informed nutritional decisions.

Developed as part of the **Prodigy InfoTech Machine Learning Internship (Task-05)**.

---

## Objective

To develop an intelligent system capable of:

* Recognizing food items from images.
* Classifying food into predefined categories.
* Estimating calorie content based on the predicted food category.
* Supporting dietary monitoring and nutrition awareness.

---

## Dataset

**Dataset Used:** Food-11 Dataset

The dataset contains **16,643 food images** divided into **11 food categories**.

### Food Categories

* Bread
* Dairy Product
* Dessert
* Egg
* Fried Food
* Meat
* Noodles/Pasta
* Rice
* Seafood
* Soup
* Vegetable/Fruit

### Dataset Distribution

* Training Images: 9,866
* Validation Images: 3,430
* Testing Images: 3,347

---

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* Google Colab

---

## Project Workflow

### 1. Data Collection

* Loaded the Food-11 dataset.
* Organized images into training, validation, and testing sets.

### 2. Data Preprocessing

* Image resizing (128 × 128).
* Pixel normalization.
* Data augmentation using rotation, zooming, and horizontal flipping.

### 3. Food Recognition Model

* Built a Convolutional Neural Network (CNN).
* Multiple convolution and pooling layers were used for feature extraction.
* Fully connected layers were used for classification.

### 4. Model Training

* Trained the CNN model on the Food-11 dataset.
* Validated performance using a separate validation set.

### 5. Model Evaluation

* Evaluated the model on unseen test images.
* Measured classification accuracy.

### 6. Calorie Estimation

* Predicted food categories were mapped to estimated calorie values.
* Displayed calorie information along with food predictions.

---

## Model Architecture

* Convolutional Layer (32 Filters)
* Max Pooling Layer
* Convolutional Layer (64 Filters)
* Max Pooling Layer
* Convolutional Layer (128 Filters)
* Max Pooling Layer
* Flatten Layer
* Dense Layer (256 Neurons)
* Dropout Layer
* Output Layer (11 Classes)

---

## Results

### Model Performance

* Successfully classified food images into 11 categories.
* Implemented calorie estimation based on predicted food type.
* Achieved a test accuracy of **47.12%** on the Food-11 dataset.

---

## Sample Output

Predicted Food: Dessert

Estimated Calories: 350 kcal

---

## Applications

* Smart Dietary Monitoring
* Nutrition Tracking Systems
* Health and Fitness Applications
* Food Recommendation Systems
* AI-Based Healthcare Solutions

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Deep Learning
* Computer Vision
* Image Classification
* Data Augmentation
* CNN Architecture Design
* Model Evaluation
* Nutritional Data Analysis

---

## Internship Project

**Prodigy InfoTech – Machine Learning Internship**

### Task-05

Food Recognition and Calorie Estimation

---

## Author

**Y.P.V. Samitha**

Computer Science Engineering Student

