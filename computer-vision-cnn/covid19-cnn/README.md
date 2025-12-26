# COVID-19 Chest Radiography Detection (CNN)

Two iterations of CNN-based COVID-19 detection from chest X-ray/radiography datasets.

![Task](https://img.shields.io/badge/Task-Image%20Classification-20BEFF?style=flat-square) ![Framework](https://img.shields.io/badge/Framework-TensorFlow%20/%20Keras-FF6F00?style=flat-square) ![Augmentation](https://img.shields.io/badge/Augmentation-Albumentations-00A8E8?style=flat-square)

## Overview

Contains two notebook versions: `v1` implements a baseline OpenCV + TensorFlow/Keras CNN pipeline, while `v2` expands image analysis (pixel max/mean/std distributions and channel inspection) and uses Albumentations, Plotly, and LiveLossPlot.

## Files in This Project

| File | Description |
|---|---|
| [`Data/note.md`](./Data/note.md) | Dataset download links for v1 and v2 |
| [`LICENSE`](./LICENSE) | License file |
| [`Notebooks/covid-19-disease-detection-v1.ipynb`](./Notebooks/covid-19-disease-detection-v1.ipynb) | Version 1 baseline CNN notebook |
| [`Notebooks/covid19-detection-v2.ipynb`](./Notebooks/covid19-detection-v2.ipynb) | Version 2 CNN notebook with Albumentations, Plotly & image EDA |
| [`README.md`](./README.md) | Project documentation |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`runtime.txt`](./runtime.txt) | Python runtime specification |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Notebooks/covid19-detection-v2.ipynb
```
- v1 Dataset: [COVID-19 Image Dataset (Kaggle)](https://www.kaggle.com/datasets/pranavraikokte/covid19-image-dataset)
- v2 Dataset: [COVID-19 Radiography Database (Kaggle)](https://www.kaggle.com/datasets/tawsifurrahman/covid19-radiography-database)
- Kaggle notebooks: [v1](https://www.kaggle.com/code/hassaneskikri/covid-19-disease-detection) · [v2](https://www.kaggle.com/code/hassaneskikri/covid19-detection)

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
