# Week 2 · Don't memorize, learn the pattern

> SGD, overfitting, Ridge and LASSO, MLE and MAP, and your first classifier · about **7 hours**

Last week you taught a line to fit some points. This week the question is: **how do we know a model will work on data it has never seen?** You will learn why models can try too hard, how to catch it, and how a small penalty keeps them honest. Then you meet naive Bayes, a classifier that works by counting.

## What is in this folder

| File | What it is |
|---|---|
| [`Week2_Guide.pdf`](Week2_Guide.pdf) | The main reading (11 pages): SGD, catching overfitting, bias and variance, Ridge and LASSO, the belief view (MAP), naive Bayes. Practice questions and answers. |
| [`Week2_CheatSheet.pdf`](Week2_CheatSheet.pdf) | One page to keep |
| [`notebooks/03_overfitting_and_regularization.ipynb`](notebooks/03_overfitting_and_regularization.ipynb) | SGD, overfitting, cross-validation, bias and variance, **Ridge from scratch**, LASSO, a real dataset |
| [`notebooks/04_naive_bayes_from_scratch.ipynb`](notebooks/04_naive_bayes_from_scratch.ipynb) | Naive Bayes for words and for numbers, built by hand |

## By the end of this week you can

- explain why SGD takes small noisy steps and why that is useful
- spot overfitting with a validation set or cross-validation
- explain bias and variance with a picture
- say how Ridge and LASSO differ and why LASSO gives exact zeros
- compute a naive Bayes prediction by hand, including smoothing

## Your plan (about 7 hours)

| Day | Do | Time |
|---|---|---|
| 1 | Guide sections 1 to 3. Watch *Stochastic Gradient Descent*, *Cross Validation* and *Bias and Variance* | 1 h 30 min |
| 2 | Guide sections 4 and 5. Watch *Ridge*, *Lasso* and *Ridge vs Lasso Visualized* | 1 h 15 min |
| 3 | **Notebook 3**, parts A to D | 1 h |
| 4 | **Notebook 3**, parts E to H | 1 h |
| 5 | Guide section 6. Watch *Bayes' Theorem* and *Naive Bayes* | 45 min |
| 6 | **Notebook 4** | 1 h 15 min |
| 7 | **Practice questions** and the checklist | 45 min |

## Videos

| Watch | Video | Goes with |
|---|---|---|
| ★ | [Stochastic Gradient Descent](https://youtu.be/vMh0zPT0tLI) | Section 1 |
| ★ | [Machine Learning Fundamentals: Cross Validation](https://youtu.be/fSytzGwwBVw) | Section 2 |
| ★ | [Machine Learning Fundamentals: Bias and Variance](https://youtu.be/EuBBz3bI-aA) | Section 3 |
| ★ | [Regularization Part 1: Ridge (L2) Regression](https://youtu.be/Q81RR3yKn30) | Section 4 |
| ★ | [Regularization Part 2: Lasso (L1) Regression](https://youtu.be/NGf0voTMlcs) | Section 4 |
| ★ | [Ridge vs Lasso Visualized (why Lasso can set parameters to 0)](https://youtu.be/Xm2C_gTAl8c) | Section 4, figure 7 |
| ★ | [Bayes' Theorem, Clearly Explained](https://youtu.be/9wCnvr7Xw4E) | Section 6 |
| ★ | [Naive Bayes](https://youtu.be/O2L2Uv9pdDA) | Section 6 |
| optional | [Gaussian Naive Bayes](https://youtu.be/H3EjCKtlVog) | Numbers instead of words |
| optional | [Maximum Likelihood for the normal distribution](https://youtu.be/Dn6b9fCIUpM) | Section 5 |

## Documentation

- [scikit-learn: linear models (Ridge, Lasso)](https://scikit-learn.org/stable/modules/linear_model.html)
- [scikit-learn: naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html)
- [scikit-learn: cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)

## Checkpoint

- [ ] I can explain SGD, batch size and epoch.
- [ ] I can draw the training and validation curves and mark the sweet spot.
- [ ] I can describe bias and variance using a dartboard.
- [ ] I can write the Ridge and LASSO losses and say what λ does.
- [ ] I know why a diamond gives exact zeros and a circle does not.
- [ ] I computed a naive Bayes answer by hand, with smoothing.

**Send your mentors:** your answer to practice question 6 (the naive Bayes one), and the Ridge validation curve from Notebook 3, part E.

## Matches the lecture slides

The second half of Lec 4 (SGD), Lec 6 (regularization, MLE, MAP) and Lec 9 to 10 (naive Bayes; you can skip the GDA part). Bias and variance get only a short slide in the course, so the guide gives them a full section.
