# Laboratory Exercise 1 — Teaching a Machine to Learn

**Course:** 26CS738 — Deep Learning  
**Programme:** M.Tech CSE  
**Semester:** II  
**Roll Number:** CB.SC.P2CSE26021

## Overview

This laboratory demonstrates a basic supervised machine-learning workflow using a Decision Tree Classifier. The model uses study hours and sleep hours to predict a student's performance category: Low, Medium, or High.

The dataset contains ten illustrative observations. It is intended to demonstrate the workflow and should not be used to draw reliable conclusions about real student performance.

## Implementation

The notebook includes:

- Creating and inspecting the dataset with pandas.
- Identifying the input features and target variable.
- Visualizing the observations with a scatter plot.
- Training and visualizing a Decision Tree Classifier.
- Predicting performance for new observations.
- Evaluating the model on a train-test split and displaying a confusion matrix.

## Experiments and Challenges

The notebook also includes:

- Testing additional study/sleep combinations.
- Adding two hypothetical observations and retraining the model.
- Comparing decision trees with maximum depths of 1, 2, and 3.
- Discussing other factors that may affect student performance.
- Explaining limitations of learning from a very small dataset.

## Key Observations

The model learns decision rules from the examples provided. Its predictions depend on the patterns in this small dataset and may not reflect real student performance. A very small test set can also produce an unstable accuracy estimate.

## Files

- `Lab_01.ipynb` — notebook containing code, outputs, experiments, and reflection answers.

## AI Assistance Disclosure

AI coding assistance was used to help organize the notebook and clarify code concepts. The notebook author should review the code and explanations, run all cells, verify the displayed outputs, and be prepared to explain the implementation. Verification checks include confirming the dataset matches the lab observations and checking that the training, prediction, visualization, and evaluation cells execute as expected.
