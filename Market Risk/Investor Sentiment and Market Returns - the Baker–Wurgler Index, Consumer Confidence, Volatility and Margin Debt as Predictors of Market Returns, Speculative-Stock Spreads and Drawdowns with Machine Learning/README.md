# Investor Sentiment and Market Returns: the Baker–Wurgler Index, Consumer Confidence, Volatility and Margin Debt as Predictors of Market Returns, Speculative-Stock Spreads and Drawdowns with Machine Learning

Behavioural finance in the CFA curriculum lists the biases (overconfidence, herding, extrapolation) that can move prices away from value, and the indicators that analysts watch for them: investor sentiment, volatility indices, put–call ratios and **margin debt**, the borrowing that turns a falling market into **margin calls** and forced selling. Baker and Wurgler (2006, 2007) built the best-known sentiment index from market data (dividend premium, IPO volume and first-day returns, closed-end fund discounts, equity share in new issues) and found two things: high sentiment is followed by low returns on the **hard-to-value, speculative stocks** (small, young, volatile, non-dividend-paying) that sentiment pushes up most, and weaker market returns overall.

This notebook tests whether that still holds with data through 2025–2026, and whether sentiment helps to forecast **market drawdowns**:

1. **The indicators:** the Baker–Wurgler index (1965–2025), the University of Michigan consumer sentiment survey, the VIX and realised volatility, FINRA margin debt (1997–2026), credit and term spreads.
2. **Market returns:** predictive regressions of the next 1 and 12 months' U.S. market excess return on sentiment, in two sub-periods, with Newey–West errors.
3. **Speculative minus safe stocks:** monthly returns of small minus large, high- minus low-volatility and non-payers minus high-dividend portfolios, after months of positive and negative sentiment.
4. **Drawdown forecasts:** the probability that the S&P 500 falls at least 15% below today's level within twelve months, from logistic regression and LightGBM, refitted every year on past data only and compared with the historical frequency.

**Data.** Jeffrey Wurgler's investor sentiment data; FINRA margin statistics; FRED (VIX, consumer sentiment, Moody's Baa, Treasury yields); Kenneth French data library (market factor and portfolios sorted on size, variance and dividend yield); Yahoo Finance (S&P 500 index, daily and monthly). Cboe historical put–call ratios (total, equity and index options, November 2006 to October 2019).

**Methods.** Predictive regressions with Newey–West standard errors, conditional means with *t*-tests, logistic regression, LightGBM classification, expanding-window out-of-sample tests, ROC AUC, Brier skill scores.

**Key output.** Whether sentiment predicts market and cross-sectional returns today; whether the put–call ratio adds anything in 2006–2019; how much of a drawdown's probability can be forecast from sentiment, leverage and volatility; and which indicators matter.

---

## Why it matters

