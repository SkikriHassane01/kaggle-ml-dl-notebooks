<div align="center">

# Kaggle ML & Deep Learning Notebooks

**A curated collection of 22 end-to-end Computer Vision, Tabular ML, NLP, and Kaggle competition projects.**

[![Projects](https://img.shields.io/badge/Projects-22-blue?style=flat-square)](./)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-CNN_%2F_RNN_%2F_LSTM-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Tabular_ML-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Streamlit](https://img.shields.io/badge/Apps-Streamlit_%2F_Flask-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Notebooks_%26_Competitions-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/hassaneskikri)

</div>

---

## Navigation

- [Computer Vision & CNNs (6)](#computer-vision--cnns)
- [Tabular Machine Learning (10)](#tabular-machine-learning)
- [NLP & Text Modeling (4)](#nlp--text-modeling)
- [Miscellaneous Kaggle (2)](#miscellaneous-kaggle)
- [Quick Start](#quick-start)
- [Repository Structure](#repository-structure)

---

## Computer Vision & CNNs

| Project | Description | Key Libraries / App |
|---|---|---|
| [`alzheimer-cnn-notebook`](./computer-vision-cnn/alzheimer-cnn-notebook) | Alzheimer's MRI scan classification CNN notebook (+ tabular breast cancer notebook) | TensorFlow/Keras, OpenCV, Sklearn |
| [`brain-tumor-cnn-notebook`](./computer-vision-cnn/brain-tumor-cnn-notebook) | Brain tumor MRI classification pipeline using Conv2D layers | TensorFlow/Keras, OpenCV |
| [`covid19-cnn`](./computer-vision-cnn/covid19-cnn) | Two CNN iterations for COVID-19 chest radiography detection | TensorFlow/Keras, Albumentations, Plotly |
| [`digit-classification-cnn`](./computer-vision-cnn/digit-classification-cnn) | Handwritten digit recognition on Kaggle Digit Recognizer data | TensorFlow/Keras, Seaborn |
| [`dog-breed-transfer-learning`](./computer-vision-cnn/dog-breed-transfer-learning) | Multi-class dog breed transfer learning with saved `.h5` model | TensorFlow 2.15, Albumentations, **Streamlit** |
| [`pneumonia-cnn-notebook`](./computer-vision-cnn/pneumonia-cnn-notebook) | Chest X-ray pneumonia classification addressing class imbalance | TensorFlow/Keras, OpenCV |

## Tabular Machine Learning

| Project | Description | Key Libraries / App |
|---|---|---|
| [`ann-churn-classification`](./tabular-ml/ann-churn-classification) | Bank churn prediction using a Keras Artificial Neural Network | TensorFlow, Scikit-learn, **Streamlit** |
| [`bank-churn-classification`](./tabular-ml/bank-churn-classification) | Kaggle S4E1 churn classification (v1 & v2) with datasets included | XGBoost, LightGBM, CatBoost, Optuna |
| [`breast-cancer-detection`](./tabular-ml/breast-cancer-detection) | Binary breast cancer diagnosis with scaling & tuning | Scikit-learn, Optuna |
| [`california-housing-regression`](./tabular-ml/california-housing-regression) | Linear regression for housing prices with saved model & scaler | Scikit-learn, Gunicorn, **Flask** |
| [`horse-health-prediction`](./tabular-ml/horse-health-prediction) | Kaggle S3E22 equine clinical outcome prediction | LightGBM, Scikit-learn |
| [`laptop-price-prediction`](./tabular-ml/laptop-price-prediction) | Laptop price regression with custom feature engineering & pipeline | XGBoost, Optuna, **Streamlit** |
| [`obesity-cvd-risk-prediction`](./tabular-ml/obesity-cvd-risk-prediction) | UCI obesity EDA and Kaggle S4E2 multi-class risk prediction | XGBoost, Optuna, Category Encoders |
| [`poisonous-mushrooms-h2o`](./tabular-ml/poisonous-mushrooms-h2o) | Binary mushroom toxicity prediction powered by H2O | H2O, Optuna, Scikit-learn |
| [`software-defect-classifier`](./tabular-ml/software-defect-classifier) | Binary defect prediction on JM1/competition software metrics | LightGBM, autofeatselect |
| [`titanic-survival`](./tabular-ml/titanic-survival) | Titanic survival v1 (manual) & v2 (LazyPredict) pipelines | Scikit-learn, LazyPredict, Optuna |

## NLP & Text Modeling

| Project | Description | Key Libraries / App |
|---|---|---|
| [`kindle-review-sentiment`](./nlp-and-text/kindle-review-sentiment) | Kindle book review sentiment comparing BoW, TF-IDF & Word2Vec | NLTK, Gensim, Scikit-learn |
| [`movie-review-simplernn`](./nlp-and-text/movie-review-simplernn) | IMDB movie review sentiment classifier with saved `.h5` weights | TensorFlow/Keras, **Streamlit** |
| [`next-word-prediction`](./nlp-and-text/next-word-prediction) | Next-word LSTM language model trained on Shakespeare's Hamlet | TensorFlow 2.15, NLTK, **Streamlit** |
| [`spam-classification`](./nlp-and-text/spam-classification) | SMS spam detection on the included SMS Spam Collection dataset | NLTK, Gensim, Scikit-learn |

## Miscellaneous Kaggle

| Project | Description | Key Libraries |
|---|---|---|
| [`analyzing-kaggle-datasets`](./misc-kaggle/analyzing-kaggle-datasets) | 6 EDA, cleaning & visualization notebooks (NYC sales, BRFSS, MovieLens, etc.) | Pandas, Matplotlib, Seaborn, mlxtend |
| [`kaggle-competitions`](./misc-kaggle/kaggle-competitions) | Consolidated archive of 6 Kaggle competition notebooks | LightGBM, XGBoost, CatBoost, Optuna |

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/SkikriHassane01/kaggle-ml-dl-notebooks.git
cd kaggle-ml-dl-notebooks

# 2. Pick any project folder and install its dependencies
cd tabular-ml/bank-churn-classification
pip install -r requirements.txt

# 3. Launch Jupyter Notebook (or Streamlit/Flask for app projects)
jupyter notebook
```

> **Note:** Projects with large image or tabular datasets omit raw files from Git and include download links in `Data/note.md` or their project `README.md`.

## Repository Structure

```text
kaggle-ml-dl-notebooks/
├── computer-vision-cnn/          # 6 CNN & transfer-learning vision projects
│   ├── alzheimer-cnn-notebook/
│   ├── brain-tumor-cnn-notebook/
│   ├── covid19-cnn/
│   ├── digit-classification-cnn/
│   ├── dog-breed-transfer-learning/
│   └── pneumonia-cnn-notebook/
├── tabular-ml/                   # 10 tabular ML, regression & ANN projects
│   ├── ann-churn-classification/
│   ├── bank-churn-classification/
│   ├── breast-cancer-detection/
│   ├── california-housing-regression/
│   ├── horse-health-prediction/
│   ├── laptop-price-prediction/
│   ├── obesity-cvd-risk-prediction/
│   ├── poisonous-mushrooms-h2o/
│   ├── software-defect-classifier/
│   └── titanic-survival/
├── nlp-and-text/                 # 4 NLP & sequence-modeling projects
│   ├── kindle-review-sentiment/
│   ├── movie-review-simplernn/
│   ├── next-word-prediction/
│   └── spam-classification/
└── misc-kaggle/                  # 2 multi-notebook EDA & competition archives
    ├── analyzing-kaggle-datasets/
    └── kaggle-competitions/
```

---

## Author

**Skikri Hassane** — AI & Data Science Engineer

[![GitHub](https://img.shields.io/badge/GitHub-SkikriHassane01-181717?style=flat-square&logo=github)](https://github.com/SkikriHassane01)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hassane_Skikri-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/hassane-skikri/)
