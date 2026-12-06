# Lab 01 – Teaching a Machine to Learn

**Name:** Pratik Chuwai Subedi
**Roll Number:** CB.SC.P2CSE26040
**Course:** 26CS738 – Deep Learning (M.Tech. CSE, Semester II)

## Implementation completed
`Lab_01.ipynb` covers all six tasks of the exercise:
1. Built a pandas DataFrame from the ten given observations and inspected its shape, dtypes, summary statistics and class counts.
2. Plotted Study Hours vs Sleep Hours as a scatter plot, with colours and markers per performance class, a legend, a title, axis labels and a grid.
3. Trained a scikit-learn `DecisionTreeClassifier` on the full dataset, with the features separated from the target.
4. Visualised the tree with `plot_tree` and printed its rules with `export_text`. The root node splits on `Study_Hours <= 2.5`.
5. Predicted the performance category of five new (study, sleep) combinations and presented them in a table.
6. Did a 70/30 stratified train–test split (`random_state=42`), trained a fresh tree on the training rows only, and reported actual vs predicted labels and accuracy.

## Experiments and challenges attempted
- **Change the input:** tested five further (study, sleep) pairs.
- **Modify the data:** added two Medium examples, retrained, and compared predictions with the original model.
- **Change the model:** compared trees with `max_depth` = 1, 2 and 3.
- **Question the data:** listed other factors that affect performance.
- **Investigate a limitation:** explained why ten observations are unreliable.
- All seven reflection questions are answered in the notebook.

## Key observations
- Study hours is the most informative feature (feature importance about 0.77 vs 0.23 for sleep). The tree separates Low from the rest with a single study-hours split.
- A full-depth tree reaches 100 % training accuracy, which says nothing about how well it generalises.
- The test split has only 3 rows, so test accuracy (2/3 ≈ 0.67 in my run, with one Medium student misclassified as Low) is extremely noisy and only demonstrates the evaluation procedure.
- Adding just two rows changed several predictions, so the model is very sensitive to its training data.
- Depth 1 underfits (70 % training accuracy), depth 2 gives 90 %, and depth 3 fits every training row.
- The tree cannot extrapolate. For example, (7 study, 3 sleep) is predicted High simply because no training row has low sleep.

## Use of AI coding assistants
I used an AI assistant (Claude) to help generate the notebook code and draft the written explanations. I reviewed the work and verified it by:
1. comparing the dataframe against the ten rows given in the lab sheet;
2. hand-tracing predictions through the printed tree rules and confirming they match `predict`;
3. checking the split sizes (7 train / 3 test); and
4. running the notebook from top to bottom without errors.

I understand the code and can explain or modify it on request.
