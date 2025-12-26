# Next Word Prediction (LSTM + Streamlit)

LSTM language model trained on Shakespeare's Hamlet with a Streamlit prediction app.

![Task](https://img.shields.io/badge/Task-Sequence%20Modeling-20BEFF?style=flat-square) ![Framework](https://img.shields.io/badge/Framework-TensorFlow%202.15-FF6F00?style=flat-square) ![App](https://img.shields.io/badge/App-Streamlit-FF4B4B?style=flat-square)

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*_MrDp6w3Xc-yLuCTbco0xw.png)

## Overview

Builds a next-word prediction model using an LSTM architecture trained on `hamlet.txt` (included). Includes an experiment notebook (`experiemnts.ipynb`) and a Streamlit app (`app.py`) for interactive text continuation.

## Files in This Project

| File | Description |
|---|---|
| [`LICENSE`](./LICENSE) | License file |
| [`README.md`](./README.md) | Project documentation |
| [`app.py`](./app.py) | Streamlit app for interactive next-word prediction |
| [`experiemnts.ipynb`](./experiemnts.ipynb) | LSTM training and experimentation notebook |
| [`hamlet.txt`](./hamlet.txt) | Training corpus text file (163.9 KB) |
| [`requirements.txt`](./requirements.txt) | Python dependencies |

## How to Run

```bash
pip install -r requirements.txt
# Run the Streamlit app
streamlit run app.py

# Or open the training notebook
jupyter notebook experiemnts.ipynb
```

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
