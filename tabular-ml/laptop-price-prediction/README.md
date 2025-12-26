# Laptop Price Prediction (XGBoost + Streamlit)

End-to-end laptop price regression with custom feature engineering and a Streamlit app.

![Task](https://img.shields.io/badge/Task-Regression-20BEFF?style=flat-square) ![Model](https://img.shields.io/badge/Model-XGBoost%20/%20Sklearn-F7931E?style=flat-square) ![App](https://img.shields.io/badge/App-Streamlit-FF4B4B?style=flat-square)

![Laptop Price Prediction](https://github.com/user-attachments/assets/929a95e7-b1ae-483c-be2b-6863c0eda390)

## Overview

Includes data cleaning, feature engineering (`FatureEngineerig.py`), Optuna-tuned XGBoost experimentation in `Research_environment.ipynb`, a saved `pipeline.joblib` artifact, and a Streamlit UI (`app.py`) for price estimation.

## Files in This Project

| File | Description |
|---|---|
| [`FatureEngineerig.py`](./FatureEngineerig.py) | Feature engineering helper module |
| [`LICENSE`](./LICENSE) | License file |
| [`README.md`](./README.md) | Project documentation |
| [`Research_environment.ipynb`](./Research_environment.ipynb) | EDA, feature engineering, XGBoost & Optuna notebook |
| [`app.py`](./app.py) | Streamlit web app for price prediction |
| [`file.txt`](./file.txt) | Reference text notes |
| [`laptop_price.csv`](./laptop_price.csv) | Laptop specifications & pricing dataset |
| [`pipeline.joblib`](./pipeline.joblib) | Serialized preprocessing & regression pipeline |

## How to Run

```bash
pip install streamlit pandas numpy scikit-learn joblib regex xgboost optuna category_encoders matplotlib seaborn scipy
# Run the Streamlit app
streamlit run app.py

# Or open the research notebook
jupyter notebook Research_environment.ipynb
```

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
