# Alzheimer's Detection (CNN)

Convolutional Neural Network notebook for classifying Alzheimer's MRI scan stages.

![Task](https://img.shields.io/badge/Task-Image%20Classification-20BEFF?style=flat-square) ![Framework](https://img.shields.io/badge/Framework-TensorFlow%20/%20Keras-FF6F00?style=flat-square) ![Notebook](https://img.shields.io/badge/Notebook-Jupyter-F37626?style=flat-square)

## Overview

This notebook explores MRI scan preprocessing and builds a TensorFlow/Keras CNN pipeline for Alzheimer's detection, including handling of class imbalance noted in the notebook. The folder also includes an additional tabular notebook (`breast-cancer-detection.ipynb`) using scikit-learn and Optuna.

## Files in This Project

| File | Description |
|---|---|
| [`Data/note.md`](./Data/note.md) | Note explaining dataset size and external hosting |
| [`LICENSE`](./LICENSE) | License file |
| [`Notebooks/alzhaimer-detection.ipynb`](./Notebooks/alzhaimer-detection.ipynb) | Main CNN notebook (OpenCV, TensorFlow/Keras, scikit-learn) |
| [`README.md`](./README.md) | Project documentation |
| [`breast-cancer-detection.ipynb`](./breast-cancer-detection.ipynb) | Additional tabular classification notebook (scikit-learn, Optuna) |
| [`requirements.txt`](./requirements.txt) | Python dependencies |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Notebooks/alzhaimer-detection.ipynb
```
- Source notebook on Kaggle: [alzhaimer-detection](https://www.kaggle.com/code/hassaneskikri/alzhaimer-detection/notebook)
- Dataset files are omitted due to size; see [`Data/note.md`](./Data/note.md).

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
