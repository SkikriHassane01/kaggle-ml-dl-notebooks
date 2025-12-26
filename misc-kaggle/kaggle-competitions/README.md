# Kaggle Competitions Archive

Archive of 6 Kaggle competition and Playground Series notebooks in one folder.

![Notebooks](https://img.shields.io/badge/Notebooks-6-blue?style=flat-square) ![Platform](https://img.shields.io/badge/Platform-Kaggle%20Competitions-20BEFF?style=flat-square) ![Stack](https://img.shields.io/badge/Stack-LightGBM%20/%20XGBoost%20/%20CatBoost-F7931E?style=flat-square)

## Overview

Consolidated archive of competition notebooks spanning Titanic, Playground Series Bank Churn (v1 & v2), Horse Health Prediction, and Software Defect Classification. Individual standalone project versions with datasets and requirements live under [`tabular-ml/`](../../tabular-ml).

## Files in This Project

| File | Description |
|---|---|
| [`README.md`](./README.md) | Project documentation |
| [`binary-classification-with-a-bank-churn-dataset-v1.ipynb`](./binary-classification-with-a-bank-churn-dataset-v1.ipynb) | Playground Series S4E1 — Bank churn v1 (XGBoost, Optuna) |
| [`binary-classification-with-a-bank-churn-dataset-v2.ipynb`](./binary-classification-with-a-bank-churn-dataset-v2.ipynb) | Playground Series S4E1 — Bank churn v2 (CatBoost, LightGBM, XGBoost, Optuna) |
| [`horse-health-prediction.ipynb`](./horse-health-prediction.ipynb) | Playground Series S3E22 — Horse health (LightGBM) |
| [`software-defect-classifier.ipynb`](./software-defect-classifier.ipynb) | Software defect classification (autofeatselect, LightGBM) |
| [`titanic-project-version-1.ipynb`](./titanic-project-version-1.ipynb) | Titanic survival classification v1 (scikit-learn) |
| [`titanic-v2-using-lazyclassifier.ipynb`](./titanic-v2-using-lazyclassifier.ipynb) | Titanic survival classification v2 (LazyPredict, Optuna) |

## How to Run

```bash
pip install numpy pandas matplotlib seaborn scikit-learn optuna lightgbm xgboost catboost lazypredict autofeatselect jupyter
jupyter notebook
```
Or inspect each competition's full standalone folder under [`tabular-ml/`](../../tabular-ml).

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
