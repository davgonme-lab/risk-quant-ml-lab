# A Machine-Learning-Enhanced DCF: Forecasting Growth and Margins from SEC Filings, Monte Carlo Valuation and a Test Against Market Prices

Most of a DCF value comes from the terminal year, and the terminal year inherits two guesses: how fast revenue will grow and what margin the company will earn. A two-point error in either moves the value by a fifth or more. This notebook replaces those guesses with machine-learning forecasts trained on every U.S. filer, turns each value into a range, and checks whether the result says anything about future returns.

**What it does.** It builds discounted-cash-flow valuations of about 250 large U.S. non-financial companies. The two inputs analysts argue about most, next year's **revenue growth** and **operating margin**, come from machine-learning models trained on the XBRL filings of every U.S. filer since 2010.

1. **Forecasting.** LightGBM and a Keras MLP are compared out of sample with the naive and mean-reversion rules analysts use, on thousands of firms a year. Quantile LightGBM gives a forecast range.
2. **Valuation.** A five-year FCFF model fades the ML forecasts towards long-run levels, and a Monte Carlo over the forecast ranges turns each value into a distribution.
3. **Testing.** Every year since 2014, the value-to-price ratio is compared with the following year's stock return, for ML inputs and for naive inputs.

**Data.** SEC EDGAR XBRL frames (revenue, operating income, D&A, capex, working capital, cash, debt, diluted shares) and submissions (SIC, tickers), Yahoo Finance (prices) and FRED (10-year Treasury).

**Methods.** A panel built from XBRL frames, walk-forward LightGBM (point and quantile) and a Keras 3 MLP, an FCFF DCF with fading and a Gordon terminal value, a Monte Carlo over quantile forecasts, and rank ICs and quintile spreads.

**Key output.** Forecast accuracy by method, value-to-price distributions today, and whether DCF signals predicted returns.

---

## Why it matters

Every DCF hinges on next year's growth and margin. Trained on the XBRL filings of every US filer since 2010, LightGBM cuts the growth forecast error from 20.5 points (naive) to 16.3 and doubles its rank correlation with outcomes. Plugged into firm-specific-beta DCFs for 250 large non-financials, the better inputs still do not make a stock signal: from 2014 to 2025 the DCF value-to-price ratio predicted returns negatively (rank IC −0.10, t −2.5), a decade in which cheap stocks kept lagging. Monte Carlo ranges today span about 89% of value, and fixing XBRL data traps (revenue sub-totals, missing debt tags, splits, ADR ratios) mattered more than the model.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY`, `SEC_USER_AGENT`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 9 minutes).

## Data sources

| Data | Source |
|---|---|
| XBRL frames and submissions (SEC EDGAR) | https://www.sec.gov/edgar/sec-api-documentation |
| Prices and split history (Yahoo Finance) | https://finance.yahoo.com |
| 10-year Treasury yield (FRED) | https://fred.stlouisfed.org |

## Outputs (`outputs/`)

- `01_ml_dcf.png`
- `dashboard.html`
- `dashboard.png`
- `dcf_valuations_by_year.csv`
- `forecast_accuracy.csv`
- `monte_carlo_dcf_today.csv`
- `value_signal_backtest.csv`

## Key assumptions

- Five-year FCFF DCF: growth fades to 2.5%, margins to their five-year median, net capex to what long-run growth requires; Gordon terminal value.
- Cost of equity = 10-year Treasury + Blume beta (0.6–2.0) × 5%; debt weight capped at 50%; WACC ≥ g + 3%; equity floored at zero.
- Excludes financials, regulated utilities, foreign filers and firm-years without debt data; valuations dated 31 March after each fiscal year.

## Suggested commit plan

1. `ml-dcf-sec: add XBRL panel with tag fallbacks and data checks`
2. `ml-dcf-sec: add LightGBM, quantile and Keras growth/margin forecasts`
3. `ml-dcf-sec: add DCF, value-signal tests, Monte Carlo ranges and dashboard`

## References

### Finance and regulation

- Chan, L. K. C., Karceski, J., & Lakonishok, J. (2003). The level and persistence of growth rates. *The Journal of Finance, 58*(2), 643–684. https://doi.org/10.1111/1540-6261.00540
- Fama, E. F., & French, K. R. (2000). Forecasting profitability and earnings. *The Journal of Business, 73*(2), 161–175. https://doi.org/10.1086/209638
- Frankel, R., & Lee, C. M. C. (1998). Accounting valuation, market expectation, and cross-sectional stock returns. *Journal of Accounting and Economics, 25*(3), 283–319. https://doi.org/10.1016/S0165-4101(98)00026-3

### Machine learning and deep learning

- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html
- Chen, X., Cho, Y. H., Dou, Y., & Lev, B. (2022). Predicting future earnings changes using machine learning and detailed financial data. *Journal of Accounting Research, 60*(2), 467–515. https://doi.org/10.1111/1475-679X.12429
- Koenker, R., & Bassett, G. (1978). Regression quantiles. *Econometrica, 46*(1), 33–50. https://doi.org/10.2307/1913643
