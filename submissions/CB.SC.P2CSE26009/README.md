# Lab 01 – Teaching a Machine to Learn

**Name:** Kada Lekhya Manaswi
**Roll No:** CB.SC.P2CSE26009

## Implementation
- Created the 10-row dataset in pandas and inspected its shape, data types and class counts.
- Plotted Study Hours vs Sleep Hours, coloured by Performance.
- Trained a Decision Tree classifier and visualised the tree.
- Predicted the performance of 5 new students.
- Evaluated a fresh tree on a 70/30 train–test split.

## Experiments / Challenges
- Tried new inputs, including unusual ones (10 study hrs, 3 sleep hrs).
- Added 2 new rows, retrained, and compared predictions.
- Compared trees with max_depth = 1, 2 and 3.
- Answered the challenge questions and all reflection questions.

## Key Observations
- Study_Hours is the root node; Sleep_Hours is used only once.
- Test accuracy was 0.67 (2 of 3), but with only 3 test rows this is not reliable.
- Adding just 2 rows changed 3 of 5 predictions, so the model is very sensitive to small data.
- Depth 1 underfits; depth 3 fits training data perfectly but risks overfitting.

## AI Assistance
I used Claude (AI assistant) to help write the code step by step. I ran every
cell myself, checked the dataset against the lab sheet, and traced predictions
by hand through the tree to verify them.