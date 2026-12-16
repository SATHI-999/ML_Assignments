# Diabetes Risk Classification using Random Forest and XGBoost

**Author:** Swathi Puttu
**Student ID:** 24168791
**Module:** 7PAM2002 Machine Learning and Neural Networks
**Project framing:** Community clinic early screening

## Overview

This repository holds the code produced for the Individual Assignment of the module. It trains and compares a **Random Forest classifier** and an **XGBoost classifier** on the provided diabetes screening dataset (776 patient records, 8 input features, 1 binary outcome). Two notebooks are included; each was co-developed with the help of a different generative AI assistant:

- `24168791_ChatGPT.ipynb` - notebook produced with **ChatGPT**
- `24168791_Claude.ipynb` - notebook produced with **Claude**

Both notebooks run end to end without manual edits in Google Colab, local Jupyter or Kaggle, and reproduce every figure referenced in the written report.

## Key methodological choices

The two notebooks adopt deliberately distinct methodologies so the tool comparison in the report is substantive rather than a trivial side-by-side of identical code:

| Dimension | ChatGPT notebook | Claude notebook |
|---|---|---|
| Train-test splits | 80/20 and 70/30 | 75/25 and 70/30 |
| Random seed | 7 | 11 |
| Imputer (inside Pipeline) | `SimpleImputer(strategy='median')` | `KNNImputer(n_neighbors=5)` |
| Hyperparameter search | `RandomizedSearchCV` (30 iters) | `RandomizedSearchCV` (50 iters) |
| Headline metric | F1 (minority class) | ROC AUC |
| Imputation sensitivity | Median vs Mean | KNN vs Median |

**Imputation is performed inside the scikit-learn `Pipeline`** in both notebooks, so the imputer and scaler are fitted on training folds only during cross-validation. This avoids both test-fold leakage and the target leakage that would arise from imputing conditional on the outcome label.

## Files in this repository

| File | Purpose |
|---|---|
| `24168791_ChatGPT.ipynb` | Notebook co-developed with ChatGPT |
| `24168791_Claude.ipynb` | Notebook co-developed with Claude |
| `MLNN_assignment_data_2026A.xlsx` | Provided dataset (776 rows × 9 cols) |
| `requirements.txt` | Python dependencies |
| `README.md` | This file |
| `LICENSE` | MIT licence |
