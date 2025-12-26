# Bank Churn Binary Classification

Kaggle Playground Series S4E1 churn prediction using XGBoost, LightGBM, CatBoost, and Optuna.

![Task](https://img.shields.io/badge/Task-Binary%20Classification-20BEFF?style=flat-square) ![Models](https://img.shields.io/badge/Models-XGB%20/%20LGB%20/%20CatBoost-F7931E?style=flat-square) ![Tuning](https://img.shields.io/badge/Tuning-Optuna-20BEFF?style=flat-square)

## Overview

Two notebook iterations on the Kaggle Bank Churn dataset: `v1` focuses on EDA, data combination, and Optuna-tuned XGBoost; `v2` expands modeling to compare CatBoost, LightGBM, and XGBoost. All CSV data files are included in `Data/`.

## Files in This Project

| File | Description |
|---|---|
| [`Data/Churn_Modelling.csv`](./Data/Churn_Modelling.csv) | Original bank churn dataset |
| [`Data/DataDesctiption.md`](./Data/DataDesctiption.md) | Feature description notes |
| [`Data/sample_submission.csv`](./Data/sample_submission.csv) | Sample submission template |
| [`Data/test.csv`](./Data/test.csv) | Competition test set (7.7 MB) |
| [`Data/train.csv`](./Data/train.csv) | Competition training set (11.8 MB) |
| [`LICENSE`](./LICENSE) | License file |
| [`Notebooks/binary-classification-with-a-bank-churn-dataset-v1.ipynb`](./Notebooks/binary-classification-with-a-bank-churn-dataset-v1.ipynb) | Version 1 notebook (XGBoost, Optuna) |
| [`Notebooks/binary-classification-with-a-bank-churn-dataset-v2.ipynb`](./Notebooks/binary-classification-with-a-bank-churn-dataset-v2.ipynb) | Version 2 notebook (CatBoost, LightGBM, XGBoost, Optuna) |
| [`Notebooks/sample_submission.csv`](./Notebooks/sample_submission.csv) | Generated submission CSV (2.8 MB) |
| [`README.md`](./README.md) | Project documentation |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`runtime.txt`](./runtime.txt) | Python runtime specification |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Notebooks/binary-classification-with-a-bank-churn-dataset-v2.ipynb
```
- Kaggle notebooks: [v1](https://www.kaggle.com/code/hassaneskikri/binary-classification-with-a-bank-churn-dataset-v1) · [v2](https://www.kaggle.com/code/hassaneskikri/binary-classification-with-a-bank-churn-dataset-v2)

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
