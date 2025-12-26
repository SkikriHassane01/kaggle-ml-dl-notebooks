# Software Defect Classifier

Binary defect prediction on software metrics using autofeatselect and LightGBM.

![Task](https://img.shields.io/badge/Task-Binary%20Classification-20BEFF?style=flat-square) ![Model](https://img.shields.io/badge/Model-LightGBM-F7931E?style=flat-square) ![Feature Selection](https://img.shields.io/badge/Feature%20Selection-autofeatselect-3776AB?style=flat-square)

## Overview

Applies automated feature selection (`autofeatselect`), exploratory analysis, and LightGBM modeling to software defect datasets (`jm1.csv`, `train.csv`, `test.csv`).

## Files in This Project

| File | Description |
|---|---|
| [`Data/jm1.csv`](./Data/jm1.csv) | Original JM1 software defect dataset |
| [`Data/sample_submission.csv`](./Data/sample_submission.csv) | Sample submission template |
| [`Data/test.csv`](./Data/test.csv) | Competition test set |
| [`Data/train.csv`](./Data/train.csv) | Competition training set |
| [`LICENSE`](./LICENSE) | License file |
| [`Notebook/software-defect-classifier.ipynb`](./Notebook/software-defect-classifier.ipynb) | EDA, feature selection & LightGBM notebook |
| [`README.md`](./README.md) | Project documentation |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`runtime.txt`](./runtime.txt) | Python runtime specification |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Notebook/software-defect-classifier.ipynb
```

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
