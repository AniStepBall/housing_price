# Housing Price Prediction Report

## Executive Summary
This report presents a comprehensive analysis of housing price prediction using linear regression models. Achieving a reducition prediction error by ~75% compared to just prediciting mean.

## Approach

### Data Overview
- **Dataset:** 15,000 housing tracts with 8 features
- **Target:** Median house values in $100k units
- **Features:** Income, house age, rooms, bedrooms, population, occupancy, and geographic coordinates
- **Data Quality:** Clean datasets with no missing values or duplicates

### Methodology
1. **Exploratory Data Analysis:** Analyzed distributions, correlations, and geographic patterns
2. **Train/Test Split:** 80/20 split with fixed random seed for reproducibility
3. **Preprocessing:** Median imputation and standardization using sklearn pipelines
4. **Models Tested:** Linear Regression, Ridge, and Lasso with hyperparameter tuning
5. **Evaluation:** 5-fold cross-validation plus holdout test set

## Key Results

### Model Performance
| Model             | CV RMSE | Test RMSE | Test MAE | Test R²  |
|-------------------|---------|-----------|-----------|---------|
| Linear Regression | 0.509  | 0.516    | 0.411     | 0.953   |
| Ridge (tuned)     | 0.509  | 0.516    | 0.411     | 0.953   |
| Lasso (tunned)    | 0.509  | 0.517    | 0.412     | 0.952   |

### Geographic Insights
- Clear geographic clustering of house values
- Costal areas (higher latitude, specific longitude ranges) shows premium pricing
- Location coordinates are among the most important predictors

## Takeaways
- Income is the dominant factor in housing prices.
- Latitude/Longitude patterns suggest spatial effects not fully captured by linear models.
- Residuals showed heteroscedasticity → assumptions slightly violated.

