# Diabetes Risk Classification using Random Forest and XGBoost

**Author:** Swathi Puttu
**Student ID:** 23012345
**Module:** 7PAM2002 Machine Learning and Neural Networks
**Project framing:** Community clinic early screening

## Overview

This repository holds the code produced for the Individual Assignment of the module. It trains and compares a **Random Forest classifier** and an **XGBoost classifier** on the provided diabetes screening dataset (776 patient records, 8 input features, 1 binary outcome). Two notebooks are included; each was co-developed with the help of a different generative AI assistant:

- `pack_01_chatgpt_code.ipynb` — notebook produced with **ChatGPT**
- `pack_01_claude_code.ipynb` — notebook produced with **Claude**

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
| `pack_01_chatgpt_code.ipynb` | Notebook co-developed with ChatGPT |
| `pack_01_claude_code.ipynb` | Notebook co-developed with Claude |
| `MLNN_assignment_data_2026A.xlsx` | Provided dataset (776 rows × 9 cols) |
| `requirements.txt` | Python dependencies |
| `README.md` | This file |
| `LICENSE` | MIT licence |

The written report (`pack_01_report.docx`) and the generative-AI prompt transcripts (`p2chatgpt.pdf`, `p2Claude.pdf`) are submitted separately with the assignment.

## Run in Google Colab

Each notebook installs any missing packages on first run and resolves the dataset path automatically. Upload the dataset into the Colab session root or into `/content/drive/MyDrive/` before running.

[![Open ChatGPT notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/swathiputtu/MLNN-diabetes-classification/blob/main/pack_01_chatgpt_code.ipynb)

[![Open Claude notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/swathiputtu/MLNN-diabetes-classification/blob/main/pack_01_claude_code.ipynb)

### Colab step-by-step

1. Click the Colab badge above for the notebook you want to run.
2. In Colab, click the file icon in the left sidebar → `Upload to session storage` → upload `MLNN_assignment_data_2026A.xlsx` (it lands at `/content/`, which the notebooks check automatically).
3. `Runtime` → `Run all`. End-to-end runtime is approximately 2–4 minutes per notebook.

## Run locally

1. Install Python 3.10 or newer.
2. `pip install -r requirements.txt`
3. Place `MLNN_assignment_data_2026A.xlsx` next to the notebooks (or inside a `data/` folder).
4. Open each notebook in Jupyter or Visual Studio Code and run top to bottom.

## Reproducibility

All random operations use fixed seeds (`random_state=7` in the ChatGPT notebook, `random_state=11` in the Claude notebook). Train-test splits are stratified on the outcome label so the class balance is preserved in both folds. Cross-validation uses `StratifiedKFold(n_splits=5, shuffle=True)` with the same random state. Running either notebook top to bottom reproduces every figure and table referenced in the submitted report.

## Dataset notes

The dataset is deliberately noisy: it mixes unit-tagged strings (`28.5 kg/m2`), comma decimals, quoted numerics, the sentinel value `-999`, the word `zero`, and twelve different outcome label spellings. The cleaning routine in each notebook parses every recoverable value rather than dropping rows, so all 776 records are retained. Biologically implausible zeros in `glucose`, `blood_pressure`, `skin_thickness`, `insulin` and `bmi` are flagged as missing and handed to the Pipeline-based imputer; zeros in `pregnancies` are kept as valid.

## Headline results

| Notebook | Headline metric | Winning model | Test-fold score | 95% bootstrap CI |
|---|---|---|---|---|
| ChatGPT | F1 (minority class) | Random Forest @ 80/20 | 0.695 | 0.595 – 0.781 |
| Claude  | ROC AUC             | XGBoost @ 70/30       | 0.861 | 0.784 – 0.891 |

See the written report for the full discussion.

## Acknowledgements

Generative AI tools (ChatGPT and Claude) were used to assist with code authorship, as permitted by the assignment brief. The prompts used are documented in the accompanying PDF transcripts.

## Licence

MIT (see `LICENSE`).
