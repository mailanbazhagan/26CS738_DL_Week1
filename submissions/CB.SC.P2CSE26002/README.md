# Lab 01 – Teaching a Machine to Learn

**Course:** 26CS738 - Deep Learning  
**Student:** Amrish Seenu R  
**Roll number:** CB.SC.P2CSE26002

## Implementation
I used pandas to create and inspect the given dataset of ten observations. The scatter plot shows the relationship between study hours, sleep hours and performance. A scikit-learn decision tree classifier was used to predict Low, Medium or High performance. I also visualised the learned decision tree and evaluated a separate model using a 70:30 train-test split.

## Experiments and observations
- Predicted three new observations and three additional combinations.
- Added two hypothetical labelled observations and retrained the classifier. Five of six investigated predictions changed.
- Compared maximum tree depths of 1, 2 and 3. The training accuracies were 70%, 90% and 100%, respectively.
- The test accuracy was 66.67% with random state 42. Only three rows were tested, so this is not a reliable estimate of generalisation.
- Study hours and sleep hours alone cannot determine academic performance.

## AI assistance and verification
ChatGPT helped generate the initial implementation, experimental examples and explanations, and executed the notebook in its environment. Automated checks confirmed the dataset dimensions, absence of missing values, valid class labels, a non-overlapping 7:3 train-test split and valid predicted labels. I will review the code, rerun the notebook and confirm the results myself before submission.
