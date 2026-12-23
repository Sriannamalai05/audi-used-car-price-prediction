# Audi Used-Car Price Prediction

A regression project that estimates the listed price of a used Audi from its model, year, mileage, transmission, fuel type, tax, fuel economy, and engine size. It compares a Linear Regression baseline with a Random Forest model.

## Project contents

| File | Purpose |
| --- | --- |
| `audi_price_prediction.ipynb` | Clean, end-to-end analysis and model comparison |
| `audi.csv` | Dataset used by the notebook (10,668 listings) |
| `requirements.txt` | Python packages needed to run the notebook |

## Workflow

1. Review the dataset and summarize its features.
2. Split the listings into training and test sets (80/20, fixed random seed).
3. Clean categorical text and replace zero engine-size values using model medians learned from the training data, with a training median fallback.
4. Encode categorical features in a scikit-learn pipeline.
5. Compare Linear Regression and Random Forest with test-set R² and mean absolute error (MAE).
6. Inspect prediction errors and feature importance, and evaluate the Random Forest with five-fold cross-validation.

The engine-size imputer is part of each model pipeline, so cross-validation learns its medians from each training fold.

## Recorded holdout results

The source notebook recorded the following results on its fixed 20% test split:

| Model | Test R² | Test MAE |
| --- | ---: | ---: |
| Linear Regression | 0.839 | 3,154 |
| Random Forest | 0.967 | 1,505 |

MAE is in the dataset's price units. These are recorded notebook results; this cleaned package has not been rerun here.

## Run locally

From this directory, create and activate a Python virtual environment, then run:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Open `audi_price_prediction.ipynb` and run the cells from top to bottom. The notebook reads `audi.csv` from the same directory.

## Scope and limitations

The data contains historical Audi listings and may not reflect current market prices. Performance can vary for rare models and high-priced vehicles. Predictions are estimates for this dataset, not a valuation or buying recommendation.
