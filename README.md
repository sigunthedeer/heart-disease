# Predicting Heart Disease with Machine Learning

> Can clinical measurements predict whether a patient has heart disease? 
> Using 297 patient records from the Cleveland Clinic, this project builds 
> and compares three models - and explores why **recall matters more than 
> accuracy** when lives are on the line.

![Model Comparison](model_comparison.png)

## The Question

Heart disease is the leading cause of death worldwide, and early detection 
saves lives. This project asks: using 13 clinical features (age, chest pain 
type, cholesterol, max heart rate, ECG results), can we reliably predict 
heart disease - and which factors matter most?

## Key Findings

- **91.7% accuracy** with Logistic Regression - which *outperformed* the more 
  complex Random Forest, a reminder that simpler models often win on small, clean data
- **Chest pain type** was the strongest single predictor
- The model achieved **perfect precision (1.00)** but **0.82 recall** - meaning 
  it never raised a false alarm but missed 18% of sick patients
- **Cholesterol** had almost no predictive power (0.08 correlation) - a 
  genuinely counterintuitive finding

## Why Recall Matters Here

In medicine, missing a sick patient (a false negative) is far more dangerous 
than a false alarm (a false positive). A false alarm leads to extra tests; a 
missed diagnosis can be fatal. This project demonstrates how a data scientist 
must optimise for the *right* metric, not just headline accuracy.

## Tools Used

Python · pandas · NumPy · matplotlib · seaborn · scikit-learn

## What's Inside

- Data cleaning and exploratory analysis with a correlation heatmap
- Three models compared: Logistic Regression, Random Forest, Decision Tree
- Full evaluation: precision, recall, F1-score, confusion matrix
- A visualised decision tree showing exactly how predictions are made

## Dataset

Cleveland Heart Disease Dataset (UCI Machine Learning Repository) - 297 patients, 13 features.