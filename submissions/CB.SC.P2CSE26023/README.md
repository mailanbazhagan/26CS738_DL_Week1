# Lab 01 – Teaching a Machine to Learn

Name: Pragadeeswaran D

Roll number: CB.SC.P2CSE26023

## Implementation
`Lab_01.ipynb` trains a scikit-learn `DecisionTreeClassifier` (criterion `log_loss`, seed `23`) to predict student `Performance` (Low/Medium/High) from `Study_Hours` and `Sleep_Hours`. The instructor's 10-row dataset is used unchanged.

## Experiments and challenges
- Tasks 1-6: data inspection, plots, training, tree plot and rules, predictions on new inputs, and a stratified 70/30 train/test evaluation (also repeated over 200 seeds to show how noisy a 3-row test set is).
- Challenge 1: unusual and out-of-range inputs.
- Challenge 2: two clearly labelled synthetic rows added to a copy of the data, then retrained and compared.
- Challenge 3: `max_depth` of 1, 2, 3 and None.
- Challenges 4 and 5 (other factors, limitation of ten observations) and all seven reflection questions are answered in the notebook.

## Key observations and conclusions
- Training accuracy is 1.00, but test accuracy is 0.67 on the seed-23 split and 0.55 (std 0.18) over 200 splits.
- Study hours matter most (importance 0.79); the sleep split depends on a single training row.
- The tree gives confident answers for impossible inputs and changes noticeably when two rows are added.
- Results from 10 rows are only illustrative, not evidence of real-world performance.

## How to run
Open `Lab_01.ipynb` and run all cells (needs pandas, matplotlib and scikit-learn).

## AI disclosure
I used AI tools for this lab. ChatGPT provided the initial scaffold and suggested the settings (`log_loss`, seed 23). Claude (Anthropic) helped write the code for Tasks 2-6 and the challenges and drafted the observations, reflection answers and this README, which I then reviewed and reworded.

Checks used to verify the generated code and outputs (in the notebook's *Verification checks* cell):
1. The dataframe matches the ten rows in the lab instructions (`assert`).
2. Hand-written rules copied from the tree plot reproduce `model.predict` on the training rows, new observations and unusual inputs.
3. Manually computed test accuracy equals `accuracy_score`.
4. The train/test split was repeated with 200 seeds to confirm the single-split accuracy was not representative.
