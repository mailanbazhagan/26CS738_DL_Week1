# Lab 01 — Teaching a Machine to Learn

Course — 26CS738 Deep Learning  
Name — Priyadharsinee N S 
Roll number — CB.SC.P2CSE26024

## Implementation

I used pandas to inspect ten labelled observations, Matplotlib to visualise the data and the trained tree, and scikit-learn to build a decision tree classifier. The inputs are study hours and sleep hours. The predicted performance category is Low, Medium, or High.

The notebook contains the dataset inspection, scatter plot, decision tree, predictions, held-out evaluation, hands-on challenges, and reflection answers. To reproduce the results, open `Lab_01.ipynb` in Google Colab and select **Runtime → Run all**.

## Experiments and observations

- The original decision tree used 2.5 study hours as its first threshold. I tested it on six new combinations of study and sleep hours.
- I trained a fresh tree on seven observations and evaluated it on the three held-out observations. It classified all three correctly, giving 100% test accuracy. A single error would change the score by about 33 percentage points, so this result gives limited evidence about performance on new data.
- After adding two hypothetical labelled observations and retraining the tree, the prediction for 1 study hour and 8 sleep hours changed from Low to High. The prediction for 8 study hours and 5 sleep hours changed from Medium to Low.
- The trees with maximum depths of 1, 2, and 3 achieved training accuracies of 70%, 90%, and 100%, respectively. Allowing more splits improved the fit to these ten training rows.

## AI assistance and verification

I asked ChatGPT for help with the Python code and understanding the decision tree results.  
I checked the dataset against the lab instructions, confirmed the train–test split, and verified the accuracy.