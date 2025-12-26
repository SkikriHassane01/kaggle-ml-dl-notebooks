# Breast Cancer Detection

Binary classification workflow for breast cancer diagnosis using scikit-learn and Optuna.

![Task](https://img.shields.io/badge/Task-Binary%20Classification-20BEFF?style=flat-square) ![Library](https://img.shields.io/badge/Library-Scikit--learn-F7931E?style=flat-square) ![Tuning](https://img.shields.io/badge/Tuning-Optuna-20BEFF?style=flat-square)

## Overview

Covers feature scaling, class imbalance inspection, outlier rationale, and classifier comparison with Optuna tuning on the included `Data/breast-cancer.csv` dataset.

## Files in This Project

| File | Description |
|---|---|
| [`Data/breast-cancer.csv`](./Data/breast-cancer.csv) | Breast cancer diagnostic dataset |
| [`LICENSE`](./LICENSE) | License file |
| [`Notebook/breast-cancer-detection.ipynb`](./Notebook/breast-cancer-detection.ipynb) | Main classification & hyperparameter tuning notebook |
| [`README.md`](./README.md) | Project documentation |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`runtime.txt`](./runtime.txt) | Python runtime specification |

## How to Run

```bash
pip install numpy pandas seaborn scikit-learn optuna matplotlib
jupyter notebook Notebook/breast-cancer-detection.ipynb
```
> Note: `requirements.txt` contains a typo (`seaborne`), so the command above installs `seaborn` explicitly.
- Kaggle notebook: [breast-cancer-detection](https://www.kaggle.com/code/hassaneskikri/breast-cancer-detection/notebook)

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
