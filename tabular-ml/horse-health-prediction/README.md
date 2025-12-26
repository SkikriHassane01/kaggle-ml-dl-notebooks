# Horse Health Prediction

Kaggle Playground Series S3E22 multi-class clinical outcome prediction with LightGBM.

![Task](https://img.shields.io/badge/Task-Multi--class%20Classification-20BEFF?style=flat-square) ![Model](https://img.shields.io/badge/Model-LightGBM-F7931E?style=flat-square) ![Platform](https://img.shields.io/badge/Platform-Kaggle%20S3E22-20BEFF?style=flat-square)

![Horse Health](https://feedsnneeds.ca/wp/wp-content/uploads/2020/12/Maintaining-your-horses-health.png)

## Overview

Explores equine clinical features from the included competition and original CSV datasets and trains a LightGBM classification pipeline.

## Files in This Project

| File | Description |
|---|---|
| [`Data/original.csv`](./Data/original.csv) | Original horse colic dataset |
| [`Data/sample_submission.csv`](./Data/sample_submission.csv) | Sample submission template |
| [`Data/test.csv`](./Data/test.csv) | Competition test data |
| [`Data/train.csv`](./Data/train.csv) | Competition training data |
| [`LICENSE`](./LICENSE) | License file |
| [`Notebooks/horse-health-prediction.ipynb`](./Notebooks/horse-health-prediction.ipynb) | EDA & LightGBM modeling notebook |
| [`README.md`](./README.md) | Project documentation |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`runtime.txt`](./runtime.txt) | Python runtime specification |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Notebooks/horse-health-prediction.ipynb
```
- Kaggle notebook: [horse-health-prediction](https://www.kaggle.com/code/hassaneskikri/horse-health-prediction)

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
