# Heart Disease Prediction using Machine Learning

## Project Overview

This project focuses on predicting the presence of heart disease using supervised machine learning techniques. The objective is to compare the performance of different classification algorithms and evaluate their effectiveness using standard machine learning metrics.

## Dataset

**Dataset Name:** Heart Disease Dataset

**Features:**

* Age
* Sex
* Chest Pain Type (cp)
* Resting Blood Pressure (trestbps)
* Cholesterol (chol)
* Fasting Blood Sugar (fbs)
* Resting ECG (restecg)
* Maximum Heart Rate (thalach)
* Exercise Induced Angina (exang)
* ST Depression (oldpeak)
* Slope
* Number of Major Vessels (ca)
* Thalassemia (thal)

**Target Variable:**

* 0 = No Heart Disease
* 1 = Heart Disease

## Project Workflow

1. Data Loading and Exploration
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Train-Test Split
5. Feature Scaling
6. Model Training
7. Model Evaluation
8. Cross Validation
9. Performance Comparison

## Machine Learning Models Used

### Logistic Regression

A baseline classification algorithm used to estimate the probability of heart disease occurrence.

### Random Forest Classifier

An ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy.

## Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Cross Validation Score

## Results

| Metric    | Logistic Regression | Random Forest |
| --------- | ------------------- | ------------- |
| Accuracy  | 79.51%              | 98.54%        |
| Precision | 75.63%              | 100.00%       |
| Recall    | 87.38%              | 97.09%        |
| F1 Score  | 81.08%              | 98.52%        |
| ROC-AUC   | 87.87%              | 100.00%       |

### Cross Validation Results

* Logistic Regression Mean Score: 84.58%
* Random Forest Mean Score: 99.71%

## Key Findings

* Random Forest outperformed Logistic Regression across all evaluation metrics.
* Chest pain type and maximum heart rate showed strong correlation with heart disease prediction.
* The dataset contained duplicate records, which may have influenced model performance.
* Cross-validation confirmed consistent model performance across different data splits.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

## Installation

Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Running the Project

1. Clone the repository.
2. Open Jupyter Notebook.
3. Open the notebook file.
4. Run all cells sequentially.

```bash
jupyter notebook
```

## Repository Structure

```text
Task1-ML-Classification/
│
├── Heart_Disease_Prediction.ipynb
├── heart.csv
├── README.md
├── Task1_Report.pdf
└── screenshots/
```

## Conclusion

This project successfully demonstrated the complete machine learning workflow, including data preprocessing, exploratory data analysis, model training, evaluation, and comparison. Among the implemented models, Random Forest achieved the highest predictive performance for heart disease classification.
