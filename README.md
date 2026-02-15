# Hyperparameter Tuning with GridSearchCV

This project demonstrates how to optimize machine learning models using GridSearchCV and cross-validation to improve performance in a structured and reliable way.

---

## Overview

The objective is to tune a machine learning model by:

- Selecting a baseline model (SVM)
- Defining a hyperparameter search grid
- Applying GridSearchCV with cross-validation
- Extracting the best model and parameters
- Comparing tuned performance with default model

Dataset used: Breast Cancer Dataset from sklearn

---

## Technologies Used

- Python  
- Pandas & NumPy  
- Scikit-learn  
- Jupyter Notebook  

---


## Performance Comparison

The notebook generates a table comparing:

- Default SVM performance  
- Tuned SVM performance  

Using:

- Accuracy  
- Precision  
- Recall  
- F1-score  

---

## What I Learned

Hyperparameters control how a model learns and can strongly impact performance.

GridSearchCV automates testing different parameter combinations to find the best performing model.

Cross-validation provides more reliable evaluation by using multiple data splits.

Tuning on training data only prevents data leakage and unrealistic performance.

Grid Search is thorough but slower, while Random Search is faster for large parameter spaces.
