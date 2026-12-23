# Short Interest in U.S. Stocks since 2018: FINRA Days-to-Cover for 800 Liquid Stocks, Aggregate Short Interest and Market Returns, Crowded Shorts and Squeezes, and Cross-Sectional Return Forecasts from LightGBM and an LSTM

Short sellers borrow shares and sell them, betting that prices will fall. Twice a month every U.S. broker-dealer reports its customers' open short positions to FINRA, which publishes them per stock about a week and a half later together with the stock's average daily volume. **Days to cover**, short interest divided by average daily volume, measures how crowded a short is: how many days of normal trading it would take for all shorts to buy back.

Research finds that short sellers are, on average, informed: heavily shorted stocks tend to underperform, and high aggregate short interest has predicted weak market returns. Crowded shorts can also **squeeze**: when the price rises, shorts forced to buy back push it higher still. This notebook tests these ideas on public data:

1. Builds a panel of **800 liquid stocks** from FINRA's consolidated short interest since 2018, with prices and volumes from Yahoo Finance.
2. Measures **aggregate short interest** over time and whether it predicts the S&P 500 over the next one to six months.
3. Tests whether **days to cover** and **changes in short interest** predict each stock's return over the next half month, with portfolio sorts and Fama–MacBeth regressions.
4. Measures **squeezes**: how often heavily shorted stocks jump.
5. Forecasts the cross-section of returns walk-forward with **LightGBM** and an **LSTM** and turns the forecasts into long–short portfolios.

**Data.** FINRA Query API (consolidated short interest, twice-monthly settlement dates since January 2018); Yahoo Finance (daily adjusted prices and volumes, SPDR S&P 500 ETF).

**Methods.** Publication-lag alignment, aggregate predictive regressions with Newey–West errors, quintile sorts, Fama–MacBeth regressions, event frequencies, LightGBM with SHAP, LSTM (PyTorch), walk-forward long–short portfolios.

**Key output.** Aggregate short interest and its predictive power; the days-to-cover return spread; squeeze frequencies; ML portfolio performance.

---

## Why it matters

Twice a month FINRA publishes every U.S. stock's short interest and days to cover. A panel of 800 liquid stocks since 2018 tests the classic findings on public data. Neither aggregate short interest (for the S&P 500) nor days to cover and changes in short interest (for individual stocks) predicts returns significantly: the signs match the literature, but the spreads are about 1.5% a year and insignificant in this liquid, post-2018 sample. Crowded shorts do squeeze: stocks with 7 or more days to cover jump 30% within a month about 1.6 times as often as typical stocks, controlling for volatility. Long–short portfolios from a linear model, LightGBM and an LSTM earn 3–10% a year before costs, none significant.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY`, `FINRA_CLIENT_ID` and `FINRA_CLIENT_SECRET` (a free FINRA Public credential).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 30 minutes).

## Data sources

| Data | Source |
|---|---|
| FINRA Query API: consolidated short interest | https://developer.finra.org/ |
| Yahoo Finance: stock prices and volumes, SPY | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_short_interest.png`
- `aggregate_short_interest.csv`
- `dashboard.html`
- `dashboard.png`
- `fama_macbeth.csv`
- `ml_portfolios.csv`
- `quintile_sorts.csv`
- `squeezes.csv`

## Key assumptions

- Consolidated short interest for NYSE, Nasdaq and NYSE American stocks from January 2018; panel = 800 stocks with the highest median dollar volume among the 1,400 with the largest share volume present in at least 80% of reports; days to cover = short interest / FINRA average daily volume.
- Publication date = settlement date + 8 business days; predictors known at publication and returns measured to the next publication date; aggregate short interest detrended by its trailing 48-report average.
- Quintile sorts and Fama–MacBeth with Newey–West errors; ML targets are cross-sectionally demeaned half-month returns, LightGBM refitted each January from 2022, the LSTM every two years; equal-weighted top-minus-bottom quintiles without costs.

## Suggested commit plan

1. `finra-short-interest: add FINRA short interest, universe and prices`
2. `finra-short-interest: add aggregate short interest and market predictability`
3. `finra-short-interest: add quintile sorts, Fama-MacBeth and squeeze analysis`
4. `finra-short-interest: add LightGBM and LSTM cross-sectional forecasts and portfolios`
5. `finra-short-interest: add charts, dashboard and narrative`

## References

- FINRA. *Query API: consolidated short interest (otcMarket group).* developer.finra.org.
- Yahoo Finance. Daily adjusted prices and volumes for U.S. stocks and the SPDR S&P 500 ETF.
- Rapach, D. E., Ringgenberg, M. C., and Zhou, G. (2016). "Short Interest and Aggregate Stock Returns." *Journal of Financial Economics*, 121(1), 46–65.
- Desai, H., Ramesh, K., Thiagarajan, S. R., and Balachandran, B. V. (2002). "An Investigation of the Informational Role of Short Interest in the Nasdaq Market." *Journal of Finance*, 57(5), 2263–2287.
- Hong, H., Li, W., Ni, S. X., Scheinkman, J. A., and Yan, P. (2016). "Days to Cover and Stock Returns." NBER Working Paper 21166.
- Boehmer, E., Jones, C. M., and Zhang, X. (2008). "Which Shorts Are Informed?" *Journal of Finance*, 63(2), 491–527.
- Fama, E. F., and MacBeth, J. D. (1973). "Risk, Return, and Equilibrium: Empirical Tests." *Journal of Political Economy*, 81(3), 607–636.
- Gu, S., Kelly, B., and Xiu, D. (2020). "Empirical Asset Pricing via Machine Learning." *Review of Financial Studies*, 33(5), 2223–2273.
- Ke, G., et al. (2017). "LightGBM: A Highly Efficient Gradient Boosting Decision Tree." *NeurIPS 30*.
- Hochreiter, S., and Schmidhuber, J. (1997). "Long Short-Term Memory." *Neural Computation*, 9(8), 1735–1780.
- Lundberg, S. M., and Lee, S.-I. (2017). "A Unified Approach to Interpreting Model Predictions." *NeurIPS 30*.
