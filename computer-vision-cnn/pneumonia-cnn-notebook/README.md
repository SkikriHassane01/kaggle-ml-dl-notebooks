# Pneumonia Detection from Chest X-Rays (CNN)

Chest X-ray pneumonia classification notebook built with TensorFlow/Keras and OpenCV.

![Task](https://img.shields.io/badge/Task-Image%20Classification-20BEFF?style=flat-square) ![Framework](https://img.shields.io/badge/Framework-TensorFlow%20/%20Keras-FF6F00?style=flat-square) ![CV](https://img.shields.io/badge/CV-OpenCV-5C3EE8?style=flat-square)

## Overview

Loads and preprocesses chest X-ray images for pneumonia detection, explicitly addressing training class imbalance noted in the notebook, and trains a CNN model with TensorFlow/Keras.

## Files in This Project

| File | Description |
|---|---|
| [`Data/note.md`](./Data/note.md) | Link to external Kaggle Chest X-Ray Pneumonia dataset |
| [`LICENSE`](./LICENSE) | License file |
| [`Notebooks/pneumia-detection.ipynb`](./Notebooks/pneumia-detection.ipynb) | Pneumonia detection CNN notebook |
| [`README.md`](./README.md) | Project documentation |
| [`requirements.txt`](./requirements.txt) | Python dependencies |

## How to Run

```bash
pip install numpy pandas seaborn scikit-learn matplotlib opencv-python tensorflow
jupyter notebook Notebooks/pneumia-detection.ipynb
```
> Note: `requirements.txt` contains a typo (`seaborne`) and omits `tensorflow`/`opencv-python`, so the command above installs the actual notebook imports.
- Dataset: [Chest X-Ray Images (Pneumonia) — Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- Kaggle notebook: [pneumia-detection](https://www.kaggle.com/code/hassaneskikri/pneumia-detection)

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
