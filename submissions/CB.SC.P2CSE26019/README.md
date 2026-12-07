# Lab 01 – Teaching a Machine to Learn

## Course Details
- **Course Code:** 26CS738
- **Course Title:** Deep Learning
- **Student Name: Kusuma Venkata Pavan Kumar Reddy Mollala
- **Roll Number: CB.SC.P2CSE26019
- **Laboratory Exercise:** 01

## 1. Aim

To explore how a computer can learn patterns from examples and use the learned patterns to make predictions through a simple machine learning classification task.

## 2. Implementation Completed

A Decision Tree Classification model was developed using Python and Scikit-learn in Google Colab.

The model uses Study Hours and Sleep Hours as input features to predict student performance categories (Low, Medium and High).

The following tasks were completed:

- **Task 1 – Dataset Creation and Inspection:** Created a Pandas DataFrame containing ten observations and inspected its dimensions, columns, data types and summary statistics.
- **Task 2 – Data Visualisation:** Created a scatter plot representing study hours and sleep hours using different colours for performance categories.
- **Task 3 – Model Development:** Developed and trained a Decision Tree Classifier using the complete dataset.
- **Task 4 – Decision Tree Visualisation:** Visualised the trained Decision Tree and interpreted its root node, decision conditions and leaf nodes.
- **Task 5 – New Predictions:** Created new student observations and predicted their performance categories.
- **Task 6 – Model Evaluation:** Divided the dataset into training and testing subsets using a 70:30 ratio and evaluated the model using classification accuracy.

## 3. Experiments and Challenges

The following hands-on challenges were performed:

1. Tested additional combinations of study hours and sleep hours.
2. Added two hypothetical observations and retrained the model.
3. Compared Decision Trees with maximum depths of 1, 2 and 3.
4. Identified additional factors that may influence student performance.
5. Investigated the limitations of training a model using only ten observations.

## 4. Key Observations and Conclusions

- Study hours and sleep hours were used as input features.
- Performance was used as the target variable.
- Study_Hours was identified as the root feature.
- The trained model generated predictions for new observations.
- The train-test evaluation demonstrated the importance of testing a model on unseen data.
- The small dataset limits the reliability and generalisation of the model.

The laboratory exercise provided practical understanding of data preparation, visualisation, model training, prediction and evaluation.

## 5. Reflection Questions

All seven reflection questions specified in the laboratory instructions were addressed in the notebook.

## 6. Tools and Technologies Used

- Python 3
- Google Colab
- Pandas
- Matplotlib
- Scikit-learn
- Git and GitHub

## 7. AI Coding Assistant Disclosure

An AI coding assistant was used to support code development, explanations and debugging.

The suggested code was reviewed and executed. The following verification activities were performed:

1. Checked dataset dimensions, input features and target categories against the laboratory instructions.
2. Executed the notebook and checked the predictions, decision tree visualisation and train-test evaluation outputs.

The implementation and outputs were reviewed to understand the underlying machine learning concepts.