# Bank_Marketing_Machine_Learning_Project
# Bank Marketing Campaign Prediction Using Machine Learning

## Project Overview

This project focuses on predicting whether a customer will subscribe to a term deposit based on their demographic details, financial information, and previous marketing campaign interactions.

The project follows an end-to-end Machine Learning workflow, starting with data exploration and preprocessing, followed by model development, evaluation, comparison, and hyperparameter tuning.

## Problem Statement

Bank marketing campaigns involve contacting potential customers to encourage them to subscribe to term deposit products. Identifying customers who are more likely to subscribe can help banks improve campaign effectiveness and optimize marketing efforts.

The objective is to build a Machine Learning classification model that predicts customer subscription outcomes.

## Dataset Information

- **Dataset:** Bank Marketing Campaign Dataset
- **Total Records:** 45,211
- **Total Features:** 17
- **Target Variable:** `y`
- **Problem Type:** Binary Classification
- **Target Classes:** Yes / No

## Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Understanding
- Loaded and explored the dataset.
- Examined dataset dimensions, data types, and statistical summaries.
- Identified numerical and categorical features.

### 2. Exploratory Data Analysis (EDA)
- Analyzed numerical and categorical variables.
- Studied feature distributions.
- Identified patterns and relationships between features and the target variable.
- Visualized insights using Matplotlib and Seaborn.

### 3. Data Preprocessing
- Checked for missing and duplicate values.
- Handled categorical variables using appropriate encoding techniques.
- Prepared numerical features for model training.
- Applied feature scaling where required.

### 4. Model Building
Implemented and trained multiple Machine Learning classification algorithms:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier

### 5. Model Evaluation
- Evaluated model performance using appropriate classification metrics.
- Compared training and testing performance.
- Analyzed accuracy and cross-validation scores.
- Identified the best-performing model.

### 6. Hyperparameter Tuning
- Optimized model parameters to improve performance.
- Compared model performance before and after tuning.
- Selected the best configuration based on evaluation results.

## Model Performance

| Algorithm | Cross-Validation Score |
|---|---:|
| Logistic Regression | 0.9008 |
| KNN | 0.8991 |
| Decision Tree | 0.8974 |
| Random Forest | 0.9035 |
| Gradient Boosting | 0.9052 |

*Note: These are the previously obtained model scores. Update this table if your final tuned model produces different results.*

## Key Learnings

- Practical understanding of the complete Machine Learning workflow.
- Performing EDA and extracting meaningful insights.
- Handling numerical and categorical features.
- Building and comparing multiple classification models.
- Evaluating model performance using cross-validation.
- Understanding hyperparameter optimization.

## Project Outcome

Developed a Machine Learning classification workflow to predict customer term deposit subscriptions and compared multiple algorithms to identify the best-performing model.

## Author

**Reshma Pattan**

- GitHub: https://github.com/Reshma-786Pattan
- LinkedIn: https://www.linkedin.com/in/reshmapattan/
