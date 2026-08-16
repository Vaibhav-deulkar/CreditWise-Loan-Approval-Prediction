# CreditWise – Loan Approval Prediction System

## 📌 Project Overview

CreditWise is a Machine Learning classification project that predicts whether a loan application is likely to be approved or not.

The project follows a complete Machine Learning workflow, including data preprocessing, exploratory data analysis, feature engineering, model training, evaluation, and prediction.

## 🎯 Objective

The main objective of this project is to build a Machine Learning model that can predict loan approval outcomes based on applicant and financial information.

## 📊 Dataset

The dataset contains information related to loan applicants, including financial, demographic, employment, credit, and loan-related features.

Target variable:

- `Loan_Approved`

## 🔧 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔄 Machine Learning Workflow

1. Data Loading
2. Data Inspection
3. Data Cleaning
4. Handling Missing Values
5. Exploratory Data Analysis (EDA)
6. Categorical Data Encoding
7. Correlation Analysis
8. Train-Test Split
9. Feature Scaling
10. Feature Engineering
11. Model Training
12. Model Evaluation
13. Confusion Matrix
14. ROC Curve and AUC
15. Model Comparison
16. Loan Approval Prediction

## 🤖 Machine Learning Models

The following classification algorithms were evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

## 📈 Model Performance

After feature engineering, the models achieved the following results:

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Logistic Regression | 88.0% | 80.95% |
| KNN | 78.5% | 61.90% |
| Gaussian Naive Bayes | 86.0% | 75.36% |

### 🏆 Best Model

**Logistic Regression** performed the best overall with:

- Accuracy: **88.0%**
- F1 Score: **80.95%**
- Precision: **78.46%**
- Recall: **83.61%**

Therefore, Logistic Regression was selected as the final model for loan approval prediction.

## 📌 Feature Engineering

Additional features were created to improve model performance, including:

- Squared DTI Ratio
- Squared Credit Score
- Log-transformed Applicant Income

Feature engineering improved the performance of the Logistic Regression model.

## 📊 Model Evaluation

The final model was evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC Curve
- AUC Score

## 🔮 Prediction

The trained Logistic Regression model can be used to predict whether a loan application is likely to be:

- **Loan Approved**
- **Loan Not Approved**

The project also includes a prediction demo using a sample applicant.

## 📁 Project Structure

```text
CreditWise-Loan-Approval-Prediction/
│
├── creditwise loan.ipynb
├── loan_approval_data.csv
├── README.md
└── requirements.txt