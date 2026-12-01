# Predicting Medical Appointment No-Shows

Group project for AASD 4001 (Mathematical Concepts for Machine Learning), George Brown College, Fall 2026.

## Problem
20.2% of appointments in the dataset were no-shows. We built a classifier to flag high-risk appointments in advance.

## Data
Kaggle Medical Appointment No-Shows dataset: 110,527 records, 21 features, about a 4:1 class imbalance.

## My role
Dataset overview, exploratory data analysis and data preparation: cleaning, feature engineering (lead time, weekday, month), and a scikit-learn preprocessing pipeline with a stratified 80/20 split.

## Methods
Logistic Regression, Decision Tree, Random Forest, SGD and SVM, tuned with 3-fold stratified GridSearchCV and scored on ROC-AUC.

## Results
Random Forest performed best, with a test ROC-AUC of 0.72.

## Tools
Python, Pandas, Scikit-learn, Jupyter Notebook
