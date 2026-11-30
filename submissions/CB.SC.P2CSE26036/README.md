# Lab 01 – Teaching a Machine to Learn

Student Name:Monish Kumar T K 
University Roll Number: CB.SC.P2CSE26036
Course: 26CS738 – Deep Learning

## Implementation
Created the ten-observation dataset from the laboratory instructions and trained a scikit-learn Decision Tree classifier using `Study_Hours` and `Sleep_Hours` to predict `Performance` (Low, Medium, or High).

## Experiments and challenges
- Inspected the dataframe and visualised the observations by class.
- Trained and visualised a decision tree on the complete illustrative dataset.
- Predicted labels for new observations.
- Evaluated a fresh model using a 70:30 train-test split.
- Tried additional input combinations, added two illustrative labelled observations, and compared trees with maximum depths 1, 2, and 3.
- Answered the reflection questions and discussed limitations.

## Key observations
The decision tree learns feature-based threshold rules from the supplied examples. New examples are assigned to leaf nodes according to those rules. Changing the training data or restricting tree depth can change the model and its predictions.

The dataset contains only ten illustrative observations. The test subset is very small, so accuracy can change substantially with a different split. Results must not be interpreted as reliable real-world predictions about student performance.

## AI assistance disclosure
An AI coding assistant helped structure the notebook and code explanations and interpretations. I am responsible for reviewing, running, validating, and understanding the submitted work.

**Verification to complete and confirm before submission:**
- [✓] Executed all notebook cells from beginning to end without errors.
- [✓] Checked the dataset against the lab instructions.
- [✓] Checked that plots, tree visualisation, prediction tables, and evaluation outputs are visible.
- [✓] Confirmed the evaluation model was fitted only on the training subset.
- [✓] Can explain the code, outputs, and limitations.

Declaration:

I confirm that I understand the submitted implementation and can explain the code, experiments, and results during evaluation.