With the Baker–Wurgler index through 2025, FINRA margin debt, the VIX and consumer confidence, high sentiment is followed by lower market returns since 2000 (−13.6% over 12 months per standard deviation, though driven by the 2000 and 2022 episodes), and in both 1966–1999 and 2000–2025 by lower returns on volatile and non-dividend-paying stocks relative to safe ones (about 1–1.5 points a month). In expanding-window tests, a logistic model with sentiment ranks months before 15% drawdowns with an AUC of 0.67 (0.47 without sentiment), but its probabilities barely beat the historical frequency, and LightGBM does worse with so few episodes. Cboe's put–call ratio (2006–2019) behaves as a fear gauge that follows prices: it tracks the VIX and recent losses, predicts no returns and adds nothing to the drawdown model.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| Jeffrey Wurgler: investor sentiment data | https://pages.stern.nyu.edu/~jwurgler/ |
| FINRA margin statistics | https://www.finra.org/rules-guidance/key-topics/margin-accounts/margin-statistics |
| FRED: VIX, consumer sentiment, Baa and Treasury yields | https://fred.stlouisfed.org/ |
| Kenneth French data library | https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html |
| Cboe: historical put–call ratios (total, equity and index options, November 2006 to October 2019) | https://www.cboe.com/us/options/market_statistics/historical_data/ |
| Yahoo Finance: S&P 500 index | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_investor_sentiment.png`
- `02_put_call_ratio.png`
- `dashboard.html`
- `dashboard.png`
- `drawdown_forecast_scores.csv`
- `drawdown_model_drivers.csv`
- `market_return_regressions.csv`
- `monthly_indicators.csv`
- `put_call_drawdown_cv.csv`
- `put_call_return_regressions.csv`
- `speculative_spreads_by_sentiment.csv`

## Key assumptions

- Sentiment = Baker–Wurgler SENT_ORTH (orthogonalised to the business cycle), standardised; market returns = Kenneth French's market factor; Newey–West errors with 12 lags for overlapping 12-month returns.
- Speculative spreads from value-weighted French portfolios: bottom minus top size decile, top minus bottom variance quintile, non-payers minus top 30% dividend yield; grouped by the sign of sentiment at the end of the previous month.
- Drawdown event = S&P 500 at least 15% below the current month's close within 12 months; models refitted each January on months whose outcome is already known.
- Put–call ratio = monthly average of Cboe's daily equity put–call ratio (November 2006 to October 2019), standardised; return regressions with Newey–West errors; drawdown comparison in sample with the ridge-penalised logit because the window holds only two drawdown episodes.

## Suggested commit plan

1. `investor-sentiment-drawdowns: add sentiment, margin debt, volatility and market data`
2. `investor-sentiment-drawdowns: add predictive regressions of market returns`
3. `investor-sentiment-drawdowns: add speculative-stock spreads by sentiment state`
4. `investor-sentiment-drawdowns: add expanding-window drawdown forecasts`
5. `investor-sentiment-drawdowns: add Cboe put-call ratios 2006-2019`
6. `investor-sentiment-drawdowns: add charts, dashboard and narrative`

## References

- Wurgler, J. Investor sentiment data. NYU Stern School of Business. https://pages.stern.nyu.edu/~jwurgler/
- FINRA. Margin statistics. https://www.finra.org/rules-guidance/key-topics/margin-accounts/margin-statistics
- Federal Reserve Bank of St. Louis. FRED: VIXCLS, UMCSENT, BAA, GS10, TB3MS. https://fred.stlouisfed.org/
- French, K. R. Data library: Fama/French factors and portfolios formed on size, variance and dividend yield. https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
- Yahoo Finance. S&P 500 index (^GSPC). https://finance.yahoo.com/
- CFA Institute. CFA Program Level I curriculum, Portfolio Management: Behavioral Biases of Individuals; Equity Investments: Market Efficiency.
- Baker, M., & Wurgler, J. (2006). Investor sentiment and the cross-section of stock returns. *Journal of Finance*, 61(4), 1645–1680. https://doi.org/10.1111/j.1540-6261.2006.00885.x
- Baker, M., & Wurgler, J. (2007). Investor sentiment in the stock market. *Journal of Economic Perspectives*, 21(2), 129–152. https://doi.org/10.1257/jep.21.2.129
- Huang, D., Jiang, F., Tu, J., & Zhou, G. (2015). Investor sentiment aligned: A powerful predictor of stock returns. *Review of Financial Studies*, 28(3), 791–837. https://doi.org/10.1093/rfs/hhu080
- Stambaugh, R. F., Yu, J., & Yuan, Y. (2012). The short of it: Investor sentiment and anomalies. *Journal of Financial Economics*, 104(2), 288–302. https://doi.org/10.1016/j.jfineco.2011.12.001
- Newey, W. K., & West, K. D. (1987). A simple, positive semi-definite, heteroskedasticity and autocorrelation consistent covariance matrix. *Econometrica*, 55(3), 703–708.
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
