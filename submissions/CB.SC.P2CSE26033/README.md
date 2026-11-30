# Lab 01 – Teaching a Machine to Learn

**Name:** Sree Hari R
**Roll No.:** CB.SC.P2CSE26033
**Course:** 26CS738 – Deep Learning

## Files

| File | Description |
|---|---|
| `Lab_01.ipynb` | Completed and executed notebook with code, outputs, plots and observations |
| `README.md` | This summary |

**Requirements:** Python 3, pandas, matplotlib, scikit-learn. Run all cells from top to bottom (Jupyter or Google Colab).

## Implementation

1. **Dataset:** built the 10-row Study/Sleep/Performance table in pandas and inspected its shape, data types, summary statistics and class counts (Low 3, Medium 3, High 4).
2. **Visualisation:** drew a scatter plot of Study Hours vs Sleep Hours with a separate colour and marker for each class.
3. **Model:** trained a `DecisionTreeClassifier` (scikit-learn, `random_state=42`) on all 10 rows.
4. **Tree interpretation:** showed the tree with `plot_tree` and `export_text`. The root split is `Study_Hours <= 2.5`.
5. **Predictions:** predicted 4 new students, such as 3 h study with 8 h sleep, and compared the results with intuition.
6. **Evaluation:** did a stratified 70/30 train/test split, trained a fresh tree on the 7 training rows, and reported actual vs predicted labels and the accuracy.

## Experiments and challenges

- **Change the input:** 3 more inputs, including some outside the training range (10 h study with 3 h sleep, 0 h study with 10 h sleep).
- **Modify the data:** added 2 Medium rows, (3, 9) and (6, 4), and retrained. The tree structure changed, and two predictions changed from High to Medium.
- **Change the model:** compared `max_depth` = 1, 2 and 3, which gave 2, 3 and 4 leaves and training accuracy of 0.7, 0.9 and 1.0.
- **Question the data and investigate a limitation:** listed other factors that affect performance and explained why 10 rows is not enough.
- Answered all 7 reflection questions.

## Key observations

- Study hours is the main feature. Sleep hours is used only once, to separate the two students who studied 5 hours.
- The full tree fits the training data 100 %, but some predictions are counter-intuitive. For example, 3 h study with 8 h sleep is predicted **High**.
- Test accuracy was **0.667** (2 of 3). The (3 h, 6 h) Medium student was predicted Low. Across 5 different splits, accuracy ranged from 0.33 to 0.67. With only 3 test rows this number is not reliable. It only demonstrates the evaluation procedure.
- Depth 1 underfits because it never predicts Medium. Depth 3 builds a rule around a single student. Depth 2 is a reasonable balance.

## Conclusion

The lab demonstrates the basic machine-learning workflow: prepare data, separate features from the target, train a model, read its rules, predict new cases, and evaluate the model on unseen data. Because the dataset is so small, the results show how the process works and are not real conclusions about student performance.

## AI assistance

An AI assistant (Claude) was used to help write the notebook code and the first drafts of the explanations. Checks performed:

1. Compared the dataset row by row with the table in the lab instructions.
2. Cross-checked the tree rules from `export_text` with the scatter plot and the predictions.
3. Re-ran the train/test split with several `random_state` values to confirm the accuracy figures.
4. Restarted the kernel and ran the notebook from top to bottom with no errors.
