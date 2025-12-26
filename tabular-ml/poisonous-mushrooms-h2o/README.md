# Poisonous Mushrooms Prediction (H2O)

Binary toxicity classification notebook powered by H2O and Optuna.

![Task](https://img.shields.io/badge/Task-Binary%20Classification-20BEFF?style=flat-square) ![Framework](https://img.shields.io/badge/Framework-H2O-F5A623?style=flat-square) ![Tuning](https://img.shields.io/badge/Tuning-Optuna-20BEFF?style=flat-square)

## Overview

Implements binary classification for predicting poisonous mushrooms using the H2O AutoML/modeling stack together with scikit-learn and Optuna. Per `Data/note.md`, the dataset (~297 MB) is not stored in Git.

## Files in This Project

| File | Description |
|---|---|
| [`Data/note.md`](./Data/note.md) | Note explaining the dataset size (~297 MB) |
| [`LICENSE`](./LICENSE) | License file |
| [`README.md`](./README.md) | Project documentation |
| [`binary-prediction-of-poisonous-mushrooms.ipynb`](./binary-prediction-of-poisonous-mushrooms.ipynb) | Main H2O + Optuna classification notebook |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`runtime.txt`](./runtime.txt) | Python runtime specification |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook binary-prediction-of-poisonous-mushrooms.ipynb
```
- Requires Java runtime installed for `h2o`.

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
