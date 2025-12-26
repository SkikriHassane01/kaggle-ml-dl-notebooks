# Movie Review Sentiment (SimpleRNN + Streamlit)

IMDB movie review sentiment classifier built with Keras SimpleRNN and a Streamlit UI.

![Task](https://img.shields.io/badge/Task-Sentiment%20Analysis-20BEFF?style=flat-square) ![Framework](https://img.shields.io/badge/Framework-TensorFlow%20/%20Keras-FF6F00?style=flat-square) ![App](https://img.shields.io/badge/App-Streamlit-FF4B4B?style=flat-square)

![Movie Review SimpleRNN](image.png)

## Overview

Loads the IMDB dataset, preprocesses text sequences, trains a SimpleRNN sentiment classifier, saves the model to `SimpleRNN_mdb.h5`, and serves predictions through a Streamlit web interface (`main.py`).

## Files in This Project

| File | Description |
|---|---|
| [`LICENSE`](./LICENSE) | License file |
| [`README.md`](./README.md) | Project documentation |
| [`SimpleRNN_mdb.h5`](./SimpleRNN_mdb.h5) | Saved SimpleRNN Keras model (15.1 MB) |
| [`image.png`](./image.png) | Project preview image |
| [`main.py`](./main.py) | Streamlit inference app |
| [`movie-reviews-project.ipynb`](./movie-reviews-project.ipynb) | Training notebook for the IMDB SimpleRNN model |

## How to Run

```bash
pip install tensorflow numpy pandas streamlit
# Launch the Streamlit app
streamlit run main.py

# Or open the training notebook
jupyter notebook movie-reviews-project.ipynb
```

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
