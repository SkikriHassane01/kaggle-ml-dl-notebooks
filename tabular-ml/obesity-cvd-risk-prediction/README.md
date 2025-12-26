# Obesity & CVD Risk Prediction

Multi-class obesity risk prediction (Kaggle Playground S4E2) using XGBoost and Optuna.

![Task](https://img.shields.io/badge/Task-Multi--class%20Classification-20BEFF?style=flat-square) ![Model](https://img.shields.io/badge/Model-XGBoost-F7931E?style=flat-square) ![Tuning](https://img.shields.io/badge/Tuning-Optuna-20BEFF?style=flat-square)

![Obesity Risk](https://github.com/user-attachments/assets/abd37031-a3aa-4f2e-ae8f-dd7cf7dd625d)

## Overview

Includes two notebooks: one focused on exploring the UCI obesity dataset (encoding binary and multi-category features) and another building an Optuna-tuned XGBoost pipeline for Kaggle Playground Series S4E2. Datasets and a generated `submission.csv` are included.

## Files in This Project

| File | Description |
|---|---|
| [`Data/DataDesctiption.md`](./Data/DataDesctiption.md) | Dataset feature description |
| [`Data/ObesityDataSet.csv`](./Data/ObesityDataSet.csv) | Original UCI obesity dataset |
| [`Data/test.csv`](./Data/test.csv) | Competition test set |
| [`Data/train.csv`](./Data/train.csv) | Competition training set |
| [`LICENSE`](./LICENSE) | License file |
| [`Notebooks/obesity-risk-prediction.ipynb`](./Notebooks/obesity-risk-prediction.ipynb) | XGBoost + Optuna competition notebook |
| [`Notebooks/the-uci-obesity-dataset-exploration.ipynb`](./Notebooks/the-uci-obesity-dataset-exploration.ipynb) | UCI obesity dataset EDA & encoding notebook |
| [`README.md`](./README.md) | Project documentation |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`submission.csv`](./submission.csv) | Generated prediction submission file |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Notebooks/obesity-risk-prediction.ipynb
```
- Kaggle notebooks: [obesity-risk-prediction](https://www.kaggle.com/code/hassaneskikri/obesity-risk-season-4-episode?scriptVersionId=161681157) · [UCI exploration](https://www.kaggle.com/code/hassaneskikri/the-uci-obesity-dataset-exploration)

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
