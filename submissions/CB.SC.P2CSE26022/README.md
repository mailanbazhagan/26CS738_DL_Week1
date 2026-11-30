# Laboratory Exercise 1 – Teaching a Machine to Learn

**Course:** 26CS738 – Deep Learning Laboratory

## Objective

The objective of this experiment is to understand the basic concepts of machine learning by building a classification model. A Decision Tree Classifier is used to predict student performance based on study hours and sleep hours.

## Implementation

The experiment was implemented using Python, Pandas, Matplotlib and Scikit-learn in Google Colab.

The dataset was created with study hours, sleep hours and corresponding performance categories (Low, Medium and High).

The following steps were performed:
- Created and explored the dataset.
- Visualised the relationship between the input features and student performance.
- Trained a Decision Tree Classifier.
- Visualised and interpreted the decision tree.
- Used the trained model to predict performance for new observations.
- Evaluated the model using a training and testing split.

## Experiments and Challenges

The additional experiments included:
- Testing different combinations of study hours and sleep hours.
- Adding two new observations and comparing predictions before and after retraining.
- Comparing decision trees with maximum depths of 1, 2 and 3.
- Identifying other factors that may influence student performance.
- Examining the limitations of training a model with a small dataset.

## Observations and Takeaways

- A decision tree learns patterns from the examples provided during training.
- Study hours and sleep hours can be used as input features to predict performance categories.
- Adding new observations does not necessarily change every prediction.
- Limiting the maximum depth changes the complexity of the decision tree.
- A small dataset may not represent real-world student performance accurately.
- Testing with unseen observations helps evaluate how well a model generalises.

## Conclusion

This experiment provided an introduction to the basic machine learning workflow, including data preparation, model training, prediction and evaluation. It also demonstrated how a decision tree represents learned patterns and how dataset size and model complexity can affect predictions.


The code was executed in Google Colab, and the outputs were examined during the experiment.

AI assistance was used for guidance in resolving coding errors. 
