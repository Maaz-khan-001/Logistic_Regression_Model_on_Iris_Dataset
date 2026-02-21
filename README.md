# Logistic Regression Model

This project demonstrates how to build and evaluate a Logistic Regression classifier using a built-in dataset from Scikit-Learn.

We use the **Iris dataset** to classify iris flowers into three different species based on their features. The model is implemented using **Logistic Regression**.

## Project Workflow

The script follows a complete machine learning pipeline:

1. Load the Iris dataset
2. Select two features for visualization
3. Split the data into training and testing sets
4. Apply feature scaling using `StandardScaler`
5. Train the Logistic Regression model
6. Make predictions on test data
7. Evaluate the model using:

   * Accuracy score
   * Classification report
   * Confusion matrix (with heatmap visualization)

## Results

The dataset contains 150 samples with two selected features (sepal length, sepal width) and one target column representing the flower class.

After training and testing:

Test Accuracy: 90%
The model correctly classified 27 out of 30 test samples.

## Purpose

This project is designed to help understand:

* How Logistic Regression works
* The importance of feature scaling
* How to evaluate classification models properly
* How to validate model performance using cross-validation

It provides a clear and practical example of a complete classification workflow in machine learning.
