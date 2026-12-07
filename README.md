<!-- readme-refresh 2026-11 -->
<div align="center">

# 🏆 Kaggle Competitions

**Two Kaggle Playground entries**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /> <img src="https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge" alt="XGBoost" /> <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=for-the-badge" alt="CatBoost" /> <img src="https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge" alt="LightGBM" /> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />

</div>

## Problem statement

Kaggle Playground competitions are a quick way to practise the full tabular-ML loop against a public
leaderboard: feature engineering, honest validation and ensembling.

## Solution

Two January 2026 entries: a regression task (predict student scores) and a binary classification task
(predict diabetes from 26 health features). Each uses K-fold validation and an ensemble of gradient-boosted
models.

## ✨ Highlights

- Student score regression: stacked HistGradientBoosting + XGBoost under a ridge meta-model
- Diabetes classification over 26 health features: blended CatBoost and LightGBM

<!-- body -->
Two Kaggle Playground entries (January 2026).

| Folder | Task | Approach |
|---|---|---|
| `Students score predictor/` | Regression | Feature engineering, K-fold validation and a stacked ensemble of HistGradientBoosting and XGBoost under a ridge meta-model |
| `diabetic patient prediction/` | Binary classification over 26 health features | Blended CatBoost and LightGBM |

Each folder has the notebooks and the submitted predictions. The competition data (`train.csv`, `test.csv`,
`sample_submission.csv`) is not included; download it from the competition page on Kaggle into the folder.

## Architecture

```
train.csv -> feature engineering -> K-fold CV
  Regression:      HistGradientBoosting + XGBoost -> Ridge meta-model (stacking) -> submission.csv
  Classification:  CatBoost + LightGBM -> probability blend -> submission_blend.csv
```

## Tech stack

Python, pandas, NumPy, scikit-learn, XGBoost, LightGBM, CatBoost, SciPy, Jupyter.

## Setup

```bash
pip install -r requirements.txt
# download train.csv / test.csv / sample_submission.csv from the competition page into each folder
jupyter notebook
```

## Results

Both notebooks produce the submitted prediction files included in each folder (`submission.csv`,
`submission_blend.csv`). Leaderboard scores are on each competition's Kaggle page.

## Limitations and future work

- Competition data is not included (Kaggle terms), so notebooks need the download first.
- Hyperparameters were tuned by hand; Optuna search is the next step.


---

<div align="center"><sub>Built by <a href="https://github.com/Mokshitsharma">Mokshit Sharma</a> · <a href="https://mokshitsharma27.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/mokshit-sharma-75b5ab305">LinkedIn</a></sub></div>

<!-- 8-layer -->
