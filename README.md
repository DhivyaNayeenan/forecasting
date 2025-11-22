Project Overview
This notebook implements a Prophet time series forecasting model with custom regressors using synthetically generated daily business data spanning 4 years (2020-2023).

Key Components
1. Data Generation
Timeframe: 1,461 daily entries (Jan 1, 2020 - Dec 31, 2023)

Base Components:

Linear trend (50 to 150 range)

Yearly seasonality (15 amplitude, sinusoidal)

Weekly seasonality (5 amplitude)

Random noise (amplitude 5)

2. Custom Regressors
Promotional Events: Quarterly 3-day events (March, June, September, December)

Economic Indicator: Sinusoidal pattern with random noise, simulating economic cycles

3. Model Implementation
Prophet Model with 95% confidence interval

Custom Regressors: Added promotional events and economic indicators

Seasonality: Explicit yearly, weekly, and daily seasonality enabled

4. Technical Challenges & Solutions
Installation Issues: Prophet library compatibility problems resolved by reinstalling to version 1.2.1

Stan Backend Errors: Multiple instantiation attempts required to resolve dependency issues

5. Model Validation
Cross-validation using Prophet's built-in tools:

Initial training: 730 days

Period: 180 days

Horizon: 365 days

Performance Metrics: MAE, RMSE, MAPE calculated on validation results

6. Forecasting & Analysis
365-day future forecast generated

Regressor patterns extended into future period

Visualization: Forecast plots with confidence intervals against historical data

Key Features
Synthetic Data Realism: Combines trend, seasonality, external factors, and noise

Custom Regressor Integration: Demonstrates impact of marketing and economic factors

Comprehensive Validation: Proper time-series cross-validation methodology

Production-ready: Includes future forecasting capabilities

Technical Stack
Python Libraries: pandas, numpy, Prophet

Time Series: Facebook Prophet with custom regressors

Validation: Walk-forward cross-validation

Metrics: Standard time series error metrics

The project successfully demonstrates a complete time series forecasting workflow from synthetic data generation through model implementation, validation, and future prediction, with particular emphasis on the impact of external regressors on business metrics.

