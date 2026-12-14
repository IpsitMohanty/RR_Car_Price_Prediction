# Used Car Price Prediction

This is my assignment on predicting used car prices from AutoScout listings, using Linear, Ridge and Lasso regression.

## What I did
- Cleaned the data, removed duplicates and handled outliers
- Built features, including flags from the equipment text columns
- Trained a baseline linear model, then tuned Ridge and Lasso with cross-validation
- Compared all three models and wrote up the findings

## What I found
- Lasso did best on the test set (R2 0.885, about 8% average error), but Linear, Ridge and Lasso were almost tied
- Power, age, mileage and car model drive price the most
- A gradient boosting check reached R2 0.944, so most of the leftover error comes from non-linear patterns that a linear model cannot capture

## What's in here
- RR_Car_Price_Prediction_Ipsit_Mohanty.ipynb - the notebook with all the code
- RR_Car_Price_Prediction_Ipsit_Mohanty.pdf - the report
- plots/ - all the charts
- model_metrics.csv and benchmark_metrics.csv - the results tables

## Data
AutoScout used car data from Kaggle. It is not included here, so download it from Kaggle if you want to rerun the notebook.

Ipsit Mohanty