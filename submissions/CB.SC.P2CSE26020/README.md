# Lab Exercise 1 – Teaching a Machine to Learn

**Course:** 26CS738 – Deep Learning  
**Programme:** M.Tech. Computer Science and Engineering  
**Semester:** II  
**Academic Year:** 2026–2027  
**Name:** Nandana K  
**Roll Number:** CB.SC.P2CSE26020

## Overview

This individual laboratory exercise demonstrates a basic machine-learning classification workflow. A Decision Tree Classifier is trained to predict a student's performance category (`Low`, `Medium`, or `High`) from two input features: `Study_Hours` and `Sleep_Hours`.

The experiment uses the ten illustrative observations provided in the laboratory instructions. As the instructions emphasise, this small dataset is intended to demonstrate the workflow; its predictions and accuracy should not be treated as reliable conclusions about real student performance.

## Implementation

The Jupyter Notebook, `Lab_01.ipynb`, includes the following work:

1. Created the dataset using Pandas and inspected its rows, dimensions, column names, data types, summary statistics, observation count, and target categories.
2. Visualised study hours against sleep hours using a Matplotlib scatter plot, with separate colours for the three performance categories.
3. Separated the input features (`Study_Hours`, `Sleep_Hours`) from the target (`Performance`) and trained a Scikit-learn `DecisionTreeClassifier` on the complete dataset.
4. Visualised the trained decision tree with feature names, class labels, and decision conditions. The root feature was `Study_Hours`, with the first split at `Study_Hours <= 2.5`.
5. Used the trained model to predict performance for four new observations.
6. Evaluated a fresh decision tree using a 70:30 train-test split and displayed the actual labels, predicted labels, and accuracy.

## Experiments and Hands-on Challenges

- **Additional input combinations:** Tested three further study-hours and sleep-hours combinations and recorded the model's predictions.
- **Adding observations and retraining:** Added two observations with assumed labels (`High` and `Low`), retrained the model on the resulting 12-row dataset, and compared predictions with those from the original model. The three comparison predictions remained unchanged.
- **Decision-tree depth:** Trained and visualised trees with maximum depths of 1, 2, and 3 to compare model complexity.
- **Other influencing factors:** Identified concentration, previous knowledge, teaching quality, motivation, and mental well-being as factors that may also influence student performance.
- **Dataset limitation:** Discussed why ten observations are insufficient for reliable generalisation and why results can be sensitive to the selected train-test split.

## Key Observations and Results

- The original dataset contains **10 observations**, **2 numerical input features**, and **1 categorical target variable** with three classes: `Low`, `Medium`, and `High`.
- The scatter plot shows a general relationship between study hours and performance, but the two input features do not fully explain student performance.
- The trained decision tree first splits on `Study_Hours <= 2.5`; subsequent splits use `Study_Hours` and `Sleep_Hours`.
- For the four new observations in Task 5, the model predicted **High** for three and **Medium** for one.
- The 70:30 evaluation used **7 training observations** and **3 test observations**. It correctly classified **2 of the 3** test observations, giving an accuracy of **66.67%**.
- The test set is extremely small, so the reported accuracy can change substantially with a different split. It should not be interpreted as evidence that the model reliably predicts real student performance.
- Adding the two assumed observations did not change the predictions for the three comparison inputs. Increasing maximum tree depth produced more detailed decision structures, with a greater risk of overfitting on a small dataset.

## Conclusion

The exercise provided practical experience with dataset preparation, feature and target identification, data visualisation, decision-tree training, prediction, and evaluation on unseen data. It also demonstrated that model complexity and the quantity and quality of training examples affect the decision process and the reliability of predictions.

## AI Assistance Disclosure

ChatGPT was used to help interpret the laboratory instructions, prepare and explain Python code, understand decision-tree outputs, and draft notebook observations and documentation. The student remains responsible for understanding and verifying the submitted implementation.

**Verification checks performed:**

1. Executed the notebook code cells in Google Colab and checked the displayed dataset dimensions, columns, and category values.
2. Inspected the scatter plot to confirm that all three performance categories were represented with a legend and labelled axes.
3. Checked the decision-tree visualisation and the printed root feature.
4. Compared the displayed prediction tables and checked the actual-versus-predicted test labels against the reported accuracy.

## Files Included

- `Lab_01.ipynb` – Jupyter Notebook containing the implementation, outputs, visualisations, challenge experiments, reflections, and conclusion.
- `README.md` – This summary of the implementation, experiments, observations, and AI assistance.

## Technologies Used

- Python 3
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook
