# Canadian Lynx Population Forecasting — Time Series & XAI

## Overview
Compared 6 forecasting models on 113 years of Canadian lynx trapping data (1821–1934)
to predict population cycles and identify key predictors using Explainable AI techniques.

## Models Compared
- AR (AutoRegressive)
- MA (Moving Average)
- ARIMA
- SARIMA
- Random Forest
- LSTM (Long Short-Term Memory)

## Results

| Model | RMSE | MAPE | Notes |
|---|---|---|---|
| AR | higher | higher | Simple baseline |
| ARIMA | moderate | moderate | Best classical model |
| SARIMA(2,0,0)(2,1,0)[10] | AIC 115.75 | Ljung-Box p=0.79 | Best statistical model |
| Random Forest | **0.499** | **6.24%** | Best overall model |
| LSTM | higher | higher | Underperformed on short series |

**Best model: Random Forest (RMSE = 0.499, MAPE = 6.24%)**

## Methodology
- Log transformation to stabilise variance
- ACF/PACF analysis for parameter selection
- Outlier detection using tsoutliers()
- Rolling diagnostics and residual validation
- SHAP and ALE applied to Random Forest to interpret feature importance
- Confirmed 10-year predator-prey cycle via lag feature importance

## Explainability
Applied SHAP (SHapley Additive exPlanations) and ALE (Accumulated Local Effects)
to interpret Random Forest predictions and confirm ecological patterns in the data.

## Tools & Libraries
R, forecast, fpp3, keras, randomForest, ggplot2, SHAP, ALE

## Dataset
Annual Canadian lynx trappings 1821–1934 (113 observations)  
Classic ecological time series dataset
