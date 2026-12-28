# Adult Census Income — EDA & Classification

Explores the official **UCI Adult Census Income** dataset (OpenML `version=2`, **48,842** raw records → **48,790** deduplicated rows) and builds a baseline `ColumnTransformer` + balanced Logistic Regression pipeline to classify income bands (`<=50K` and `>50K`).

> **Upgraded End-to-End Version:** See the standalone production-style repository **[`adult-income-ml-pipeline`](https://github.com/m0hamedatef33/adult-income-ml-pipeline)** featuring 5-fold CV benchmarking across 4 models (`HistGradientBoosting` **ROC-AUC `0.9260`**, **PR-AUC `0.8208`**, **F1 `0.7256`**), probability calibration, permutation importance, subgroup fairness audit, CLI, FastAPI, Docker, and GitHub Actions CI.

## Baseline Results (Executed Notebook — Held-out Test Set, 9,758 Rows)

| Metric | Value |
|---|---:|
| Accuracy | `0.8045` |
| ROC-AUC | `0.9022` |
| Precision (`>50K`) | `0.56` |
| Recall (`>50K`) | `0.85` |
| F1-score (`>50K`) | `0.68` |
| Precision (`<=50K`) | `0.94` |
| Recall (`<=50K`) | `0.79` |
| F1-score (`<=50K`) | `0.86` |

## Run
Place `adult.csv` (from UCI / OpenML `adult` v2 with target column renamed to `income`) in this folder, then run:

```bash
pip install -r ../../requirements.txt
jupyter notebook Adult_Census_Income_EDA_Classification.ipynb
```

Notebook: [Adult_Census_Income_EDA_Classification.ipynb](Adult_Census_Income_EDA_Classification.ipynb)

## Responsible Use
Historical census data contains socioeconomic disparities. This notebook is strictly for educational benchmarking — do not use this model for high-impact decisions.
