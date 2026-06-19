# Telecom Customer Churn Prediction

## Overview

This project develops an end-to-end Machine Learning solution to predict customer churn using the IBM Telco Customer Churn dataset. Customer churn prediction helps businesses identify customers who are likely to leave and enables proactive retention strategies.

The project includes data preprocessing, exploratory data analysis, feature engineering, model training, evaluation, and feature importance analysis to understand the factors influencing customer churn.

---

## Objective

The primary goal of this project is to:

* Predict whether a customer will churn.
* Compare multiple machine learning algorithms.
* Identify the most important factors driving customer churn.
* Generate actionable business insights for customer retention.

---

## Dataset

Dataset: IBM Telco Customer Churn Dataset

Dataset Characteristics:

* Total Records: 7,043 customers
* Features: 21 customer-related attributes
* Target Variable: Churn (Yes / No)

Features include:

* Customer demographics
* Account information
* Service subscriptions
* Billing details
* Contract information

---

## Exploratory Data Analysis (EDA)

The dataset was analyzed to uncover patterns and trends related to customer churn.

Analysis included:

* Churn distribution analysis
* Numerical feature distributions
* Categorical feature comparisons
* Correlation heatmap visualization
* Customer behavior insights

Key visualizations were created using Matplotlib and Seaborn.

---

## Data Preprocessing

The following preprocessing steps were performed:

### Missing Values

* Handled missing values in the TotalCharges feature.

### Categorical Features

* Applied One-Hot Encoding using OneHotEncoder.

### Numerical Features

* Standardized numerical variables using StandardScaler.

### Pipeline Construction

* Built a preprocessing pipeline using ColumnTransformer to ensure consistent data preparation across models.

---

## Machine Learning Models

The following classification algorithms were trained and evaluated:

### Logistic Regression

* Accuracy: 79.63%
* Best overall performance
* Strong balance between precision and recall

### Random Forest

* Accuracy: 78.35%
* ROC-AUC: 0.82
* Excellent feature importance interpretation

### Support Vector Machine (SVM)

* Accuracy: 79.35%
* Competitive predictive performance

### K-Nearest Neighbors (KNN)

* Accuracy: 76.93%

### Decision Tree

* Accuracy: 72.53%

---

## Model Performance

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 79.63%   |
| SVM                 | 79.35%   |
| Random Forest       | 78.35%   |
| KNN                 | 76.93%   |
| Decision Tree       | 72.53%   |

### Best Model

Logistic Regression achieved the highest overall accuracy of 79.63%, providing the best balance between predictive performance and model interpretability.

---

## Evaluation Metrics

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* ROC-AUC Score

These metrics provided a comprehensive assessment of model performance, particularly for identifying customers likely to churn.

---

## Feature Importance Analysis

Random Forest feature importance analysis identified the most influential churn predictors:

* Tenure
* MonthlyCharges
* TotalCharges
* Contract Type
* InternetService
* Payment Method

Understanding these factors can help businesses improve customer retention strategies.

---

## Key Insights

* Tenure is the strongest predictor of churn. Customers who stay longer are significantly less likely to leave.
* Customers with month-to-month contracts show higher churn rates than those with long-term contracts.
* Paperless billing is associated with increased churn likelihood.
* Monthly charges and total charges have a strong influence on customer retention behavior.

---

## Technologies Used

* Python 3.9+
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

Machine Learning Components:

* Logistic Regression
* Decision Tree
* Random Forest
* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)

---

## Project Structure

```text
Telecom-Customer-Churn-Prediction/
│
├── dataset/
│   └── TelcoCustomerChurn.csv
│
├── notebooks/
│   └── churn_prediction.ipynb
│
├── images/
│
├── requirements.txt
├── README.md
└── saved_models/
```

---

## How to Run

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Add Dataset

Place the dataset file:

```text
dataset/TelcoCustomerChurn.csv
```

### 4. Run the Notebook

Open and execute:

```text
churn_prediction.ipynb
```

---

## Future Improvements

* Hyperparameter tuning using GridSearchCV
* Ensemble learning techniques
* Deployment with Streamlit
* Real-time churn prediction API
* Model monitoring and performance tracking

---

## Author

Shahd Yehia

Computer Science (AI) Student | Data Science & Machine Learning Enthusiast

GitHub: https://github.com/shahdyehia105

LinkedIn: [www.linkedin.com/in/shahd-yehia](http://www.linkedin.com/in/shahd-yehia)
