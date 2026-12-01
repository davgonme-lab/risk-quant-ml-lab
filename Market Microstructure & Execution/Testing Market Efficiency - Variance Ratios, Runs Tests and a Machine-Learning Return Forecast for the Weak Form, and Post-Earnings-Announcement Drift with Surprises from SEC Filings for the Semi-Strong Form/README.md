# Testing Market Efficiency: Variance Ratios, Runs Tests and a Machine-Learning Return Forecast for the Weak Form, and Post-Earnings-Announcement Drift with Surprises from SEC Filings for the Semi-Strong Form

The **efficient market hypothesis** (Fama, 1970) comes in three forms. In the CFA curriculum's version:

- **Weak form:** prices reflect all past trading data, so past returns cannot predict future returns. The tests are statistical: **autocorrelation**, **runs tests** and **variance ratios** (Lo and MacKinlay, 1988), which compare the variance of *q*-day returns with *q* times the variance of daily returns (a ratio of 1 under a random walk).
- **Semi-strong form:** prices reflect all public information. The classic test is the **event study**, and its most durable anomaly is **post-earnings-announcement drift (PEAD)**: after a good earnings surprise, prices keep rising for weeks (Ball and Brown, 1968; Bernard and Thomas, 1989).
- **Strong form:** prices reflect even private information; insider-trading studies test it and are not repeated here.

This notebook runs the first two on today's members of the **S&P 500** (large caps) and the **S&P SmallCap 600** (small caps), 2011–2026:

1. **Weak form:** variance ratios, runs tests and first-order autocorrelation for the index ETFs, equal-weighted portfolios and every stock, in two sub-periods; then a **LightGBM** forecast of next-week returns from past returns, tested out of time and after trading costs.
2. **Semi-strong form:** announcement dates from **8-K filings (Item 2.02)**, standardised unexpected earnings (**SUE**) from XBRL quarterly EPS, and abnormal returns from day 2 to day 61 after the announcement. Is there still drift, is it larger in small caps, and does a **machine-learning surprise** that combines SUE, the revenue surprise and the announcement-day return find more of it than SUE alone?

**Data.** iShares Core S&P 500 (IVV) and Core S&P Small-Cap (IJR) holdings; Yahoo Finance (daily prices); SEC submissions API (8-K filing times and items); SEC XBRL frames (quarterly and annual diluted EPS and revenue).

**Methods.** Lo–MacKinlay variance ratios with heteroskedasticity-robust *z*-statistics, Wald–Wolfowitz runs tests, autocorrelation, LightGBM classification of next-week returns, event study with market-adjusted abnormal returns, standardised unexpected earnings, decile portfolios, LightGBM regression of the drift, out-of-time tests.

**Key output.** How often the random walk is rejected and whether that is exploitable after costs; the size of the post-earnings drift by surprise decile, size group and period; and whether ML surprise measures improve on SUE.

---

## Why it matters

On 1,098 S&P 500 and S&P SmallCap 600 stocks (2011–2026), variance ratios and runs tests reject the random walk for far more stocks than chance (mostly short-term reversal), but a weekly LightGBM forecast and a reversal rule both lose money once trading costs are paid. Using 50,107 earnings announcements dated from 8-K Item 2.02 and surprises from XBRL EPS, prices react sharply on the announcement but the classic post-earnings drift is gone (top-minus-bottom SUE spread under 0.5%, not significant). A machine-learning model finds a 3–5% spread out of time, but from volatility and momentum rather than from the earnings news.

## How to run

1. `conda activate quant-risk`. Put `SEC_USER_AGENT` and `FRED_API_KEY` in `.env` (the FRED key is required by the shared setup cell).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 40 minutes on the first run (submissions of 1,100 companies, XBRL frames and Yahoo daily prices), about 5 minutes afterwards).

## Data sources

| Data | Source |
|---|---|
| iShares Core S&P 500 (IVV) and Core S&P Small-Cap (IJR) holdings | https://www.ishares.com/ |
| SEC EDGAR submissions API and XBRL frames API | https://www.sec.gov/search-filings/edgar-application-programming-interfaces |
| Yahoo Finance: daily prices | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_market_efficiency.png`
- `dashboard.html`
- `dashboard.png`
- `ml_surprise_test.csv`
- `pead_spreads.csv`
- `variance_ratio_indexes.csv`
- `weak_form_stocks_summary.csv`
- `weekly_forecast_test.csv`

## Key assumptions

- Universe: today's S&P 500 and S&P SmallCap 600 members (survivorship-biased); daily total-return prices; sub-periods 2011–2018 and 2019–2026; Lo–MacKinlay heteroskedasticity-robust variance-ratio tests.
- Announcement day 0 from the acceptance time of 8-K Item 2.02 (after 16:00 New York time → next day); SUE = seasonal EPS change over its standard deviation in the previous eight quarters; drift = market-adjusted return on days +2 to +61 against SPY or IJR.
- ML models trained up to 2019 and tested in 2020–2026; costs of 10 bp (large caps) and 30 bp (small caps) per one-way trade.

## Suggested commit plan

1. `market-efficiency-tests: add index members, daily prices and weak-form tests`
2. `market-efficiency-tests: add weekly LightGBM forecast and reversal rule with costs`
3. `market-efficiency-tests: add earnings dates from 8-K filings and SUE from XBRL`
4. `market-efficiency-tests: add post-earnings drift and ML surprise tests`
5. `market-efficiency-tests: add charts, dashboard and narrative`

## References

- BlackRock iShares. Core S&P 500 ETF (IVV) and Core S&P Small-Cap ETF (IJR) holdings. https://www.ishares.com/
- U.S. Securities and Exchange Commission. EDGAR submissions API and XBRL frames API. https://www.sec.gov/search-filings/edgar-application-programming-interfaces
- Yahoo Finance. Daily prices. https://finance.yahoo.com/
- CFA Institute. CFA Program Level I curriculum, Equity Investments: Market Efficiency.
- Fama, E. F. (1970). Efficient capital markets: A review of theory and empirical work. *Journal of Finance*, 25(2), 383–417.
- Lo, A. W., & MacKinlay, A. C. (1988). Stock market prices do not follow random walks: Evidence from a simple specification test. *Review of Financial Studies*, 1(1), 41–66.
- Jensen, M. C. (1978). Some anomalous evidence regarding market efficiency. *Journal of Financial Economics*, 6(2–3), 95–101.
- Ball, R., & Brown, P. (1968). An empirical evaluation of accounting income numbers. *Journal of Accounting Research*, 6(2), 159–178.
- Bernard, V. L., & Thomas, J. K. (1989). Post-earnings-announcement drift: Delayed price response or risk premium? *Journal of Accounting Research*, 27, 1–36.
- Jegadeesh, N., & Livnat, J. (2006). Revenue surprises and stock returns. *Journal of Accounting and Economics*, 41(1–2), 147–171.
- Brandt, M. W., Kishore, R., Santa-Clara, P., & Venkatachalam, M. (2008). Earnings announcements are full of surprises. Working paper, Duke University.
- Chordia, T., Subrahmanyam, A., & Tong, Q. (2014). Have capital market anomalies attenuated in the recent era of high liquidity and trading activity? *Journal of Accounting and Economics*, 58(1), 41–58.
- Lo, A. W., & MacKinlay, A. C. (1990). When are contrarian profits due to stock market overreaction? *Review of Financial Studies*, 3(2), 175–205.
