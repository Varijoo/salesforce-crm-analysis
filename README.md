# Salesforce (CRM) Stock & Financial Analysis

Financial time series analysis of Salesforce Inc. ($CRM) stock using moving averages, Prophet forecasting, and fundamental ratio analysis. Built as a final-semester financial analytics project combining Python, yfinance, and real market data.

## Problem Statement
How has Salesforce's stock performed from 2020–2025, and what does the trend suggest going forward? This project applies technical analysis (EMA, SMA) and Prophet forecasting to $CRM historical data, alongside fundamental financial statement analysis from CRM company reports.

## Datasets
- **$CRM Stock Data** — downloaded via `yfinance` (2020–2025, monthly)
- `crm_stock_data_2020_2025.csv` — cached stock data
- `crm_balance_sheet_raw.csv` — balance sheet data
- `crm_cash_flow_raw.csv` — cash flow statement
- `crm_income_statement_raw.csv` — income statement

## Approach
1. **Data acquisition** — `yfinance.download()` for $CRM monthly close prices
2. **EMA (Exponential Moving Average)** — short vs long-term trend signals
3. **SMA (Simple Moving Average)** — trend smoothing and crossover signals
4. **Prophet Forecasting** — future price trend projection with uncertainty intervals
5. **Fundamental Analysis** — ratio analysis on income/balance sheet data

## Key Insights
- $CRM showed strong recovery post-2022 correction with bullish EMA crossover
- Prophet model identifies upward trend continuation into 2025
- SMA 50/200 crossover signals used as buy/sell reference points

## Tech Stack
`Python` · `yfinance` · `Prophet` · `pandas` · `numpy` · `matplotlib` · `seaborn` · `tabulate`

## Files
| File | Description |
|------|-------------|
| `salesforce.ipynb` | Main analysis notebook |
| `crm_stock_data_2020_2025.csv` | Historical $CRM stock data |
| `crm_balance_sheet_raw.csv` | Balance sheet |
| `crm_cash_flow_raw.csv` | Cash flow statement |
| `crm_income_statement_raw.csv` | Income statement |

## How to Run
```bash
pip install yfinance prophet pandas numpy matplotlib seaborn tabulate
jupyter notebook salesforce.ipynb
```
