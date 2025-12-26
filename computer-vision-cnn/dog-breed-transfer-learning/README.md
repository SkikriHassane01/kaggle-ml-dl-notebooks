# Dog Breed Classification (Transfer Learning + Streamlit)

Multi-class dog breed classifier using transfer learning with an interactive Streamlit web app.

![Task](https://img.shields.io/badge/Task-Transfer%20Learning-20BEFF?style=flat-square) ![Framework](https://img.shields.io/badge/Framework-TensorFlow%202.15-FF6F00?style=flat-square) ![App](https://img.shields.io/badge/App-Streamlit-FF4B4B?style=flat-square)

![Dog Breeds](https://storage.googleapis.com/kaggle-media/competitions/kaggle/3333/media/border_collies.png)

## Overview

Combines a training notebook (`tf.data` / Albumentations pipeline for augmentation, decoding, normalization, and batching) with a saved Keras model (`dogBreed.h5`) and a Streamlit app (`app.py`) for interactive image prediction.

## Files in This Project

| File | Description |
|---|---|
| [`LICENSE`](./LICENSE) | License file |
| [`README.md`](./README.md) | Project documentation |
| [`app.py`](./app.py) | Streamlit web app for dog breed inference |
| [`dog-breed-classification-using-transfer-learning.ipynb`](./dog-breed-classification-using-transfer-learning.ipynb) | Transfer learning training notebook |
| [`dogBreed.h5`](./dogBreed.h5) | Saved Keras model weights |
| [`requirements.txt`](./requirements.txt) | Python dependencies |

## How to Run

```bash
pip install -r requirements.txt
# Run the interactive Streamlit app
streamlit run app.py

# Or open the training notebook
jupyter notebook dog-breed-classification-using-transfer-learning.ipynb
```
- Kaggle notebook: [dog-breed-classification-using-transfer-learning](https://www.kaggle.com/code/hassaneskikri/dog-breed-classification-using-transfer-learning)

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
