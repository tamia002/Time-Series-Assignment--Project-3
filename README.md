# ARIMA Modeling of Apple Daily Stock Returns

## Project Overview
This project applies time series econometric techniques to analyse and forecast Apple daily stock returns using the ARIMA model.

The focus of the study is to examine stationarity, temporal dependence, model diagnostics, and forecasting performance.

## Dataset Selection
Three datasets were initially considered:
- Apple closing prices
- Microsoft closing prices
- Apple daily returns

Apple daily returns were selected because they are more suitable for financial time series modelling due to their stationarity and reduced trend effects.

## Objectives
- Analyze Apple stock return behavior
- Test for stationarity using ADF test
- Identify temporal dependence using ACF/PACF
- Build an ARIMA forecasting model
- Evaluate model performance using diagnostic tests
- Assess limitations of the model

## Methodology
1. Data collection from Yahoo Finance
2. Data cleaning and transformation into returns
3. Exploratory Data Analysis
4. Stationarity testing (ADF test)
5. ARIMA model fitting
6. Parameter estimation and interpretation
7. Forecasting
8. Residual diagnostics

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- yfinance

## Key Findings
- Apple returns are stationary
- ARIMA model captures short-term dependence
- Some volatility remains unexplained in residuals
- Model performs well for short-term forecasting

## Project Structure
```
Financial_Econometrics_Project3/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebook.ipynb
├── README.md
├── requirements.txt
```

## References
See notebook "References" section (MLA formatted).