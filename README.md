CSE 412: Machine Learning Lab Final - Summer 2025
This repository contains the solutions to the CSE 412 (Machine Learning Lab) final exam for the summer semester of 2025, Green University of Bangladesh. The solutions are implemented in Python and cover various aspects of the machine learning pipeline, including data preprocessing, model building, and evaluation.

Table of Contents
Question 1: Stroke Prediction
Question 2: Mushroom Classification
Question 3: Artificial Neural Network (ANN)


Question 1: Stroke Prediction
This section addresses the task of building a machine learning model to predict the likelihood of a stroke. The solution uses a Logistic Regression model and covers all required steps, from data loading to model evaluation.

Dataset: Stroke Prediction Dataset, available at: https://tinyurl.com/ytr8845e

Tasks:
Data loading and initial inspection.
Data preprocessing, including handling missing values, encoding categorical features, and standardizing numerical features.
Splitting the data into training and test sets.
Building and training a Logistic Regression model.
Reporting overall accuracy and a confusion matrix on the test set.


Question 2: Mushroom Classification
This section focuses on classifying mushrooms as either edible or poisonous based on their physical features. The solution utilizes a Naive Bayes Classifier for this task.

Dataset: Mushroom Classification Dataset, available at: https://tinyurl.com/387y7hye

Tasks:
Data preprocessing, including categorical feature encoding and dropping irrelevant columns.
Building a Naive Bayes classifier.
Splitting the data into training and test sets.
Evaluating the model using accuracy and a confusion matrix.
Identifying and explaining the most important features for prediction.


Question 3: Artificial Neural Network (ANN)
This section implements a feedforward Artificial Neural Network (ANN) for a classification problem. The solution demonstrates the complete workflow for training a deep learning model.

Dataset: Dataset for ANN Task, available at: https://tinyurl.com/h98mznr7

Tasks:
Data preparation, including feature/target separation, encoding, splitting, and scaling.
Building a feedforward ANN with two hidden layers.
Compiling and training the model with Adam optimizer and categorical_crossentropy loss.
Visualizing the training history.
Evaluating the model using accuracy, precision, recall, and F1-score on the test set.

Technologies and Libraries
The solutions are implemented in Python using the following libraries:

Data Manipulation: pandas, numpy
Machine Learning: scikit-learn
Deep Learning: tensorflow or keras
Plotting: matplotlib (for visualizations)



File Structure
The repository is organized as follows:
.
├── q1_stroke_prediction.ipynb (or .py)
├── q2_mushroom_classifier.ipynb (or .py)
├── q3_ann_model.ipynb (or .py)
├── requirements.txt
└── README.md (this file)
