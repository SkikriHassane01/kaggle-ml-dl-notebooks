# Kindle Review Sentiment Analysis

Sentiment classification on Kindle book reviews comparing BoW, TF-IDF, and Word2Vec.

![Task](https://img.shields.io/badge/Task-Sentiment%20Analysis-20BEFF?style=flat-square) ![NLP](https://img.shields.io/badge/NLP-NLTK%20/%20Gensim-3776AB?style=flat-square) ![Data](https://img.shields.io/badge/Data-CSV%20Included-2EA44F?style=flat-square)

![Kindle Review Sentiment](https://github.com/user-attachments/assets/8e40638e-3fc5-45b6-8e65-a79fc5ce7af1)

## Overview

Explores text preprocessing and compares three vectorization strategies — Bag of Words (BoW), TF-IDF, and Word2Vec (`gensim`) — on the included `all_kindle_review.csv` dataset using NLTK and scikit-learn.

## Files in This Project

| File | Description |
|---|---|
| [`KindleReview.ipynb`](./KindleReview.ipynb) | Sentiment analysis notebook (BoW, TF-IDF, Word2Vec) |
| [`LICENSE`](./LICENSE) | License file |
| [`README.md`](./README.md) | Project documentation |
| [`all_kindle_review.csv`](./all_kindle_review.csv) | Kindle book reviews dataset (8.2 MB) |

## How to Run

```bash
pip install numpy pandas scikit-learn nltk gensim jupyter
jupyter notebook KindleReview.ipynb
```

---

[← Back to Kaggle ML/DL Notebooks](../../README.md)
