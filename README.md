# Volatility-Based Measures & Machine Learning for G7 Market Risk Premium Dynamics

**Author:** Nathaniel Yeboah Opare  
**Degree:** MSc FinTech, Risk & Investment Analysis — University of Sussex Business School  

## Overview
This repository contains the empirical econometrics and machine learning pipeline for my MSc dissertation investigating whether daily-aggregated conditional volatility measures (`GARCH(1,1)` and asymmetric `GJR-GARCH`) and non-linear machine learning models improve our understanding and out-of-sample forecasting of monthly **Market Risk Premium (MRP)** dynamics across **G7 equity markets** (United States, United Kingdom, Germany, France, Italy, Japan, and Canada) from **2010 to 2025**.

## Methodology & Pipeline
1. **Multi-Frequency Data Construction:**
   - Processes **28,231 daily equity index observations** and **1,337 monthly country-month observations** across G7 economies (`2010–2025`).
   - Computes monthly log excess returns (`MRP`), dividend yields (`DY`), term spreads (`TSP`), CPI inflation (`INFL`), and lagged risk premia.
2. **Conditional Volatility Modelling (`arch`):**
   - Estimates daily `GARCH(1,1)` and asymmetric `GJR-GARCH(1,1,1)` models with Student's *t* innovations and aggregates daily conditional variance to monthly frequency.
3. **Econometric Estimation (`statsmodels`):**
   - Estimates country-level predictive regressions using **Newey-West HAC** standard errors (`maxlags=3`) to test the risk–return trade-off.
4. **Expanding-Window Machine Learning Backtest (`scikit-learn`):**
   - Benchmarks **OLS** against time-series cross-validated (`TimeSeriesSplit`) **Elastic Net** and **Random Forest** models using a 60-month expanding window (`REFIT_EVERY=3`).
   - Evaluates out-of-sample accuracy via **RMSE**, **Permutation Feature Importance**, and pairwise **Diebold-Mariano** tests.
5. **Robustness & Stability Checks:**
   - Tests GARCH persistence stability across daily vs. monthly sampling frequencies, `GARCH` vs. `GJR-GARCH` specifications, and first-half vs. second-half subsamples.

## Key Empirical Findings
- **Asymmetric Volatility & Leverage Effect:** All G7 markets exhibit high volatility persistence (`0.936–0.978` under GJR-GARCH) and statistically significant positive asymmetry (`gamma` ranging from `0.183` in Italy to `0.288` in the US).
- **Significant Negative Volatility-Feedback Effect:** Across every G7 economy, monthly conditional volatility enters negatively and significantly (`p < 0.001`) in HAC-robust regressions (`b1` from `-0.534` in Canada to `-1.140` in Japan; UK `R² = 0.333`).
- **Out-of-Sample Machine Learning Performance:** Regularised linear (`Elastic Net`) and tree-based (`Random Forest`) models consistently reduce out-of-sample RMSE compared to baseline OLS across all seven countries (e.g., UK RMSE drops from `3.745` under OLS to `3.107` under Random Forest; US RMSE drops from `4.859` to `3.788`), though pairwise Diebold-Mariano differences remain statistically modest over the 131-month evaluation window.

## Data Note
Raw equity index and macroeconomic series were sourced from **Refinitiv Workspace** and **FRED**. In compliance with Refinitiv academic licensing terms, the raw `.xlsx` workbook is excluded from this repository. To reproduce the notebook, supply an Excel workbook (`final Data.xlsx`) containing sheets named `Equity Indices`, `Risk-Free Rates`, `Dividend Yield`, `Term Spread`, `Inflation`, and `Daily Prices` with dates in Column A and G7 country series in Columns B–H.

