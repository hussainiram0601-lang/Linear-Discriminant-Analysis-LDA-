# Dimensionality Reduction with LDA and Logistic Regression

This project showcases a complete machine learning pipeline using Python. The primary goal is to reduce the dimensionality of a dataset using **Linear Discriminant Analysis (LDA)** and then classify the transformed data using a **Logistic Regression** model.

## Project Overview
* **Dimensionality Reduction:** Applied LDA to project the dataset into a lower-dimensional space while maximizing class separability.
* **Classification:** Trained a Logistic Regression model on the reduced feature set.
* **Evaluation:** Evaluated model performance using a Confusion Matrix and Accuracy Score.
* **Visualization:** Includes steps for visualizing the decision boundaries on both Training and Test sets.

## Tools & Libraries
* Python
* Scikit-Learn (for LDA, Logistic Regression, and metrics)
* NumPy/Pandas (for data handling)
* Matplotlib (for visualization)

## Workflow
1.  **Preprocessing:** Importing libraries and datasets, splitting into training/test sets, and feature scaling.
2.  **LDA:** Applying `LinearDiscriminantAnalysis` to reduce components to 2.
3.  **Model Training:** Fitting a `LogisticRegression` classifier.
4.  **Evaluation:** Generating a confusion matrix and calculating accuracy.
5.  **Visualization:** Plotting the results to understand model performance.

## How to use
You can open the `.ipynb` file directly in [Google Colab](https://colab.research.google.com/) to run the analysis step-by-step.# Linear-Discriminant-Analysis-LDA-
Linear Discriminant Analysis (LDA) for dimensionality reduction followed by a Logistic Regression classifier
