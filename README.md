![Machine Learning Lab — Experiments with models, data and algorithms](.github/readme-banner.svg)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-E97627?style=for-the-badge&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-D97706?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Data Science](https://img.shields.io/badge/Data%20Science-7C3AED?style=for-the-badge)

# Machine learning lab

Fifteen Python notebooks with [local datasets](Datasets/). The examples below trace different ways to learn from data.

| Start with | Question to investigate |
| --- | --- |
| [01 · Find-S](Ml_Lab1.ipynb) | Which attributes survive after each positive example? |
| [03 · Decision trees](ML_Lab3.ipynb) | Which feature splits the training data first? |
| [08 · Nearest neighbours](ML_Lab8.ipynb) | How does scaling features affect distance? |
| [10 · Naive Bayes](ML_Lab10.ipynb) | How do class priors affect a prediction? |
| [11 · Expectation maximization](ML_Lab11.ipynb) | How do initial estimates affect convergence? |
| [15 · Principal component analysis](ML_Lab15.ipynb) | How much variance remains after projection? |

## Run a notebook

Use Jupyter or Colab. Start with the imports in the selected notebook and install the libraries it uses. Some cells expect files under `/content`. In a local kernel started from the repository root, replace `/content/Lab10.csv` with `Datasets/Lab10.csv` in Lab 10. In Colab, upload the matching CSV into the runtime first.

Restart the kernel and run in order. Record any split or seed changes with your results. Different labs use different data and objectives, so their scores are not directly comparable.
