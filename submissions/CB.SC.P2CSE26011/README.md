# Lab 01 – Teaching a Machine to Learn

**Course:** 26CS738 – Deep Learning  
**Student:** Karthika S  
**Roll Number:** `cb.sc.p2cse26011`  
**Notebook:** `Lab_01.ipynb`

## 1. Overview

This laboratory exercise demonstrates a basic machine-learning workflow using a small dataset about student study habits and academic performance. A Decision Tree Classifier is trained to learn relationships between the input features and a performance label, make predictions for new observations, and evaluate its predictions on unseen data.

The exercise focuses on understanding how a machine-learning model learns from examples, rather than building a production-ready predictor.

## 2. Implementation

The notebook covers the following work:

1. **Dataset creation and inspection** – create and examine a dataset containing study-hours and sleep-hours information with a corresponding performance label.
2. **Feature and target identification** – use study hours and sleep hours as input features and the performance label as the target.
3. **Data visualisation** – visualise the dataset and interpret the relationship between the input features and the target.
4. **Model training** – train a Decision Tree Classifier using the prepared data.
5. **Prediction** – use the trained model to predict performance for at least three new combinations of study hours and sleep hours, and present the inputs and predictions in a table.
6. **Model visualisation** – display the learned decision tree to understand the conditions and decision paths used to produce predictions.
7. **Train–test evaluation** – split the observations into training and testing subsets (approximately 70:30), train a fresh classifier on the training subset, and compare actual and predicted labels using classification accuracy.

## 3. Experiments and Hands-on Challenges

The notebook addresses the required experimental activities:

- **Changing the input:** test additional combinations of study hours and sleep hours and interpret the resulting predictions.
- **Modifying the dataset:** add two observations with selected feature values and performance labels, retrain the model, and observe whether its predictions change.
- **Changing model depth:** compare decision trees with maximum depths of 1, 2, and 3 to examine how restricting tree depth changes the model structure and decisions.
- **Questioning the features:** consider other factors that may influence academic performance, such as attendance, prior knowledge, learning environment, time management, health, and study quality.
- **Investigating limitations:** discuss why a model trained on only ten observations may make unreliable predictions for new cases.

## 4. Key Observations and Conclusions

- A machine-learning model learns patterns from examples supplied during training and uses those patterns to make predictions on new inputs.
- Study hours and sleep hours are the **features**; the performance label is the **target** the model learns to predict.
- A decision tree represents its learned decisions as a sequence of feature-based conditions arranged in nodes and branches. The final leaf gives the predicted class.
- Changing input values or adding training observations can change the learned decision boundaries and predictions.
- Limiting the maximum tree depth makes the tree simpler and easier to interpret, but may also restrict the patterns it can learn.
- Testing on observations that were not used for training provides an estimate of how the model may perform on unseen data.
- The dataset is very small (ten original observations). Consequently, the test set is also very small, and the reported accuracy can vary considerably depending on the train–test split. The accuracy should not be treated as evidence that the model generalises reliably.
- Study hours and sleep hours alone cannot fully explain academic performance. Other personal, educational, and environmental factors may also affect the outcome.

**Overall conclusion:** The exercise demonstrates the main stages of a supervised machine-learning workflow: preparing data, selecting features and a target, training a classifier, making predictions, visualising learned decisions, and evaluating performance. It also highlights the importance of data quality, sufficient training examples, and cautious interpretation of evaluation results.

## 5. Reflection Questions

The notebook includes responses to all seven reflection questions:

1. What it means for a machine to learn.
2. What information was provided to the model during training.
3. The difference between a feature and a target variable.
4. Why a model must be tested using observations not used during training.
5. Why a trained model does not always make correct predictions.
6. What can happen when training data contains incorrect or misleading examples.
7. How the decision tree represents the model's learned decision process.

## 6. AI Assistance Disclosure

I was using assistance of AI for understanding the task and debugging, interpreting machine-learning concepts, and improving the clarity of explanations and diagrams.


The student submission folder should contain:

```text
submissions/
└── cb.sc.p2cse26011/
    ├── Lab_01.ipynb
    └── README.md
```

## 8. Submission Checklist

Before opening the pull request:

- [ ] The notebook is named `Lab_01.ipynb`.
- [ ] The notebook is saved inside `submissions/cb.sc.p2cse26011/`.
- [ ] All relevant code cells have been executed and outputs are visible.
- [ ] Dataset inspection, visualisations, predictions, and decision-tree output are included.
- [ ] The required hands-on challenges and all reflection questions are addressed.
- [ ] Observations and interpretations are recorded in Markdown cells.
- [ ] The notebook runs from beginning to end without errors in the intended environment.
- [ ] This student-level `README.md` is included.
- [ ] The pull request contains only this student's submission files.
- [ ] The pull request description includes the student's name and roll number, a summary of the work and observations, confirmation that the notebook was checked, and the AI assistance disclosure.

## 9. GitHub Submission

The laboratory uses the Fork-and-Pull-Request workflow.

- **Instructor repository:** `mailanbazhagan/26CS738_DL_Week1`
- **Student fork:** `Karthika1403/26CS738_DL_Week1`

Suggested Git commands (run from the cloned repository):

```bash
git add submissions/cb.sc.p2cse26011/Lab_01.ipynb submissions/cb.sc.p2cse26011/README.md
git commit -m "Add Lab 01 submission"
git push origin <your-branch-name>
```

After pushing, open a pull request from the student fork to the instructor's repository, targeting the branch specified by the instructor.

**Pull request title format:**

```text
cb.sc.p2cse26011 – Lab 01 – Teaching a Machine to Learn
```

If corrections are requested, update the same branch and pull request. The submission is complete only after the pull request has been reviewed and accepted.
