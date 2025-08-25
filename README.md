### CSE 412: Machine Learning Lab Final - Summer 2025
This repository contains the solutions to the CSE 412 (Machine Learning Lab) final exam for the summer semester of 2025, Green University of Bangladesh. The solutions are implemented in Python and cover various aspects of the machine learning pipeline, including data preprocessing, model building, and evaluation.

### Table of Contents
<ul>
<li>Question 1: Stroke Prediction </li>
<li>Question 2: Mushroom Classification</li>
<li>Question 3: Artificial Neural Network (ANN)</ul> <br>


## Question 1: <br>
Dr. A intends to develop an automated system for stroke prediction and seeks the expertise of a machine learning specialist to build the underlying AI model. He has provided a dataset available
at: https://tinyurl.com/ytr8845e. Using this dataset, complete the following tasks. Clearly show your code, outputs, and brief explanations.

(a) Load the dataset and display the first 10 rows. Briefly state the number of rows, columns, andthe target variable <br>
(b) Preprocess the data appropriately:
<ul>
 <li>Handle missing values.</li>
 <li>Encode categorical features.</li>
 <li>Treat outliers or skew where relevant (if any), and justify any transformations.</li>
 <li>Split the data into training and test sets with a suitable ratio (e.g., 80/20) and a fixed ran domseed.</li>
 <li>Optionally scale/standardize numeric features if needed.</ul><br>
 
(c) Build a Logistic Regression model to predict stroke. Report:
<ul>
  <li>Overall accuracy on the test set.</li>
  <li>Aconfusion matrix (and, if appropriate, precision/recall or F1).</li>
  <li>Oneortwosentences interpreting the results (e.g., any signs of class imbalance and how it affects performance).</li></ul><br>

## Question 2: <br>
Youare working with amushroomdataset that contains physical features of mushrooms such as cap shape, odor, gill color, and habitat. Each mushroom is labeled as either edible (e) or poisonous (p).
The dataset can be accessed here: https://tinyurl.com/387y7hye
 #### Task: <br>
 (a) Preprocess the dataset:
  * Encode categorical features into numeric form.
  * Dropanyirrelevant or zero-variance columns.<br>
(b) Build a Naive Bayes classifier to predict whether a mushroom is edible or poisonous
(c) Split the data into training and testing sets, then evaluate the model using:
  * Accuracy score.
  * Confusion matrix.
 (d) Identify which features (e.g., odor or gill size) seem most important for prediction and briefly
 explain why.<br>

## Question 3: <br>
 Dataset Link: https://tinyurl.com/h98mznr7 <br>
  1. Data Preparation
 1. Load the dataset and display its shape and basic statistics.
 2. Separate features (X) and target (y).
 3. Encode target variable using LabelEncoder and to_categorical.
 4. Split the dataset into training and testing sets with 75% for training and 25% for testing.
 5. Scale numerical features using MinMaxScaler to normalize data for ANN training.
 2. Model Building and Training
 1. Build a feedforward ANN with the following specifications:
 • Twohiddenlayers, each with 10 neurons.
 • ReLUactivation function in both hidden layers.
 • Sigmoid activation function in the output layer.
 2. Compile the model using:
 • Optimizer: Adam
 • Loss Function: categorical_crossentropy
 • Metric: accuracy
 3. Train the model and visualize training history (accuracy & loss curves).
 4. Implement EarlyStopping to prevent overfitting.
 3. Model Evaluation
 1. Evaluate the trained model using accuracy, precision, recall, and F1-score on the test set.
 | EndofQuestion |


### Technologies and Libraries
The solutions are implemented in Python using the following libraries:
<ul>
<li>Data Manipulation: pandas, numpy</li>
<li>Machine Learning: scikit-learn</li>
<li>Deep Learning: tensorflow or keras</li>
<li>Plotting: matplotlib (for visualizations)</ul><br>


### File Structure
The repository is organized as follows:
├── q1_stroke_prediction.ipynb (or .py)
├── q2_mushroom_classifier.ipynb (or .py)
├── q3_ann_model.ipynb (or .py)
├── question.pf
└── README.md (this file)
