# Polynomial Regression — Position Salaries

A supervised-learning exercise comparing simple linear regression with degree-4 polynomial regression on a position-versus-salary dataset.

## Workflow
- Load `Position_Salaries.csv` (position level and salary columns).
- Fit a baseline simple Linear Regression model.
- Transform features with `PolynomialFeatures(degree=4)` and fit a polynomial regression model.
- Visualize both regression fits against observed data on a high-resolution grid.
- Compare salary predictions at a sample position level (`6.5`).

## Run
Place `Position_Salaries.csv` in this folder, then run:

```bash
pip install -r ../../requirements.txt
jupyter notebook Polynomial_Regression.ipynb
```

Notebook: [Polynomial_Regression.ipynb](Polynomial_Regression.ipynb)

## Note
This is a supervised-learning practice notebook demonstrating bias-variance and nonlinear curve fitting, not a production salary-estimation tool.
