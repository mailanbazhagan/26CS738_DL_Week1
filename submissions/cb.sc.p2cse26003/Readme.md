

# Lab Exercise 1 – Teaching a Machine to Learn

**Name:** Angel P Salu  
**Roll Number:** CB.SC.P2CSE26003 
**Course:** 26CS738 – Deep Learning  
**Programme:** M.Tech CSE  
**Institution:** Amrita Vishwa Vidyapeetham, Coimbatore

## 1. Objective

The objective of this laboratory exercise is to understand how a machine learning model learns patterns from data and uses them to predict the performance category of a student.

## 2. Implementation

The exercise uses a small student performance dataset containing the following attributes:

- `Study_Hours` – Number of hours spent studying.
- `Sleep_Hours` – Number of hours slept.
- `Performance` – Student performance category (Low, Medium, or High).

The implementation uses Python and the following libraries:

- Pandas – Dataset creation and inspection.
- Matplotlib – Data visualisation.
- Scikit-learn – Decision tree classification and evaluation.

A Decision Tree Classifier is trained using study hours and sleep hours to predict the performance category.

## 3. Experiments and Challenges

The following activities are included in the notebook:

- Dataset creation, inspection, and visualisation.
- Training and visualisation of a Decision Tree Classifier.
- Prediction of performance for new observations.
- Evaluation using a 70:30 train-test split.
- Adding two new observations and retraining the model.
- Comparing decision trees with maximum depths of 1, 2, and 3.
- Identifying other factors that may influence student performance.

## 4. Key Observations and Conclusion

The decision tree learns patterns from the training examples and represents them using feature-based conditions. It uses study hours and sleep hours to classify student performance into Low, Medium, and High categories.

The exercise demonstrates the basic machine learning workflow, including data preparation, model training, prediction, and evaluation.

Since the dataset contains only ten original observations, the predictions and accuracy may vary with different data splits. Therefore, the results should be considered illustrative rather than reliable conclusions about actual student performance.

## 5. AI Coding Assistant Usage

ChatGPT was used as a learning and support tool to understand the laboratory instructions, clarify Python and machine learning concepts, and assist with code explanations and debugging.

The code and outputs were reviewed and executed in Google Colab. The implementation and results were checked against the laboratory requirements.

**Verification checks performed:**
1. Compared the dataset values and column names with the dataset provided in the laboratory instruction PDF.
2. Executed the notebook cells and checked the generated tables, visualisations, predictions, and evaluation outputs.

