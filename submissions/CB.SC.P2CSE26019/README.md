# Lab 01 – Teaching a Machine to Learn

## Student Details

- **Student Name:** Kusuma Venkata Pavan Kumar Reddy Mollala
- **Roll Number:** CB.SC.P2CSE26019

## Course Details

- **Course Code:** 26CS738
- **Course Title:** Deep Learning
- **Programme:** M.Tech CSE
- **Semester:** II
- **Academic Year:** 2026–2027
- **Laboratory Exercise:** 01
- **Institution:** Amrita Vishwa Vidyapeetham
- **School:** Amrita School of Computing, Coimbatore

## 1. Aim

To explore how a computer can learn patterns from examples and use the learned patterns to make predictions through a simple machine learning classification task.

## 2. Development Environment

The laboratory exercise was implemented using:

- Python 3
- Google Colab
- Pandas
- Matplotlib
- Scikit-learn

## 3. Implementation Completed

A Decision Tree Classification model was developed using Scikit-learn to predict student performance based on study hours and sleep hours.

The dataset contains ten observations with the following attributes:

- **Input Features:** Study_Hours and Sleep_Hours
- **Target Variable:** Performance (Low, Medium, High)

### Tasks Implemented

**Task 1 – Dataset Creation and Inspection**

- Created a Pandas DataFrame.
- Inspected dataset dimensions, column names and data types.
- Generated summary statistics.
- Identified input features and target variable.

**Task 2 – Data Visualisation**

- Created a scatter plot using Matplotlib.
- Represented Low, Medium and High performance using different colours and markers.
- Analysed the relationship between study hours and sleep hours.

**Task 3 – Classification Model Development**

- Created a Decision Tree Classifier.
- Trained the model using the complete dataset.
- Identified patterns between input features and performance categories.

**Task 4 – Decision Tree Visualisation**

- Visualised the trained Decision Tree.
- Identified the root node and decision conditions.
- Interpreted the classification process.

**Task 5 – Prediction of New Observations**

- Created three new student observations.
- Predicted performance categories using the trained model.
- Compared predictions with expected intuition.

**Task 6 – Model Evaluation**

- Divided the dataset into training and testing subsets using a 70:30 ratio.
- Trained a fresh Decision Tree Classifier.
- Compared actual and predicted labels.
- Calculated classification accuracy.

## 4. Hands-on Challenges

The following experiments were implemented:

**Challenge 1 – Additional Predictions**

Tested additional combinations of study hours and sleep hours to observe how the model predicts student performance.

**Challenge 2 – Adding New Observations**

Added two hypothetical labelled observations and retrained the model to analyse how additional training examples influence predictions.

**Challenge 3 – Comparing Decision Tree Depths**

Compared Decision Tree models with maximum depths of 1, 2 and 3 to understand the impact of tree complexity on classification.

**Challenge 4 – Identifying Additional Factors**

Investigated other factors that may influence student performance, including:

- Concentration and attention
- Teaching quality
- Learning methods
- Previous knowledge
- Stress management

**Challenge 5 – Limitations of a Small Dataset**

Examined why training a machine learning model using only ten observations can lead to unreliable predictions and limited generalisation.

## 5. Model Evaluation Results

The dataset was divided into training and testing subsets using a **70:30 ratio**.

- **Training Dataset:** 70% (7 observations)
- **Testing Dataset:** 30% (3 observations)

| Evaluation Parameter | Result |
|---|---:|
| Total observations | 10 |
| Training dataset | 70% (7 observations) |
| Testing dataset | 30% (3 observations) |
| Correct predictions | 2 |
| Incorrect predictions | 1 |
| Classification accuracy | 66.67% |

The model achieved a classification accuracy of **66.67%** on the test dataset.

Since the dataset contains only ten observations, this result should not be considered a reliable measure of real-world model performance.

## 6. Key Observations and Conclusions

- Study hours and sleep hours were used as input features.
- Study_Hours was identified as the root feature.
- The root node threshold was 2.5.
- The trained model generated predictions for new observations.
- Adding new observations can influence the model's learned decision boundaries.
- Restricting maximum tree depth reduces model complexity.
- Testing on unseen data helps evaluate the model's generalisation ability.
- A small dataset can limit the reliability of machine learning predictions.

The experiment demonstrated the fundamental machine learning workflow, including data preparation, visualisation, classification, prediction and evaluation.

## 7. Reflection Questions

The seven reflection questions from the laboratory instructions are addressed in the accompanying Jupyter Notebook.

The reflections cover:

1. Meaning of machine learning.
2. Information provided to a model during training.
3. Difference between features and target variables.
4. Importance of testing on unseen observations.
5. Whether a model always predicts correctly.
6. Impact of misleading training data.
7. Representation of the learned decision-making process.

## 8. AI Coding Assistant Disclosure

An AI coding assistant was used to support code development, programming explanations and debugging.

The suggested code was reviewed and executed. The following verification activities were performed:

1. Verified the dataset dimensions, input features and target categories against the laboratory instructions.
2. Executed the notebook and checked the model predictions, Decision Tree visualisation and train-test evaluation outputs.

The implementation and outputs were reviewed to understand the underlying machine learning concepts.

## 9. Submission Files

- **Lab_01.ipynb** – Jupyter Notebook containing the implementation, experiments, outputs and observations.
- **README.md** – Documentation describing the implementation, experiments and conclusions.