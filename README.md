# Wildfire Prediction

This repository contains a wildfire prediction project using the UCI Forest Fires dataset.

## Files

- `forestfires.csv` — Raw dataset used for training and prediction.
- `wildfire_prediction.ipynb` — Jupyter notebook containing data loading, preprocessing, model training, evaluation, and a live prediction helper.

## Purpose

The notebook trains multiple classification models and uses the best-performing model to predict whether conditions are likely to produce a wildfire.

## Features

- Data exploration and visualization
- Label encoding of `month` and `day`
- Created engineered features like `temp_humidity_ratio`, `fire_danger_index`, `drought_risk`, and `wind_temp`
- Training of multiple classifiers: Logistic Regression, Random Forest, Gradient Boosting, and XGBoost
- A prediction helper that accepts manual input values and returns a wildfire prediction

## Prediction Inputs

The prediction cell accepts these fields:

- `X`, `Y` — spatial coordinates
- `temp` — temperature in Celsius
- `RH` — relative humidity (%)
- `wind` — wind speed
- `rain` — rain amount
- `FFMC` — Fine Fuel Moisture Code
- `DMC` — Duff Moisture Code
- `DC` — Drought Code
- `ISI` — Initial Spread Index
- `month` — month name string (e.g. `aug`)
- `day` — day name string (e.g. `fri`)

## How to Use

1. Open `wildfire_prediction.ipynb` in VS Code or Jupyter Notebook.
2. Run the training cell(s) to load data and train the models.
3. Run the prediction cell to see the example prediction output.
4. Modify the values in the prediction cell and re-run it for new scenarios.

## Notes

- The notebook currently uses the trained `xgb_best` model for predictions.
- Make sure the training cell has been executed before running the prediction cell.
- The dataset is from the UCI Machine Learning Repository: Forest Fires.
