# Mutual Fund Performance: Sharpe, Treynor, Jensen's Alpha, M² and Information Ratio for U.S. Equity Funds, Skill versus Luck with the Fama–French Bootstrap, and Machine-Learning Forecasts of Future Alpha

The portfolio-management part of the CFA curriculum evaluates managers with risk-adjusted measures: the **Sharpe ratio** (excess return per unit of total risk), **Treynor ratio** (per unit of beta), **Jensen's alpha** (return above the CAPM line), **M²** (Sharpe ratio expressed as a return at the market's volatility) and the **information ratio** (active return per unit of tracking error). The question behind all of them is whether a manager has **skill**, or whether the best records are what luck alone would produce among thousands of funds.

This notebook answers it with public data:

1. **The sample:** a random draw of 2,000 fund series from the SEC's list of mutual fund and ETF tickers, with monthly net-of-fee returns from Yahoo since 2005. Funds whose returns move closely with the U.S. stock market (R² ≥ 0.75, beta 0.6–1.4) form the **U.S. equity fund** sample.
2. **Risk-adjusted performance** of each fund: Sharpe, Treynor, Jensen's alpha, M², information ratio, and the alpha of the Carhart (1997) four-factor model (market, size, value, momentum).
3. **Skill or luck:** the bootstrap of Fama and French (2010). Fund returns are rebuilt with zero alpha and resampled months, giving the distribution of alpha *t*-statistics that luck alone would produce, to compare with the actual one.
4. **Can future alpha be predicted?** Every year, funds are ranked on their past three years by past alpha alone, by a ridge regression and by **LightGBM** using alpha, *t*-statistic, R², tracking error, factor exposures, past return and volatility. The ranking is then tested on the following year's alpha, out of time for 2017–2025.

**Data.** SEC mutual fund and ETF ticker list (series and classes); Yahoo Finance (monthly adjusted fund prices, dividends reinvested, net of fees); Kenneth French data library (market, size, value and momentum factors and the risk-free rate).

**Methods.** Sharpe, Treynor, Jensen's alpha, M², information ratio, Carhart four-factor regressions, the Fama–French bootstrap of *t*(α), persistence sorts, ridge regression, LightGBM, rank information coefficients, decile spreads.

**Key output.** The distribution of risk-adjusted performance among U.S. equity funds; how many managers show skill beyond luck; and whether past performance or machine learning identifies next year's winners.

---

## Why it matters

From a random sample of 2,000 fund series in the SEC's ticker list, 392 diversified U.S. equity funds with Yahoo net returns since 2005 are evaluated. The median active fund has a Sharpe ratio of 0.54 (index-like funds 0.64), a Jensen's alpha of −1.9% a year and an information ratio of −0.34; only 18% have a positive four-factor alpha. The Fama–French bootstrap shows the actual alpha t-statistics below what zero-alpha luck would produce at almost every percentile, including the top. Past alpha separates next year's funds (rank correlation 0.14, 2.5-point decile spread) mainly by flagging persistent losers; ridge regression matches it and LightGBM does worse.

## How to run

1. `conda activate quant-risk`. Put `SEC_USER_AGENT` and `FRED_API_KEY` in `.env` (the FRED key is required by the shared setup cell).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 15 minutes on the first run (Yahoo prices for 2,000 funds and the bootstrap), about 5 minutes afterwards).

## Data sources

| Data | Source |
|---|---|
| SEC mutual fund and ETF ticker list | https://www.sec.gov/files/company_tickers_mf.json |
| Kenneth French data library: factors and momentum | https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html |
| Yahoo Finance: monthly fund prices | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_fund_performance.png`
- `alpha_forecast_deciles.csv`
- `alpha_forecast_test.csv`
- `dashboard.html`
- `dashboard.png`
- `skill_vs_luck_bootstrap.csv`
- `us_equity_fund_performance.csv`

## Key assumptions

- One share class per series, 2,000 series sampled at random; monthly net returns from adjusted prices; funds with at least 60 months, CAPM R² ≥ 0.75 and beta 0.6–1.4 are U.S. equity funds; tracking error below 2% marks index-like funds.
- Alpha from the Carhart four-factor model; bootstrap with alpha removed and months drawn jointly for all funds, 500 runs.
- Forecasts formed each December from the past 36 months; target = next 12 months' alpha using the past betas; models trained only on earlier years, tested 2017–2025.

## Suggested commit plan

1. `mutual-fund-performance-skill-luck: add SEC fund list, Yahoo fund returns and French factors`
2. `mutual-fund-performance-skill-luck: add risk-adjusted performance measures`
3. `mutual-fund-performance-skill-luck: add Fama–French bootstrap of skill versus luck`
4. `mutual-fund-performance-skill-luck: add persistence, ridge and LightGBM alpha forecasts`
5. `mutual-fund-performance-skill-luck: add charts, dashboard and narrative`

## References

- U.S. Securities and Exchange Commission. Mutual fund and ETF ticker list (company_tickers_mf.json). https://www.sec.gov/files/company_tickers_mf.json
- French, K. R. Data library: Fama/French three factors and momentum factor. https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
- Yahoo Finance. Monthly fund prices. https://finance.yahoo.com/
- CFA Institute. CFA Program Level I curriculum, Portfolio Management: Portfolio Risk and Return; Basics of Portfolio Planning and Construction.
- Sharpe, W. F. (1966). Mutual fund performance. *Journal of Business*, 39(1), 119–138.
- Jensen, M. C. (1968). The performance of mutual funds in the period 1945–1964. *Journal of Finance*, 23(2), 389–416.
- Modigliani, F., & Modigliani, L. (1997). Risk-adjusted performance. *Journal of Portfolio Management*, 23(2), 45–54.
- Carhart, M. M. (1997). On persistence in mutual fund performance. *Journal of Finance*, 52(1), 57–82.
- Fama, E. F., & French, K. R. (2010). Luck versus skill in the cross-section of mutual fund returns. *Journal of Finance*, 65(5), 1915–1947. https://doi.org/10.1111/j.1540-6261.2010.01598.x
- Amihud, Y., & Goyenko, R. (2013). Mutual fund's R² as predictor of performance. *Review of Financial Studies*, 26(3), 667–694.
- Kaniel, R., Lin, Z., Pelger, M., & Van Nieuwerburgh, S. (2023). Machine-learning the skill of mutual fund managers. *Journal of Financial Economics*, 150(1), 94–138.
