# Lab 01 – Teaching a Machine to Learn

**Student Name:** Aakaash Pavangat
**University Roll Number:** CB.SC.P2CSE26001
**Course:** 26CS738 – Deep Learning (M.Tech. CSE, Semester II)

## Implementation

All work is in [`Lab_01.ipynb`](Lab_01.ipynb) (Python 3, pandas, matplotlib, scikit-learn; `random_state = 42` everywhere so results are reproducible).

1. **Dataset creation and inspection** – built the 10-row dataframe, checked shape, column names, dtypes, summary statistics and class counts (Low 3, Medium 3, High 4), and separated features (`Study_Hours`, `Sleep_Hours`) from the target (`Performance`).
2. **Visualisation** – scatter plot of study vs. sleep hours with a distinct colour and marker per class, legend, title, labels and grid.
3. **Decision tree classifier** – trained `DecisionTreeClassifier` on the full dataset (depth 3, 4 leaves, 100 % training accuracy).
4. **Tree interpretation** – plotted the tree with `plot_tree` and `export_text`, and drew the decision regions in the study–sleep plane. The root node is `Study_Hours <= 2.5`.
5. **Predictions for new observations** – predicted four new students and compared the results with intuition.
6. **Train–test evaluation** – stratified 70/30 split (7 train / 3 test), fresh tree trained on the training rows only. Test accuracy was 66.7 % (2/3); I also ran 100 random splits to show how unstable this number is.

## Experiments and challenges attempted

- **Challenge 1 (change the input):** four more inputs, including one outside the training range (9, 4) and one exactly on the threshold (2.5, 7).
- **Challenge 2 (modify the data):** added (3, 9, Medium) and (6, 4, Medium), retrained, and compared predictions and decision regions before and after.
- **Challenge 3 (change the model):** trees with `max_depth` = 1, 2 and 3, comparing their structure, leaves, which classes they can predict, and training accuracy.
- **Challenge 4 (question the data):** listed other factors that affect performance.
- **Challenge 5 (limitation):** explained why ten observations give unreliable predictions.
- All seven **reflection questions** are answered in the notebook.

## Key observations and conclusions

- **Study hours dominate.** The tree's first two splits use study hours. Sleep is used only once, to separate the (5, 8) High student from the (5, 5) Medium student.
- **100 % training accuracy only means the tree memorised the data.** On held-out data, accuracy over 100 random splits ranged from 0 % to 100 % (mean ≈ 46 %), so a single test score on 3 rows means very little.
- **The model is unstable.** Removing the test rows moved the root threshold from 2.5 to 3.0. Adding just two rows changed 4 of 8 probe predictions and made sleep the second split.
- **Trees cannot extrapolate.** (9, 4) was predicted *High* because the tree never saw a sleep-deprived high-study student. Some predictions, like (3, 8) → High, rest on a single training point.
- **Depth controls complexity.** Depth 1 underfits (70 %, never predicts Medium). Depth 2 captures the main study-hours trend (90 %). Depth 3 fits every row (100 %) by adding a rule for one student, which is a sign of overfitting.
- **Overall:** this is a good demonstration of the ML workflow, but a 10-row dataset with two features cannot support reliable predictions about real students.

## AI assistance

I used an AI assistant (Claude, by Anthropic) to help draft the notebook structure, the plotting code (scatter, decision-region and multi-depth tree plots) and first drafts of the written explanations. I reviewed, executed and edited the results. To verify them, I:

1. traced every training row through the printed tree rules by hand to confirm the thresholds and the 100 % training accuracy;
2. checked that the test rows are absent from the training set, that the split is stratified, and that the misclassified test row is explained by the tree trained on the subset;
3. followed the tree by hand for each new prediction (including the edge case at the 2.5 threshold) and compared with `model.predict`;
4. re-ran the whole notebook from a fresh kernel to confirm it runs top to bottom without errors.

I understand the submitted code, experiments and results and can explain them during evaluation.
