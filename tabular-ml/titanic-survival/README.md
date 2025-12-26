# Titanic Survival Classification

Two Kaggle Titanic notebooks comparing a manual scikit-learn pipeline with LazyPredict.

![Task](https://img.shields.io/badge/Task-Binary%20Classification-20BEFF?style=flat-square) ![Library](https://img.shields.io/badge/Library-Scikit--learn%20/%20LazyPredict-F7931E?style=flat-square) ![Platform](https://img.shields.io/badge/Platform-Kaggle%20Titanic-20BEFF?style=flat-square)

## Overview

Includes `v1` (EDA, correlation analysis, stratified splitting, scikit-learn models) and `v2` (automated baseline benchmarking with `lazypredict` and Optuna). Training and test CSV files are included.

## Files in This Project

| File | Description |
|---|---|
| [`Data/test.csv`](./Data/test.csv) | Titanic test dataset |
| [`Data/train.csv`](./Data/train.csv) | Titanic training dataset |
| [`LICENSE`](./LICENSE) | License file |
| [`Notebooks/titanic-project-version-1.ipynb`](./Notebooks/titanic-project-version-1.ipynb) | Version 1 manual ML pipeline (scikit-learn) |
| [`Notebooks/titanic-v2-using-lazyclassifier.ipynb`](./Notebooks/titanic-v2-using-lazyclassifier.ipynb) | Version 2 notebook (LazyPredict, Optuna) |
| [`README.md`](./README.md) | Project documentation |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`runtime.txt`](./runtime.txt) | Python runtime specification |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Notebooks/titanic-v2-using-lazyclassifier.ipynb
```
- Kaggle notebooks: [v1](https://www.kaggle.com/code/hassaneskikri/titanic-project-version-1#Selecting-the-best-model-based-on-performance.) · [v2](https://www.kaggle.com/code/hassaneskikri/titanic-v2-using-lazyclassifier)

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
