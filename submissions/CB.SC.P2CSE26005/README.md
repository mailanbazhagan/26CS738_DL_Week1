# Laboratory Exercise 1 – Teaching a Machine to Learn

**Course:** 26CS738 – Deep Learning  
**Student Name:** Anand Ganta  
**Roll Number:** CB.SC.P2CSE26005

## 1. Implementation

Implemented a student performance classification model using a Decision Tree Classifier with Python, Pandas, Matplotlib, and Scikit-learn.

The implementation includes:
- Creating and inspecting the student performance dataset.
- Visualizing the relationship between study hours, sleep hours, and performance.
- Training and visualizing a Decision Tree Classifier.
- Predicting performance for new student observations.
- Evaluating the model using a train-test split and accuracy score.

## 2. Experiments and Challenges

Completed the following experiments:
- Tested additional combinations of study hours and sleep hours.
- Added two new labelled observations and retrained the model.
- Compared Decision Tree models with `max_depth` values of 1, 2, and 3.
- Explored other factors that may influence student performance.
- Investigated the limitations of training a model on a very small dataset.

## 3. Key Observations and Conclusions

- Decision Tree predictions depend on the patterns present in the training data.
- Adding new labelled observations can change the model's predictions.
- Restricting tree depth changes model complexity and may lead to underfitting.
- Study hours and sleep hours alone cannot fully explain student performance.
- A model trained on only ten observations may not generalize reliably to unseen data.

## 4. AI Assistance Disclosure

ChatGPT was used to assist with understanding the laboratory tasks, developing and explaining Python code, interpreting model outputs, and preparing observations and reflection answers.

The implementation was verified by checking the dataset structure and values against the provided dataset and by executing the notebook cells to confirm that the code ran and produced outputs.