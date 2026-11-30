# Lab 01 — Teaching a Machine to Learn

**Name:** Milan Johnson S  
**Roll number:** CB.SC.P2CSE26034  
**Course:** 26CS738 — Deep Learning  
**Programme:** M.Tech. CSE, Amrita School of Computing, Coimbatore

## Implementation

The notebook creates the ten observations from the lab sheet, inspects the dataset,
plots the observations by performance category, and trains a scikit-learn decision
tree classifier to predict Low, Medium, or High from study and sleep hours. It
visualizes the learned tree and makes predictions for new inputs. A separate
decision tree is trained on a reproducible stratified 70/30 train–test split.

## How to run

1. Open `Lab_01.ipynb` in Jupyter Notebook or Google Colab.
2. In a local Python environment, install the dependencies if required:
   `pip install pandas matplotlib scikit-learn jupyter`.
3. Restart the kernel and run all code cells from top to bottom.
4. Inspect the tables, plots, printed rules, test results, and verification checks.

## Challenges and experiments

- Tested three initial and three additional new observations.
- Added two hypothetical observations, retrained the model, and compared its
  predictions on the same six inputs.
- Trained trees with maximum depths 1, 2 and 3 and compared their structures.
- Discussed other influences on performance and the limitations of ten rows.
- Answered all seven reflection questions.

## Key results

- The original model's root uses Study_Hours <= 2.5.
- The held-out split has 7 training and 3 testing observations. Two test predictions
  are correct, giving 66.67% test accuracy.
- Adding two hypothetical examples changes 2 of the 6 probe predictions.
- Depth limits of 1, 2 and 3 produce training accuracies of 70%, 90% and 100%,
  respectively. Training accuracy is not evidence of generalization.
- The data are illustrative; the model is not a reliable predictor of real student performance.

## AI assistance and verification

ChatGPT assisted with code, example selection, execution, output verification,
initial interpretations and README drafting. The code cells were executed and
their outputs captured using Python/IPython. The notebook includes assertions
checking dataset dimensions and class counts, disjoint train/test indices,
accuracy arithmetic, and non-duplicated probe inputs; these checks passed in the
assistant's execution environment. The student should personally restart the
kernel, run all cells, and verify and understand the outputs before final submission.

## Files

- `Lab_01.ipynb` — completed notebook with code, executed outputs, plots,
  observations, experiments, reflection answers, and conclusion.
