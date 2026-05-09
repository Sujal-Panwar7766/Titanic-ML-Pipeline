# Titanic Survival Prediction ML Pipeline

## Project Overview

This project builds a complete machine learning pipeline for predicting Titanic passenger survival using Logistic Regression. The workflow includes data preprocessing, model training, evaluation, cross-validation, and model persistence using scikit-learn.

## Objectives

- Clean and preprocess Titanic dataset
- Handle missing values
- Encode categorical variables
- Scale numerical features
- Train a Logistic Regression model
- Evaluate model performance using multiple metrics
- Perform cross-validation
- Save and reload the trained model

## Dataset

Dataset used: Titanic Dataset from Kaggle

Features used:
- Pclass
- Sex
- Age
- SibSp
- Parch
- Fare
- Embarked

Target:
- Survived

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
- Jupyter Notebook

## Machine Learning Workflow

1. Data Loading
2. Data Cleaning
3. Feature Selection
4. Data Preprocessing
5. Pipeline Creation
6. Model Training
7. Model Evaluation
8. Cross-Validation
9. Model Saving and Reloading

## Preprocessing Steps

### Numerical Features
- Missing values filled using median
- Standard scaling applied

### Categorical Features
- Missing values filled using most frequent value
- One-Hot Encoding applied

## Model Used

Logistic Regression was used as the baseline classification model with:
- max_iter = 1000

## Evaluation Metrics

The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

## Cross Validation

5-Fold Cross Validation was performed using ROC-AUC scoring to ensure reliable performance estimation.

## Model Persistence

The trained pipeline was saved using Joblib:
- model.joblib

## Project Structure

```text
Titanic-ML-Pipeline/
│
├── Task5.ipynb
├── model.joblib
├── README.md
└── images/
