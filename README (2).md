# Heart Disease Prediction — Feature Engineering & Data Preprocessing

**AnalystLab Africa — Data Science Internship Programme — Week 2**

## 📌 Project Overview

This project prepares the [Heart Failure Prediction dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) for machine learning. The goal is to predict whether a patient is likely to develop heart disease, based on demographic data, vital signs, and standard diagnostic test results.

This repository covers **Week 2** of the programme: transforming the raw, cleaned dataset from Week 1 into a fully machine-learning-ready dataset through feature engineering, encoding, scaling, outlier treatment, and feature selection.

## 🎯 Business Problem

Cardiovascular disease is the leading cause of death worldwide. Early, data-driven risk screening can help clinicians intervene before the disease becomes severe. This project builds the preprocessing foundation for a future predictive model that flags at-risk patients.

**Target variable:** `HeartDisease` (1 = likely to have heart disease, 0 = not likely)

## 📁 Repository Structure

```
├── README.md                          # This file
├── Week2_Heart_Disease_Preprocessing.ipynb   # Full preprocessing notebook
├── heart.csv                          # Original raw dataset
├── heart_cleaned.csv                  # Cleaned dataset (missing values handled, deduplicated)
├── heart_ml_ready.csv                 # Final ML-ready dataset (encoded + scaled)
├── reports/
│   ├── Business_Understanding_Report.docx
│   └── Data_Preprocessing_Report.docx
└── images/                            # Visualizations exported from the notebook
```

## 🔧 Key Preprocessing Decisions

| Step | Decision | Why |
|---|---|---|
| **Missing values** | `Cholesterol = 0` (172 records) and `RestingBP = 0` (1 record) treated as missing and median-imputed | These are medically impossible values hidden as zeros — not caught by a standard `.isnull()` check |
| **Duplicates** | Checked with `.duplicated()` | None found |
| **Feature engineering** | Added `AgeGroup` and `CholesterolCategory` | Captures non-linear, clinically meaningful risk bands |
| **Encoding** | Label Encoding for binary vars (`Sex`, `ExerciseAngina`); One-Hot Encoding for nominal vars (`ChestPainType`, `RestingECG`, `ST_Slope`, etc.) | Avoids implying false ordinal relationships between categories |
| **Scaling** | `StandardScaler` on numeric features | Robust to the outlier tails present in `Cholesterol` and `Oldpeak` |
| **Outliers** | Detected via IQR/boxplots, capped (winsorized) at 1st/99th percentile | Preserves sample size (n = 918) rather than deleting rows |
| **Feature selection** | Correlation heatmap + Random Forest feature importance | No feature pairs exceeded \|r\| > 0.8; `ST_Slope`, `Oldpeak`, and `MaxHR` are the strongest predictors |

## 📊 Visualizations

The notebook includes 8 visualizations: target distribution, age histogram, boxplots of numeric features, chest pain type by heart disease, MaxHR vs. Age scatter plot, a correlation heatmap, Oldpeak boxplot by target, and a Random Forest feature importance chart.

## 🛠️ Tools & Libraries

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn

## ▶️ How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Week2_Heart_Disease_Preprocessing.ipynb
```

## ✅ Status

Dataset is cleaned, encoded, scaled, and ready for model training in the next phase.

---
