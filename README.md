# Stroke Risk Factor Analysis

**İnme (Felç) Risk Faktörlerinin İstatistiksel Analizi ve Sınıflandırılması**

Medical Statistics course project: which factors are linked to stroke, and how well can simple models detect stroke cases?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/akbyk/inmeRiskAnaliz/blob/main/inmeriskanaliz.ipynb)

## Results

| Model | Accuracy | Precision | Recall | ROC-AUC |
|---|---|---|---|---|
| Always "no stroke" | 0.951 | 0.000 | 0.00 | - |
| Logistic regression | 0.739 | 0.135 | **0.80** | **0.840** |
| Random Forest | 0.911 | 0.211 | 0.30 | 0.816 |

- Only 4.9% of patients had a stroke, so accuracy alone is misleading. Recall matters more here.
- Age, hypertension and glucose stay significant after adjusting for the other factors in the regression.
- Precision is low (many false alarms), so this is a course project, not a clinical tool.

## Methods

Chi-square and Mann-Whitney U tests, odds ratios, logistic regression, Random Forest.

Built with Python: pandas, SciPy, statsmodels, scikit-learn, seaborn.

## Run it

1. Download `healthcare-dataset-stroke-data.csv` from [Kaggle](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset) (5,110 patients, by fedesoriano).
2. Open the notebook in Colab with the badge above.
3. Run all cells and upload the CSV when asked.
