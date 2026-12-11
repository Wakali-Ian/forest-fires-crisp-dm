# Predicting Forest Fire Behaviour in Montesinho Park

**Author:** Ian Stephen Wakali
**Methodology:** CRISP-DM (Cross-Industry Standard Process for Data Mining)
**Notebook:** `Ian Wakali Forest Fires_CRISP_DM_Project.ipynb`

## Overview

Park managers in Montesinho Natural Park (north-east Portugal) have limited firefighting resources. This project asks whether weather and Fire Weather Index (FWI) data can give an early warning of which fires will become large.

Two questions guide the work:

1. **Regression:** Can we predict *how many hectares* will burn?
2. **Classification:** Can we tell whether a fire will be *larger or smaller than the median fire* (0.52 ha)?

## Dataset

UCI Forest Fires dataset (id 162): 517 fires, 12 predictors (map coordinates `X`, `Y`; `month`, `day`; FWI indices `FFMC`, `DMC`, `DC`, `ISI`; weather `temp`, `RH`, `wind`, `rain`) and the target `area` (hectares burned).

> Cortez, P. and Morais, A. (2007). *A Data Mining Approach to Predict Forest Fires using Meteorological Data.* Proceedings of the 13th EPIA 2007, Guimaraes, Portugal, pp. 512-523.

The notebook downloads the data automatically with the `ucimlrepo` package.

## What the notebook covers

| Step | Content |
|---|---|
| 1 | Load the data |
| 2 | Exploratory data analysis (skewness, log transform of `area`, correlations, scatter and residual plots) |
| 3 | Six regression models: baseline, quadratic, interactions, dummies, log predictors, combined |
| 4 | Diagnostics: R², adjusted R², AIC/BIC, 10-fold CV, residual and Q-Q plots, Cook's distance |
| 5 | Ridge and Lasso regularisation |
| 6 | Prepare data for binary classification (median split, stratified 75/25) |
| 7 | Logistic regression, confusion matrix, ROC/AUC |
| 8 | Multicollinearity check with VIF |
| 9 | Findings and recommendations |

## Key findings

- **The signal is weak.** No single weather or FWI variable is a meaningful linear predictor of burned area (|r| about 0.07 or less with ln(area + 1)).
- **Regression:** Even the best linear model explains under 4% of the variance (adjusted R²). On cross-validation, no model convincingly beats simply predicting the mean. Mean absolute error is about 16.7 ha for every model.
- **Regularisation helps, a little:** Ridge and Lasso beat the baseline (CV MSE about 1.97 and 1.96 vs 2.07) by curing the overfitting, but Lasso shrinks every predictor to zero. `DMC` and map position `X` enter first when the penalty is relaxed.
- **Classification:** Logistic regression reaches 56% test accuracy, but 10-fold CV gives accuracy 0.518 and AUC 0.542, which is barely better than chance.
- **Multicollinearity:** `DC` has a VIF of 10.2 because it acts as a proxy for time of year. Dropping it leaves performance unchanged.
- **Robustness:** One fire (row 499, the only one with `rain` = 6.4 mm) has Cook's D of 3.10 and drives the rain coefficient. The one "significant" baseline predictor (`wind`) is fragile.

**Bottom line:** with this dataset and these methods, burned area cannot be predicted reliably from weather alone. The value of the project is in showing that honestly, with proper diagnostics.

## How to run

```bash
# 1. Clone the repository
git clone https://github.com/Wakali-Ian/forest-fires-crisp-dm.git
cd forest-fires-crisp-dm

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/Scripts/activate      # Git Bash on Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter and open the notebook
jupyter notebook
```

## Tools

Python, pandas, NumPy, SciPy, statsmodels, scikit-learn, matplotlib, seaborn, ucimlrepo.

## Author

**Ian Stephen Wakali** — Data Analyst and MEL Specialist, Kenya
GitHub: [@Wakali-Ian](https://github.com/Wakali-Ian)
