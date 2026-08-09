# Fintech Market Analytics
### Equity Risk, Return & Performance Attribution | 2020–2024

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Overview

This project demonstrates a quantitative equity analytics workflow covering the core skills used by data analysts and financial analysts in fintech, asset management, and capital markets. It analyzes 5 years of daily price data (2020–2024) for 6 major stocks across three sectors — Technology, Financials, and Consumer Discretionary — covering everything from data validation through portfolio-level risk attribution.

**Key skills demonstrated:**

| Skill | Details |
|---|---|
| Return Analysis | Total return, annualized return, and annualized volatility by ticker |
| Risk Metrics | Sharpe ratio, max drawdown, rolling 60-day volatility |
| Correlation & Diversification | Full correlation matrix and cross-sector heatmap |
| Beta Calculation | Market sensitivity vs. equal-weight portfolio using regression |
| Sector Attribution | Annual returns heatmap and risk-return scatter by sector |
| Portfolio Simulation | Equal-weight $100K portfolio performance 2020–2024 |
| Statistical Testing | t-test comparing best vs. worst Sharpe ratio |
| Data Validation & QA | OHLC sanity checks, missing value audit, volume validation |
| Data Visualization | 7 multi-panel matplotlib/seaborn charts |
| Executive Reporting | Business-language summary and KPI scorecard |

---

## Dataset

The notebook attempts to download live data via `yfinance` first; if the API is unavailable (e.g., in a restricted environment), it falls back to the bundled CSV in `data/stock_prices.csv`.

- **Tickers:** AAPL, MSFT, NVDA, JPM, V, AMZN
- **Sectors:** Technology (AAPL, MSFT, NVDA) · Financials (JPM, V) · Consumer Discretionary (AMZN)
- **Period:** January 2020 – December 2024 (~1,304 trading days, 7,824 rows)
- **Columns:** Date, Ticker, Sector, Open, High, Low, Close, Volume

The bundled CSV uses calibrated synthetic pricing (Brownian Bridge-style) anchored to real 2020→2024 price endpoints, with a COVID crash injected in Q1 2020 to preserve real-world dynamics.

---

## Notebook Sections

1. **Setup & Data Load** — yfinance with CSV fallback; data validation
2. **Data Validation** — OHLC checks, missing values, volume audit
3. **Price History & Normalized Returns** — 5-year price chart + indexed to 100
4. **Return Analysis** — total return, annualized return, volatility, Sharpe ratio
5. **Correlation Heatmap & Return Distributions** — pairwise correlation matrix
6. **Drawdown Analysis** — rolling drawdown + max drawdown bar chart
7. **Rolling Volatility & Beta** — 60-day rolling vol + OLS beta vs. portfolio
8. **Sector Performance** — annual returns heatmap and risk-return scatter
9. **Portfolio Performance** — equal-weight $100K portfolio growth 2020–2024
10. **Statistical Analysis** — t-test on best vs. worst Sharpe ratio
11. **Executive Summary & Recommendations** — plain-language findings
12. **KPI Scorecard** — visual dashboard of key metrics

---

## Deliverables

| File | Description |
|---|---|
| `fintech_market_analytics.ipynb` | Executed Jupyter notebook with all outputs |
| `Fintech_Market_Analytics.pptx` | 10-slide PowerPoint for non-technical stakeholders |
| `data/stock_prices.csv` | Bundled price data (7,824 rows, 6 tickers, 2020–2024) |
| `requirements.txt` | Python dependencies |

---

## Setup

```bash
git clone https://github.com/JustinAliData/fintech-market-analytics.git
cd fintech-market-analytics
pip install -r requirements.txt
jupyter notebook fintech_market_analytics.ipynb
```

---

## Key Findings

- **NVDA returned 727%** over 5 years — driven by AI and data-center demand; highest total return but also highest volatility (52% annualized)
- **MSFT had the best Sharpe ratio (~1.55)** — strongest risk-adjusted return in the portfolio; more return per unit of risk than NVDA
- **All stocks crashed 25–41% in Q1 2020** — diversification did not protect against the COVID systemic shock; correlation spiked toward 1.0
- **Tech vs. Financials correlation is only 0.30–0.42** — genuine diversification benefit in normal market conditions; Financials act as a portfolio stabilizer

---

*Justin Ali — Data Analyst | github.com/JustinAliData*
