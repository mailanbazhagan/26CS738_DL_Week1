# Laboratory Exercise 1 – Teaching a Machine to Learn

**Student:** Meghavarshini S A  
**Roll Number:** CB.SC.P2CSE26018
**Course:** 26CS738 – Deep Learning

## Implementation completed

Created a Pandas dataframe using the ten observations in the laboratory handout. Inspected the dataset, visualised the relationship between study hours and sleep hours, trained a Scikit-learn Decision Tree Classifier, visualised the tree, predicted performance for new observations, and evaluated a fresh model using a 70:30 train-test split.

## Experiments and challenges attempted

* Predicted performance for three new input combinations.
* Tried three additional input combinations.
* Added two labelled observations and retrained the classifier.
* Compared decision trees with maximum depths of 1, 2, and 3.
* Discussed other factors that may affect student performance and limitations of a small dataset.

## Key observations and conclusions

The full-data decision tree uses Study\_Hours at its root. It uses Sleep\_Hours for a further split in one branch. In the reproducible 70:30 stratified evaluation, the test accuracy is 66.67% (2 correct predictions out of 3). Since the dataset contains only ten original observations, this score is highly sensitive to the split and does not establish that the model generalises well.

## AI coding assistant usage

An AI coding assistant helped organise the notebook, draft and explain code, and prepare interpretations. The implementation and outputs were checked by verifying the input dataset against the handout and executing the notebook to inspect its predictions and evaluation calculation.

## Files

* `Lab_01.ipynb` – completed notebook with code, outputs, visualisations, challenges, and reflection answers.

