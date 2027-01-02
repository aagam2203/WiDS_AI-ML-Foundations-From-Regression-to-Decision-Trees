# Week 3 · Draw the line, ask the questions

> Perceptron, logistic regression, softmax, metrics, decision trees, and the Titanic project begins · about **7 hours**

This is the week where everything comes together. You meet three ways to classify things: **draw a line** (perceptron, logistic regression), **pick the most likely class** (softmax), and **ask a chain of questions** (decision trees). You also learn how to tell whether a classifier is actually good, and you start the project.

## What is in this folder

| File | What it is |
|---|---|
| [`Week3_Guide.pdf`](Week3_Guide.pdf) | The main reading (12 pages): classification, the perceptron, logistic regression, softmax, precision and recall, decision trees, which model when. Practice questions and answers. |
| [`Week3_CheatSheet.pdf`](Week3_CheatSheet.pdf) | One page to keep |
| [`notebooks/05_logistic_regression_and_metrics.ipynb`](notebooks/05_logistic_regression_and_metrics.ipynb) | Perceptron and logistic regression from scratch, softmax on iris flowers, confusion matrix, precision, recall, the threshold dial |
| [`notebooks/06_decision_trees.ipynb`](notebooks/06_decision_trees.ipynb) | Gini and entropy, a tree built from scratch, depth and overfitting, a fair comparison of three models |
| [`../project/`](../project/) | **The Titanic project.** This week: read the brief, finish Part A |

## By the end of this week you can

- run a perceptron update by hand
- explain the sigmoid, log loss and why logistic regression is trained by gradient descent
- turn scores into probabilities with softmax
- read a confusion matrix and compute precision, recall and F1
- pick a good question for a tree using impurity
- say when you would choose each model

## Your plan (about 7 hours)

| Day | Do | Time |
|---|---|---|
| 1 | Guide sections 1 to 3. Watch *Logistic Regression* | 1 h 15 min |
| 2 | Guide sections 4 and 5. Watch *Confusion Matrix* and *Sensitivity and Specificity* | 45 min |
| 3 | **Notebook 5**, parts A to C | 1 h |
| 4 | **Notebook 5**, parts D to F | 45 min |
| 5 | Guide sections 6 and 7. Watch *Entropy* and *Decision and Classification Trees* | 45 min |
| 6 | **Notebook 6** | 1 h 15 min |
| 7 | **Titanic project:** read the brief, open the starter notebook, finish Part A | 1 h |
| 8 | **Practice questions** and the checklist | 30 min |

*(Eight short sessions. Merge two of them on a busy day.)*

## Videos

| Watch | Video | Goes with |
|---|---|---|
| ★ | [Logistic Regression](https://youtu.be/yIYKR4sgzI8) | Section 3 |
| ★ | [Machine Learning Fundamentals: The Confusion Matrix](https://youtu.be/Kdsp6soqA7o) | Section 5 |
| ★ | [Machine Learning Fundamentals: Sensitivity and Specificity](https://youtu.be/vP06aMoz4v8) | Section 5 (recall is sensitivity) |
| ★ | [Entropy, Clearly Explained](https://youtu.be/YtebGVx-Fxw) | Section 6 |
| ★ | [Decision and Classification Trees, Clearly Explained](https://youtu.be/_L39rN6gz7Y) | Section 6 |
| optional | [Neural Networks Part 5: ArgMax and SoftMax](https://youtu.be/KpKog-L9veg) | Section 4 |
| optional | [Neural Networks Part 6: Cross Entropy](https://youtu.be/6ArSys5qHAU) | Log loss |
| optional | [Logistic Regression, Details Part 2: Maximum Likelihood](https://youtu.be/BfKanl1aSG0) | Section 3 |
| optional | [ROC and AUC](https://youtu.be/4jRBRDbJemM) | Section 5, going further |
| optional | [How to Prune Trees](https://youtu.be/D0efHEJsfHo) | Section 6 |
| optional | [Classification Trees in Python, from Start-to-Finish](https://youtu.be/q90UDEgYqeI) | Notebook 6, going further |
| for the project | [One-Hot, Label, Target and K-Fold Target Encoding](https://youtu.be/589nCGeWG1w) | Turning columns into numbers |

There is no good short video for the perceptron, so read guide section 2 and run Notebook 5, part B.

## Documentation

- [scikit-learn: model evaluation (precision, recall, F1)](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [scikit-learn: decision trees](https://scikit-learn.org/stable/modules/tree.html)
- [scikit-learn: linear models (logistic regression)](https://scikit-learn.org/stable/modules/linear_model.html)

## Checkpoint

- [ ] I can run a perceptron update by hand.
- [ ] I can draw the sigmoid and say what the score means.
- [ ] I can explain why log loss punishes confident mistakes.
- [ ] I can compute softmax probabilities.
- [ ] I can fill in a confusion matrix and compute precision, recall and F1.
- [ ] I can pick the better of two tree questions using Gini.
- [ ] I opened the Titanic project and did Part A.

**Send your mentors:** your Part A notes (the two plots of your own and one sentence about each).

## Matches the lecture slides

Lec 7 to 8 (logistic regression, softmax, evaluation measures) and Lec 11 (decision trees). The perceptron has no lecture of its own before the neural network lectures, so section 2 of the guide is written fresh and sets you up for them.
