# Polynomial Regression — Position Salaries

A learning exercise comparing simple linear regression with polynomial regression on a position-versus-salary dataset.

## Workflow
- Load position level and salary data.
- Fit a simple Linear Regression model.
- Transform the feature matrix with PolynomialFeatures (degree 4).
- Fit a polynomial regression model.
- Visualize both fits against the observed data.
- Compare salary predictions at a selected position level.

## Expected dataset
The notebook expects `Position_Salaries.csv`. The uploaded notebook currently points to a Google Drive path, so update the CSV path or place the dataset in the notebook working directory before running it.

## Stack
Python, NumPy, Pandas, Matplotlib, Scikit-learn.

## Note
This is a supervised-learning practice notebook, not a production salary-estimation tool.