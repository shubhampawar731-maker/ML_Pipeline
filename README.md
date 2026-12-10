# Cars93 Price Prediction

Predicting car prices with machine learning, using the Cars93 dataset (93 cars).

## Goal
Predict `Price` (in thousands of US dollars) from a car's features. This is a regression problem.

## Steps
1. Load the data and remove duplicate rows
2. Fill missing values (mean for numbers, most frequent value for text)
3. One-hot encode text columns
4. Split into 80% training and 20% test data
5. Train and compare Linear Regression, Decision Tree and Random Forest

`Min.Price` and `Max.Price` are removed before training, because `Price` is their midpoint (data leakage).

## How to run
```
pip install -r requirements.txt
python cars93_pipeline.py
```

## Results
| Model | R2 | MAE | RMSE |
|---|---|---|---|
| Linear Regression | _add_ | _add_ | _add_ |
| Decision Tree | _add_ | _add_ | _add_ |
| Random Forest | _add_ | _add_ | _add_ |

## Limitations
- The dataset is small, so scores can change a lot with a different split.
- Missing values are filled before the train/test split. Learning them from training data only would be stricter.

## Possible improvements
- Cross-validation
- Visualisations
- A scikit-learn Pipeline

