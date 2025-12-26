# California Housing Regression (Flask App)

Linear regression modeling on housing data deployed as a Flask web application.

![Task](https://img.shields.io/badge/Task-Regression-20BEFF?style=flat-square) ![Library](https://img.shields.io/badge/Library-Scikit--learn-F7931E?style=flat-square) ![App](https://img.shields.io/badge/App-Flask-000000?style=flat-square)

## Overview

Includes the linear regression training notebook, serialized model (`regmodel.pkl`) and scaler (`scaling.pkl`), and a complete Flask web app (`app.py`, HTML template, CSS, Gunicorn config) for predicting housing prices.

## Files in This Project

| File | Description |
|---|---|
| [`LICENSE`](./LICENSE) | License file |
| [`Linear Regression ML Implementation.ipynb`](./Linear%20Regression%20ML%20Implementation.ipynb) | EDA, preprocessing, and linear regression notebook |
| [`README.md`](./README.md) | Project documentation |
| [`app.py`](./app.py) | Flask web application serving predictions |
| [`config.py`](./config.py) | Flask configuration module |
| [`regmodel.pkl`](./regmodel.pkl) | Saved regression model |
| [`requirements.txt`](./requirements.txt) | Python dependencies |
| [`runtime.txt`](./runtime.txt) | Python runtime specification |
| [`scaling.pkl`](./scaling.pkl) | Saved feature scaler |
| [`startup.txt`](./startup.txt) | Gunicorn startup command reference |
| [`static/style.css`](./static/style.css) | Stylesheet for the web UI |
| [`templates/home.html`](./templates/home.html) | Web form HTML template |

## How to Run

```bash
pip install -r requirements.txt
# Run the Flask app locally
python app.py

# Or open the notebook
jupyter notebook "Linear Regression ML Implementation.ipynb"
```

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
