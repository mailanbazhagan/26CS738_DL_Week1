# Lab 01 – Teaching a Machine to Learn

**Name:** Mohammad Liyakat Ali
**Roll number:** CB.SC.P2CSE26038
**Course:** 26CS738 – Deep Learning (M.Tech. CSE, Semester II)

## Implementation completed

All work is in `Lab_01.ipynb`. It runs top to bottom with Python 3, pandas, matplotlib and scikit-learn.

- **Task 1:** built the 10-row dataset as a pandas DataFrame and inspected its shape, column names, dtypes, summary statistics and class counts (4 High, 3 Low, 3 Medium). Identified `Study_Hours` and `Sleep_Hours` as features and `Performance` as the target.
- **Task 2:** scatter plot of study vs. sleep hours with a distinct colour and marker per class, a legend, title, axis labels and grid.
- **Task 3:** trained a `DecisionTreeClassifier` (`random_state=42`) on the full dataset.
- **Task 4:** visualised the tree with `plot_tree` and `export_text`. The root split is `Study_Hours ≤ 2.5`.
- **Task 5:** predicted five new students and compared the predictions with intuition.
- **Task 6:** used a 70/30 stratified train/test split and trained a fresh tree on the training part. Test accuracy was 0.67 (2 of 3 correct). I repeated the split with 20 random seeds to show how unstable the score is.

## Experiments and challenges attempted

1. **Change the input:** five more inputs, including boundary values (2.5 h study, 7.5 h sleep) and values outside the training range.
2. **Modify the data:** added (6, 4) → Medium and (3, 8) → Medium, then retrained. Sleep moved up the tree, and 3 of 5 earlier predictions changed.
3. **Change the model:** trained trees with `max_depth` set to 1, 2 and 3 (training accuracy 0.7, 0.9 and 1.0). The depth-1 tree can never predict Medium.
4. **Question the data:** listed other factors that affect performance (study quality, prior knowledge, attendance, health/stress, exam difficulty, circumstances).
5. **Investigate a limitation:** discussed coverage gaps, memorisation, high variance and unreliable evaluation with 10 rows.

All seven reflection questions are answered in the notebook.

## Key observations and conclusions

- Study hours are the dominant feature (importance ≈ 0.77). Sleep only matters for students in the 2.5–5.5 h study band.
- The full tree fits the training data perfectly (100%) but makes questionable extrapolations, e.g. 9 h study with 4 h sleep → High, and 3 h study with 8 h sleep → High.
- Adding just two rows changed the tree structure, which shows how sensitive a model trained on tiny data is.
- With a 3-row test set, accuracy ranged from 0.00 to 0.67 across random splits (mean ≈ 0.52). The procedure matters more than the number, and no claim of real-world accuracy can be made.
- The depth-2 tree is arguably the most trustworthy: each of its rules is supported by several examples, while the depth-3 rule rests on a single student.

## Use of AI coding assistants

An AI coding assistant (Claude) helped draft the notebook code, structure and explanations. I reviewed, ran and understood all of it. Verification checks I performed:

1. Compared the DataFrame row by row against the dataset table in the lab instructions.
2. Traced several rows by hand through the printed tree rules and confirmed the results match `model.predict`.
3. Confirmed the test split has 3 rows that are absent from the training set, and that accuracy = correct ÷ 3.
4. Restarted the kernel and ran all cells top to bottom with a fixed seed, getting identical results.
