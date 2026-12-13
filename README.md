<div align="center">

# AI/ML Foundations: From Regression to Decision Trees

**A 4-week guided project for beginners**
WiDS 2026 · Project #76 · UGAC, IIT Bombay

</div>

---

## What is this?

Machine learning powers everything from movie recommendations to medical diagnosis, but getting started can feel overwhelming. This project gives you a structured path through the core ideas, with **pictures, small worked examples and code you write yourself**, so you understand what your code is doing instead of just calling library functions.

In four weeks you will go from fitting a straight line to comparing three different classifiers on a real dataset, and presenting what you found.

## Who is it for?

Beginners. You need basic probability, basic linear algebra (vectors and matrices), basic calculus (derivatives, gradients) and some Python. NumPy and Pandas can be learned along the way, and Week 1 has a primer. **No machine learning experience is needed.**

## The four weeks

| Week | Theme | You will learn | Start here |
|---|---|---|---|
| **1** | Fit a line, learn how to learn | The learning loop, loss, gradient descent, linear regression, closed form | [`week-1/`](week-1/) |
| **2** | Don't memorize, learn the pattern | SGD, validation, bias and variance, Ridge and LASSO, MLE and MAP, naive Bayes | [`week-2/`](week-2/) |
| **3** | Draw the line, ask the questions | Perceptron, logistic regression, softmax, precision and recall, decision trees. **Titanic project starts** | [`week-3/`](week-3/) |
| **4** | Finish strong, tell the story | Fair model comparison, honest testing, explaining results. **Finish and present the project** | [`week-4/`](week-4/) |

Each week takes about **7 hours** and comes with the same kit:

- a designed **guide** (PDF) in plain words, with worked examples, practice questions and answers
- a one-page **cheat sheet** (PDF)
- two **notebooks** that you run and edit
- a **README** with a day-by-day plan and checked video links

## The project: who survived the Titanic?

Starting in Week 3 you work on a real dataset: **predict which passengers survived, compare three models fairly, and present your findings.** The goal is not the highest score. It is a fair comparison and a clear explanation. Everything you need is in [`project/`](project/).

## What is in this repo

```
.
├── README.md                          <- you are here
├── requirements.txt                   <- for running notebooks on your own computer
├── week-1/
│   ├── README.md                      <- plan, videos, checklist
│   ├── Week1_Guide.pdf
│   ├── Week1_CheatSheet.pdf
│   └── notebooks/  01_numpy_matplotlib_primer.ipynb, 02_line_fitting.ipynb
├── week-2/
│   ├── README.md
│   ├── Week2_Guide.pdf
│   ├── Week2_CheatSheet.pdf
│   └── notebooks/  03_overfitting_and_regularization.ipynb, 04_naive_bayes_from_scratch.ipynb
├── week-3/
│   ├── README.md
│   ├── Week3_Guide.pdf
│   ├── Week3_CheatSheet.pdf
│   └── notebooks/  05_logistic_regression_and_metrics.ipynb, 06_decision_trees.ipynb
├── week-4/
│   ├── README.md
│   ├── Week4_Project_Playbook.pdf
│   └── Pocket_Guide.pdf               <- the roadmap + all cheat sheets in one keepsake
└── project/
    ├── README.md
    ├── Titanic_Project_Brief.pdf
    └── titanic_starter.ipynb
```

## How to run the notebooks

**Easiest (nothing to install):** go to [colab.research.google.com](https://colab.research.google.com), choose **File → Upload notebook**, and pick a `.ipynb` file from this repo. Run the cells with `Shift + Enter`.

**On your own computer:**

```bash
pip install -r requirements.txt
jupyter notebook
```

Then open any notebook from the `notebooks/` folders.

## How to study

1. **Read the guide first** (about 90 minutes), pencil in hand. Try the worked examples yourself before reading the answer.
2. **Watch a few videos** from the week's README. You do not need to watch them all.
3. **Run the notebooks**, then *change things on purpose* and see what breaks. That is where most of the learning happens.
4. **Do the practice questions** on paper, then check the answers at the end of the guide.
5. **Tick the checklist** at the end of each guide. If you cannot tick a box, go back to that section.

## Alongside the course slides

The topics follow the order of a university machine learning course. If you have its lecture slides, each guide says which lecture numbers it matches (Lec 1 to Lec 11, and ideas after). The guides are written from scratch and **stand on their own**: you do not need the slides.

## Credits

Mentors: **Aagam Shah** and **Ramit Goyal**.
Part of **WiDS 2026**, run by UGAC, IIT Bombay.
