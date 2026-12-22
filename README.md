# Rainfall Time Series Forecasting

Forecasts monthly rainfall for the next 12 months and the highest daily rainfall for each month, using monthly data from the Changi Climate Station (January 1982 to June 2020).

## Goals
1. Data understanding and preprocessing
2. ML model to forecast rainfall

## Data
Three monthly files with 462 rows each and no missing values: total rainfall (mm), highest daily rainfall (mm) and number of rainy days (days with 0.2 mm or more). See `data/README.md`.

## Approach
- **Preprocessing:** merged the files, converted `month` to a date index, checked duplicates and frequency.
- **Exploration:** trend and seasonality plots, decomposition, ADF stationarity test, ACF/PACF.
- **Modelling:** seasonal naive baseline, SARIMA and Holt-Winters, tested on the last 12 months (July 2019 to June 2020).
- **Final forecast:** SARIMA retrained on all data for both targets.

## Key findings
- Strong yearly pattern: wettest from November to January, driest in February.
- No long-term trend, and both series are stationary.
- Rainfall is mostly random, so models improve only slightly on the baseline.

## Results (last 12 months)

| Target | Model | RMSE | MAE |
|---|---|---|---|
| Total rainfall | Seasonal Naive | 112.54 | 87.97 |
| | **SARIMA** | **99.37** | 90.18 |
| | Holt-Winters | 102.14 | 92.66 |
| Highest daily rainfall | Seasonal Naive | 27.30 | 22.47 |
| | **SARIMA** | 25.04 | **18.79** |
| | Holt-Winters | 24.94 | 19.89 |

## Forecast (July 2020 to June 2021)
Saved in `outputs/rainfall_forecast.csv`. Total rainfall peaks in December 2020 (about 325 mm) and is lowest in February 2021 (about 104 mm). The highest daily rainfall is forecast at about 78.5 mm in December 2020.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook rainfall_forecasting.ipynb
```
Add the data files to `data/` first.

## Project structure
```
rainfall_forecasting.ipynb   main notebook
data/                        input files (see data/README.md)
outputs/rainfall_forecast.csv   final forecast
requirements.txt
```

## Limitations
- Extreme rainfall months are hard to predict, and the forecasts are smoother than real rainfall.
- Only 12 months were used for testing.

## Tools
Python, pandas, statsmodels, scikit-learn, matplotlib.
