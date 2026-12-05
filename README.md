# CreditWise – Loan Approval Prediction System

## Project Overview

CreditWise is a Machine Learning-based loan approval prediction project that analyzes applicant information and financial attributes to predict whether a loan application will be approved or rejected.

The project explores data preprocessing, exploratory data analysis, feature engineering, and classification algorithms to evaluate loan approval predictions.

## Problem Statement

Financial institutions evaluate several factors before approving loan applications, including applicant income, credit score, existing loans, savings, loan amount, and employment status.

The objective of this project is to analyze these applicant attributes and develop machine learning classification models that can predict loan approval outcomes.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset Description

The project uses a loan approval dataset containing 1,000 records and 20 initial columns.

Important attributes include:

- Applicant Income
- Co-applicant Income
- Employment Status
- Age
- Marital Status
- Dependents
- Credit Score
- Existing Loans
- Debt-to-Income (DTI) Ratio
- Savings
- Collateral Value
- Loan Amount
- Loan Term
- Loan Purpose
- Property Area
- Education Level
- Loan Approved (Target Variable)

**Note:** The dataset (`loan_approval_data.csv`) is not included in this repository. It is excluded using `.gitignore`.

## Project Workflow

### 1. Data Preprocessing
- Identified missing values.
- Used mean imputation for numerical features.
- Used most-frequent imputation for categorical features.
- Removed the Applicant ID column.

### 2. Exploratory Data Analysis (EDA)
- Analyzed loan approval distribution.
- Examined applicant and co-applicant income distributions.
- Visualized credit scores and income against loan approval.
- Used box plots to explore outliers.
- Created a correlation heatmap.

### 3. Data Encoding
- Applied Label Encoding to Education Level and Loan Approved.
- Applied One-Hot Encoding to categorical features.

### 4. Feature Scaling
- Split the dataset into 80% training and 20% testing.
- Applied StandardScaler to scale the features.

### 5. Machine Learning Models

The following classification algorithms were implemented:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

### 6. Feature Engineering

Created two additional features:

- DTI_Ratio_sq – Squared Debt-to-Income Ratio.
- Credit_Score_sq – Squared Credit Score.

The models were trained and evaluated again using the engineered features.

## Model Evaluation and Results

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### Results After Feature Engineering

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 88% | 78.46% | 83.61% | 80.95% |
| KNN | 78.5% | 67.31% | 57.38% | 61.95% |
| Gaussian Naive Bayes | 86% | 81.13% | 70.49% | 75.44% |

**Best Accuracy:** Logistic Regression achieved 88% accuracy after feature engineering.

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/Kazna29/CreditWise-Loan-System.git
   ```

2. Navigate to the project directory:

   ```bash
   cd CreditWise-Loan-System
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Place the `loan_approval_data.csv` dataset inside the project directory.

5. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `credit_wise.ipynb` and run the cells.

## Repository Structure

```text
CreditWise-Loan-System/
│
├── credit_wise.ipynb
├── CreditWise Loan System.pdf
├── .gitignore
└── README.md
```

## Conclusion

This project demonstrates the application of machine learning classification techniques to loan approval prediction.

Through data preprocessing, exploratory data analysis, feature encoding, scaling, and feature engineering, multiple classification models were developed and evaluated.

Logistic Regression achieved the highest accuracy of 88% after feature engineering among the models evaluated.

---

**Project:** CreditWise – Loan Approval Prediction System

**Developed using:** Python and Machine Learning