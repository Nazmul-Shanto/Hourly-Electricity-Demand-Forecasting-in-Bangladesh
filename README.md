
# Bangladesh Electricity Demand Prediction Using Machine Learning

## Project Overview

This project compares six machine learning regression models for
predicting electricity demand in Bangladesh using historical demand
and time-based features.

## Dataset

- Dataset: PGCB Bangladesh Electricity Dataset
- Target variable: demand_mw
- Prediction task: One-hour-ahead electricity demand forecasting

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost

## Data Preprocessing

1. Missing value inspection
2. Duplicate timestamp handling
3. Invalid numerical value handling
4. Hourly resampling
5. Extreme target value filtering
6. Time-based feature engineering
7. Historical demand lag features

## Machine Learning Models

1. Linear Regression
2. Decision Tree
3. Random Forest
4. XGBoost
5. LightGBM
6. CatBoost

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R2 Score

## Model Comparison

| Model             |     MAE |    RMSE |   R2 Score |
|:------------------|--------:|--------:|-----------:|
| Random Forest     | 251.22  | 596.868 |     0.9307 |
| XGBoost           | 244.952 | 598.396 |     0.9304 |
| LightGBM          | 242.056 | 605.116 |     0.9288 |
| CatBoost          | 249.901 | 609.526 |     0.9278 |
| Decision Tree     | 317.62  | 672.401 |     0.9121 |
| Linear Regression | 328.902 | 679.931 |     0.9101 |

## Final Test Results

- Best Model: Random Forest
- MAE: 263.5089
- RMSE: 520.1267
- R2 Score: 0.9473

## Visualizations

### Model Comparison

![Model Comparison](outputs/model_comparison.png)

### Actual vs Predicted

![Actual vs Predicted](outputs/actual_vs_predicted.png)

### Feature Importance

![Feature Importance](outputs/feature_importance.png)

## Repository Structure

- notebooks/
- outputs/
- README.md
- requirements.txt

## How to Run

1. Clone this repository.
2. Install dependencies using requirements.txt.
3. Open the notebook in Google Colab.
4. Upload the Excel dataset.
5. Run the notebook cells sequentially.

## Notes

The experiment uses chronological training, validation and testing
splits to preserve temporal order.

The model uses historical demand and calendar features.

## License and Attribution

Refer to the original dataset provider for licensing and attribution.


