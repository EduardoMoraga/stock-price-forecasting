# Stock Price Forecasting: ARIMA vs Prophet vs LSTM

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

<p align="center">
  <img src="outputs/figures/model_comparison.png" width="700" alt="Model Comparison"/>
</p>

## Business Context

Time series forecasting is a fundamental skill in data science. This project compares **three different approaches** to predict Amazon (AMZN) stock prices, from classical statistics to deep learning:

| Model | Approach | Best For |
|-------|----------|----------|
| **ARIMA** | Statistical, autoregressive | Short-term, interpretability |
| **Prophet** | Additive decomposition (Meta) | Trend + seasonality, robustness |
| **LSTM** | Recurrent neural network | Non-linear patterns, large datasets |

## Key Results

| Model | MAE ($) | RMSE ($) | MAPE (%) |
|-------|---------|----------|----------|
| ARIMA | - | - | - |
| Prophet | - | - | - |
| LSTM | - | - | - |

> *Exact values generated from the analysis notebook*

## Analysis Includes

- **Stationarity testing** — ADF test, differencing analysis
- **Time series decomposition** — Trend, seasonality, residuals
- **ACF/PACF analysis** — For ARIMA order selection
- **Auto ARIMA** — Automatic parameter optimization
- **Prophet components** — Weekly patterns, changepoints
- **LSTM architecture** — 2-layer LSTM with dropout regularization
- **Walk-forward evaluation** — Proper temporal train/test split

## Visualizations

<p align="center">
  <img src="outputs/figures/eda_timeseries.png" width="700" alt="EDA"/>
  <br><em>Price series, returns, distribution, and rolling volatility</em>
</p>

<p align="center">
  <img src="outputs/figures/decomposition.png" width="700" alt="Decomposition"/>
  <br><em>Time series decomposition: trend, seasonality, residuals</em>
</p>

## Project Structure

```
stock-price-forecasting/
├── README.md
├── notebooks/
│   └── stock_forecasting.ipynb   # Full multi-model comparison
├── data/
│   └── AMZN.csv                  # 252 trading days (2021-2022)
├── outputs/
│   └── figures/                  # Exported visualizations
├── requirements.txt
├── LICENSE
└── .gitignore
```

## Quick Start

```bash
git clone https://github.com/EduardoMoraga/stock-price-forecasting.git
cd stock-price-forecasting
pip install -r requirements.txt
jupyter notebook notebooks/stock_forecasting.ipynb
```

## Tech Stack

- **statsmodels / pmdarima** — ARIMA implementation
- **Prophet** — Meta's time series library
- **TensorFlow/Keras** — LSTM neural network
- **scikit-learn** — Metrics, preprocessing
- **matplotlib / seaborn** — Visualization

## About the Author

**Eduardo Moraga** — Economist & Data Scientist specializing in Trade Marketing and Business Intelligence. Currently leading BI and AI-driven optimization at [Increxa](https://increxa.com/) across LATAM.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Eduardo%20Moraga-blue?logo=linkedin)](https://www.linkedin.com/in/eduardomoragaortega/)
[![GitHub](https://img.shields.io/badge/GitHub-EduardoMoraga-black?logo=github)](https://github.com/EduardoMoraga)

---

*Part of my [Data Science Portfolio](https://github.com/EduardoMoraga) — Real-world projects at the intersection of Trade Marketing, Data Science, and AI.*
