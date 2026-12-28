# Lab 01 – Teaching a Machine to Learn

## Course Information
- Course Code: 26CS738
- Course Title: Deep Learning
- Programme: M.Tech Computer Science and Engineering
- Laboratory Exercise: 01
- Academic Year: 2026–2027

## Objective
To understand how a machine learning model learns patterns from data and uses the learned patterns to predict student performance.

## Dataset Description
The dataset contains 10 observations with the following attributes:

| Attribute | Description |
|---|---|
| Study_Hours | Number of hours spent studying |
| Sleep_Hours | Number of hours slept |
| Performance | Low, Medium, or High |

## Implementation
Implemented a Decision Tree Classification model using Python and Scikit-learn.

The implementation includes:

1. Dataset creation and inspection using Pandas.
2. Data visualisation using Matplotlib.
3. Identification of input features and target variable.
4. Decision Tree model training.
5. Decision Tree visualisation and interpretation.
6. Prediction of performance for new observations.
7. Model evaluation using training and testing datasets.

## Technologies and Libraries Used
- Python 3
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Experiments and Challenges
The following experiments were performed:

- Tested the model with additional study and sleep hour combinations.
- Added two new observations and retrained the model.
- Compared Decision Trees with maximum depths of 1, 2, and 3.
- Identified other factors influencing student performance.
- Investigated the limitations of using a small dataset.

## Key Observations
- Decision Trees learn patterns using feature-based conditions.
- Study hours and sleep hours are used as input features.
- Performance is the target variable.
- The model can predict performance categories for new observations.
- Model evaluation using unseen data helps assess its predictive ability.
- A dataset containing only 10 observations is insufficient for reliable real-world conclusions.

## Conclusion
This laboratory exercise provided practical experience with the basic machine learning workflow, including data preparation, visualisation, classification, prediction, and model evaluation.

## AI Assistance Disclosure
ChatGPT was used to assist with understanding the laboratory instructions, generating code suggestions, debugging guidance, and explaining machine learning concepts.

The implementation was executed in Google Colab, and the outputs were reviewed to understand the model's behaviour.