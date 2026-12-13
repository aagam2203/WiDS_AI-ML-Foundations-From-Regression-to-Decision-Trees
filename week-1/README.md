# Week 1 · Fit a line, learn how to learn

> Optimization, linear regression and gradient descent · about **7 hours**

This week you learn the one idea under almost all of machine learning: **start with a guess, measure how wrong it is, and nudge it to be a little less wrong.** You will do it with the simplest model there is, a straight line.

## What is in this folder

| File | What it is |
|---|---|
| [`Week1_Guide.pdf`](Week1_Guide.pdf) | The main reading (10 pages): the learning loop, loss, gradient descent, closed form, a first look at overfitting. Practice questions and answers at the end. |
| [`Week1_CheatSheet.pdf`](Week1_CheatSheet.pdf) | One page to keep: formulas, pictures and a self-test |
| [`notebooks/01_numpy_matplotlib_primer.ipynb`](notebooks/01_numpy_matplotlib_primer.ipynb) | NumPy and Matplotlib from scratch, with four small exercises |
| [`notebooks/02_line_fitting.ipynb`](notebooks/02_line_fitting.ipynb) | Fit a line with a formula **and** with gradient descent, compare them, and see what the learning rate and scaling do |

## By the end of this week you can

- explain the learning loop in four steps
- compute the loss of a line by hand
- do gradient descent steps with a pencil, and say why the step size matters
- fit a line with a formula **and** with gradient descent, and see they agree

## Your plan (about 7 hours)

| Day | Do | Time |
|---|---|---|
| 1 | Guide sections 1 to 3. Watch *A Gentle Introduction to Machine Learning* and *Fitting a line to data* | 1 h 15 min |
| 2 | **Notebook 1** (NumPy and Matplotlib primer) | 1 h |
| 3 | Guide sections 4 and 5. Watch *Gradient Descent, Step-by-Step* | 1 h 10 min |
| 4 | **Notebook 2**, parts A to D | 1 h |
| 5 | **Notebook 2**, parts E to H | 1 h |
| 6 | Guide sections 6 to 8, then the **practice questions** | 1 h 30 min |
| 7 | Tick the checklist, write 3 lines on what you learned | 30 min |

## Videos

*Checked against the creator's own index. Skim them before sharing with others.*

| Watch | Video | Goes with |
|---|---|---|
| ★ | [A Gentle Introduction to Machine Learning](https://youtu.be/Gv9_4yMHFhI) | Guide section 1 |
| ★ | [Fitting a line to data (least squares)](https://youtu.be/PaFPbb66DxQ) | Sections 2 to 3 |
| ★ | [Gradient Descent, Step-by-Step](https://youtu.be/sDv4f4s2SB8) | Section 5 |
| optional | [The Essence of Linear Regression](https://youtu.be/aFDOzpTeg0s) | Section 6 |
| optional | [Maximum Likelihood](https://youtu.be/XepXtl9YKwc) | Section 7 |
| optional | [Essence of Linear Algebra (3Blue1Brown playlist)](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | Matrices and the normal equation |

## Learn the tools

- [NumPy: learn](https://numpy.org/learn)
- [Matplotlib: quick start guide](https://matplotlib.org/stable/users/explain/quick_start.html)

## Checkpoint

Before moving to Week 2, you should be able to tick all of these (they are also at the end of the guide):

- [ ] I can draw the four-step learning loop from memory.
- [ ] I can compute MSE by hand for three points.
- [ ] I can do gradient descent steps with a pencil.
- [ ] I can say what goes wrong with a too-big learning rate.
- [ ] I fitted a line with the formula and with gradient descent, and the answers agreed.
- [ ] I can explain why we scale inputs and what overfitting looks like.

**Send your mentors:** your 3-line summary, and the loss-curve plot from Notebook 2, part E.

## If you get stuck

- *The notebook says "not answered yet".* That is expected for the exercises. Replace `None` with your answer, then run the check cell below it.
- *Gradient descent gives `nan` or huge numbers.* The learning rate is too big. Divide it by 10.
- *You are not sure about a formula.* Look at the worked example next to it in the guide, and do the example with different numbers.

## Matches the lecture slides

Lec 1 to 4 (introduction, linear regression, optimization, gradient descent). Section 7 of the guide previews an idea from Lec 6.
