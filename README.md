# Coffee-Shop-Revenue-Forecasting
This project predicts the daily revenue of a coffee shop using time series forecasting techniques. 

## Overview
This project predicts the daily revenue of a coffee shop using time series forecasting techniques. 
The model leverages historical sales data to make accurate predictions for future revenue, helping in business planning and decision-making.

## Dataset
The dataset contains daily revenue records (`Revenue`) and corresponding order dates (`Order_date`). 
Data preprocessing includes:
- Sorting by date
- Handling missing values (if any)
- Visualizing trends and seasonality
- Transforming data for stationarity (Box-Cox transformation)

## Methodology
1. **Exploratory Data Analysis (EDA)**: 
   - Rolling mean & variance plots to inspect trend and seasonality
   - ADF test for stationarity
2. **Data Transformation**: 
   - Box-Cox transformation to stabilize variance
   - Differencing to achieve stationarity
3. **Model Selection**: 
   - SARIMA (Seasonal ARIMA) chosen based on ACF/PACF plots and seasonal patterns
   - Parameters tuned for best performance
4. **Forecasting**:
   - Predict future revenue for the next 2 months
   - Forecast includes confidence intervals to visualize prediction uncertainty
5. **Evaluation**:
   - Metrics: MSE, RMSE, MAE
   - Comparisons between transformed and original scale

## Tools & Libraries
- Python 3.x
- pandas, numpy
- matplotlib, seaborn
- statsmodels (SARIMAX)
- scipy (Box-Cox transformation)
- scikit-learn (evaluation metrics)

## Outcome
- Accurate short-term revenue predictions for business planning
- Visualizations of historical revenue vs forecast
- CSV output with predicted revenue and confidence intervals
