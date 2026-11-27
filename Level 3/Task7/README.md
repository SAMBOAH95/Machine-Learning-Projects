
# Walmart Sales Forecasting

## Project Overview
This project develops machine learning models to forecast weekly sales
using the Walmart Recruiting Store Sales dataset.

The objective is to analyse historical sales patterns, engineer relevant
features, train forecasting models, and evaluate their predictive performance.

## Dataset
The project uses the Walmart Recruiting Store Sales dataset from Kaggle.

Files include:
- train.csv
- test.csv
- features.csv
- stores.csv

The training dataset contains 421,570 records before feature engineering.

## Methodology

1. Data loading and exploration
2. Data cleaning and missing-value treatment
3. Exploratory data analysis
4. Feature engineering
5. Chronological training and testing split
6. Model development and evaluation
7. Feature importance analysis
8. Seasonal decomposition and visualization

## Feature Engineering
The engineered features include:
- Year, Month, Quarter, Week and Day
- Month start and month end indicators
- Lag features (1, 2 and 4 weeks)
- Four-week rolling mean

## Models Evaluated
- Naive Forecasting
- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

## Model Performance

| Model | MAE | RMSE | R2 |
|---|---:|---:|---:|
| Naive Forecasting | 1557.7035 | 3474.8666 | 0.9750 |
| Linear Regression | 1780.0421 | 3371.9493 | 0.9764 |
| Random Forest | 1345.5312 | 2838.4378 | 0.9833 |
| XGBoost | 1311.1709 | 2753.1530 | 0.9843 |

XGBoost achieved the best performance among the evaluated models.

## Visualizations
The Visualizations folder contains:
- all_model_comparison.png
- feature_importance.png
- seasonal_decomposition.png
- xgboost_actual_vs_predicted.png

## Results
The XGBoost model achieved:
- MAE: 1311.1709
- RMSE: 2753.1530
- R-squared: 0.9843

Lag_1 and Rolling_Mean_4 were the most influential features
in the Random Forest feature importance analysis.

## Evaluation Approach
The dataset was divided chronologically to preserve temporal order.
The reported test results represent rolling one-week-ahead forecasting,
where actual sales from preceding weeks are available when generating
the next week's prediction.

## Limitations
- The evaluation represents rolling one-week-ahead forecasting,
  not a single multi-step forecast of the entire future period.
- Markdown features are assumed available for the prediction week.
- Seasonal decomposition is based on approximately 143 weekly observations,
  providing only a limited number of annual seasonal cycles.
- Feature importance indicates predictive contribution, not causation.

## Project Structure

Task7/
|
|-- Dataset/
|-- Results/
|-- Visualizations/
|-- README.md

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Statsmodels
- Google Colab

## Author
Samuel Boah

Machine Learning Track - Elevvo Pathways
