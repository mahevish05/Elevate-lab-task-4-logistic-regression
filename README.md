# Task 4: Classification with Logistic Regression

## Project Overview

This project demonstrates how to build a binary classification model using **Logistic Regression**. The objective is to classify breast cancer tumors as **Malignant** or **Benign** using the Breast Cancer Wisconsin Dataset available in Scikit-learn.

The project covers the complete machine learning workflow, including data preprocessing, model training, prediction, and evaluation using different performance metrics.

---

## Objective

- Build a binary classification model using Logistic Regression.
- Learn how to preprocess data before training.
- Evaluate the model using different classification metrics.
- Understand the sigmoid function and decision threshold.

---

## Dataset

**Dataset:** Breast Cancer Wisconsin Dataset

**Source:** Scikit-learn (`load_breast_cancer()`)

The dataset contains numerical features extracted from digitized images of breast mass cells. The target variable has two classes:

- **0** – Malignant
- **1** – Benign

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Import Required Libraries

Imported all the required Python libraries for data manipulation, visualization, preprocessing, model building, and evaluation.

### 2. Load the Dataset

Loaded the Breast Cancer Wisconsin Dataset from Scikit-learn and converted it into a Pandas DataFrame for easier analysis.

### 3. Data Exploration

Performed basic exploratory data analysis by checking:

- Dataset shape
- Data types
- Missing values
- Target class distribution

### 4. Feature and Target Selection

Separated the independent variables (features) and the dependent variable (target).

### 5. Train-Test Split

Split the dataset into training and testing sets using an 80:20 ratio.

### 6. Feature Standardization

Applied **StandardScaler** to standardize the feature values before training the Logistic Regression model.

### 7. Model Training

Built and trained a Logistic Regression classifier using the training data.

### 8. Prediction

Generated predictions on the testing dataset.

### 9. Model Evaluation

Evaluated the model using:

- Confusion Matrix
- Precision Score
- Recall Score
- ROC-AUC Score

### 10. ROC Curve

Plotted the ROC Curve to visualize the classification performance of the model.

### 11. Threshold Tuning

Experimented with different probability thresholds to observe how Precision and Recall change.

### 12. Sigmoid Function

Plotted the Sigmoid Function to understand how Logistic Regression converts input values into probabilities between 0 and 1.

---

## Evaluation Metrics Used

- Confusion Matrix
- Precision
- Recall
- ROC-AUC Score

---

## Project Structure

```
Elevate-Labs-Task-4-Logistic-Regression
│
├── notebook
│   └── logistic_regression.ipynb
│
├── images
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## What I Learned

Through this project, I learned:

- Binary Classification
- Logistic Regression
- Feature Scaling using StandardScaler
- Model Training and Prediction
- Confusion Matrix Interpretation
- Precision and Recall
- ROC Curve and ROC-AUC Score
- Threshold Tuning
- Working of the Sigmoid Function

---

## Conclusion

This project demonstrates the complete implementation of a Logistic Regression model for binary classification. The trained model successfully predicts whether a tumor is malignant or benign, while different evaluation metrics help measure its overall performance and reliability.