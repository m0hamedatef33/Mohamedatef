# Advertising Sales Prediction

A supervised machine-learning regression exercise using advertising-channel data to estimate product sales.

## Workflow
- Load the advertising dataset with Pandas.
- Inspect schema, duplicates, and missing values.
- Encode the categorical `Influencer` feature (Nano, Micro, Macro, Mega).
- Detect and remove outliers from the advertising-channel columns.
- Split the data into training and test sets.
- Standardize the numeric advertising features.
- Train a Scikit-learn Linear Regression model.
- Evaluate predictions with Mean Squared Error.

## Expected dataset
Place `Advertising_Data_Set.csv` beside the notebook/script. The dataset is not included in the uploaded materials, so the project will not run end-to-end until that CSV is added.

## Stack
Python, Pandas, NumPy, Scikit-learn, StandardScaler, Linear Regression, datasist.

## Note
This is a learning project. The original notebook is the implementation reference; results depend on the exact dataset and preprocessing choices.