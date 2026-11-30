# Lab 01 – Teaching a Machine to Learn

**Course:** 26CS738 – Deep Learning  
**Student:** Tanala Phanendra 
**Roll number:** CB.SC.P2CSE26029

## Implementation

`Lab_01.ipynb` uses pandas to create and inspect the ten faculty-provided observations, matplotlib to visualise them, and scikit-learn to train a decision tree classifier with `Study_Hours` and `Sleep_Hours` as features and `Performance` as the target. The notebook includes the tree diagram, six new predictions, a separate 70:30 stratified train–test evaluation (random state 42), all five challenges, and all seven reflection answers.

## Experiments and observations

- The original model fits all ten training examples and uses Study_Hours at the root (threshold 2.5 hours).
- The separate evaluation model correctly predicts two of three unseen examples (66.67% accuracy).
- Adding two hypothetical labelled observations changes two of six predictions, demonstrating sensitivity to training examples.
- Maximum depths 1, 2 and 3 give training accuracies of 70%, 90% and 100%, respectively. These are not generalisation scores.
- Study and sleep alone do not determine student performance; the tiny illustrative dataset cannot establish real-world predictive reliability.

## Running the notebook

Install Python 3 and the required libraries:

```bash
pip install pandas matplotlib scikit-learn notebook
jupyter notebook Lab_01.ipynb
```

Alternatively, upload the notebook to Google Colab and run all cells. The supplied notebook was executed end-to-end with pandas 2.2.3, matplotlib 3.10.8 and scikit-learn 1.8.0; outputs are embedded. Different library versions may produce different tree rules or split results.

## AI assistance and verification

ChatGPT assisted significantly with the notebook code, visualisations, experimental design, interpretations and README. Automated checks executed during preparation confirm the dataset shape and category counts, disjoint train/test indices, distinct new inputs, valid predicted labels and agreement between manually counted accuracy and scikit-learn accuracy. The student should rerun the notebook, personally verify these results, review the explanations, and be prepared to explain or modify the code before submission.

## Reference

[Faculty laboratory instructions](https://github.com/mailanbazhagan/26CS738_DL_Week1/blob/main/Lab_01_Instructions.pdf).
