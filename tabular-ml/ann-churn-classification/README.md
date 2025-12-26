# Customer Churn Classification (ANN + Streamlit)

Binary customer churn prediction using an Artificial Neural Network and Streamlit app.

![Task](https://img.shields.io/badge/Task-Binary%20Classification-20BEFF?style=flat-square) ![Framework](https://img.shields.io/badge/Framework-TensorFlow%20/%20Keras-FF6F00?style=flat-square) ![App](https://img.shields.io/badge/App-Streamlit-FF4B4B?style=flat-square)

## Overview

Trains a Keras ANN on `Churn_Modelling.csv` using `scikit-learn` preprocessing (saved as `LB_gender.pkl`, `OHE_geo.pkl`, and `scaler.pkl`) and saves the trained model (`model.h5`). Includes a Streamlit interface (`app.py`) for real-time churn prediction.

## Files in This Project

| File | Description |
|---|---|
| [`Churn_Modelling.csv`](./Churn_Modelling.csv) | Bank customer churn dataset (659.0 KB) |
| [`LB_gender.pkl`](./LB_gender.pkl) | Fitted gender label encoder |
| [`LICENSE`](./LICENSE) | License file |
| [`OHE_geo.pkl`](./OHE_geo.pkl) | Fitted geography one-hot encoder |
| [`README.md`](./README.md) | Project documentation |
| [`app.py`](./app.py) | Streamlit web app for churn inference |
| [`churn-classification-project-ann.ipynb`](./churn-classification-project-ann.ipynb) | ANN training & evaluation notebook |
| [`model.h5`](./model.h5) | Saved Keras ANN model (61.4 KB) |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`scaler.pkl`](./scaler.pkl) | Fitted feature scaler |

## How to Run

```bash
pip install -r requirements.txt
# Run the Streamlit app
streamlit run app.py

# Or open the training notebook
jupyter notebook churn-classification-project-ann.ipynb
```

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
