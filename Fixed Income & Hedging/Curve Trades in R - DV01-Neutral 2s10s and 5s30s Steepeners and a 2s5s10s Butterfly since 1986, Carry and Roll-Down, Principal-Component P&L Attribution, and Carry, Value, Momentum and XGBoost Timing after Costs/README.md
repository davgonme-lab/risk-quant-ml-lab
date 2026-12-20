# Curve Trades in R: DV01-Neutral 2s10s and 5s30s Steepeners and a 2s5s10s Butterfly since 1986, Carry and Roll-Down, Principal-Component P&L Attribution, and Carry, Value, Momentum and XGBoost Timing after Costs

A **curve trade** takes a view on the shape of the yield curve, not its level. A **steepener** buys a short maturity and sells a long one in equal DV01, so it makes money when the spread between them widens whatever the overall level of rates does; a **butterfly** buys the middle of the curve against the two wings and bets on its curvature. The DV01-neutral construction that hides risk in a hedged book is, for a curve trader, the point: it isolates the slope or the curvature.

This notebook builds three such trades from par Treasury bonds priced on the Federal Reserve's daily curve and holds them one month at a time since 1986:

1. a **2s10s steepener** (long 2-year, short 10-year), a **5s30s steepener** (long 5-year, short 30-year) and a **2s5s10s butterfly** (long 5-year, short 2- and 10-year in equal halves of DV01);
2. their **exact monthly excess returns** over the 3-month bill rate, split into **carry and roll-down** (the return if the curve does not move) and the effect of curve moves, then attributed to **level, slope and curvature**;
3. four ways to time them: **carry**, **value** (the spread far from its three-year average reverts), **momentum** and an **XGBoost** forecast of next month's return, each after transaction costs, against always holding the trade.

The notebook is written in **R** (data.table, httr2, ggplot2 and xgboost).

**Data.** Federal Reserve Board: the Gürkaynak–Sack–Wright Treasury yield curve (daily Svensson parameters); FRED: 3-month Treasury bill rate (TB3MS) and effective federal funds rate (DFF).

**Methods.** Svensson zero curve; par-bond pricing, bump-and-reprice DV01s; monthly holding-period excess returns with roll-down; static-curve carry; principal component analysis of monthly yield changes; signal rules with proportional transaction costs; XGBoost regression with yearly expanding-window training and SHAP values; Sharpe ratios, drawdowns, hit rates and Newey–West t-statistics.

**Key output.** Monthly excess returns of the three trades and their carry, curve and residual components; principal-component attribution; correlation of trades with the level of rates; performance of each signal after costs by trade and sub-period; XGBoost SHAP values.

---

## Why it matters

DV01-neutral curve trades isolate the slope or curvature of the Treasury curve. Held a month at a time since 1985 and financed at the bill rate, a 5s30s steepener earned 17 bp of DV01 a year (Sharpe 0.32), mostly carry and roll-down, a 2s10s steepener 12 bp and a 2s5s10s butterfly almost nothing. Fading slopes that are far from their three-year average loses money, because slopes trend with the Fed cycle, while momentum helps the 2s10s trade. An XGBoost timing model ranks first on a three-trade portfolio but is right only 51–52% of the time and is largely a smoothed momentum rule, and only the passive 5s30s premium passes a conventional significance test.

## How to run

1. Install R 4.3 or later once, then, from an R console, the packages and the Jupyter kernel: `install.packages(c("data.table", "ggplot2", "httr2", "jsonlite", "xgboost", "patchwork", "scales", "IRkernel"))` and `IRkernel::installspec()`.
2. `.env` at the repository root needs `FRED_API_KEY`.
3. Open the notebook in Jupyter, choose the **R** kernel, **Run All** (about 3 minutes).

## Data sources

| Data | Source |
|---|---|
| Federal Reserve Board: Gürkaynak–Sack–Wright Treasury yield curve (Svensson parameters, daily) | https://www.federalreserve.gov/data/nominal-yield-curve.htm |
| FRED: 3-month Treasury bill rate (TB3MS) | https://fred.stlouisfed.org/series/TB3MS |
| FRED: effective federal funds rate (DFF) | https://fred.stlouisfed.org/series/DFF |

## Outputs (`outputs/`)

- `01_curve_trades.png`
- `dashboard.png`
- `monthly_trade_returns.csv`
- `pnl_attribution.csv`
- `portfolio_performance.csv`
- `principal_components.csv`
- `signal_performance_1990.csv`
- `signal_performance_2000.csv`
- `trade_summary.csv`
- `xgboost_shap.csv`

## Key assumptions

- New par bonds at 2, 5, 10 and 30 years bought at each month-end on the Svensson curve and revalued at the next month-end with maturities rolled down; coupons received count as cash; financing at the month's average 3-month bill rate; legs sized to 10,000 dollars of DV01 per unit weight (2s10s and 5s30s: +1/−1; butterfly: −½/+1/−½).
- Carry and roll-down = the same holding-period return with the start-of-month curve unchanged; attribution to the first three principal components of monthly changes in 2-, 5-, 10- and 30-year zero yields (whole sample).
- Signals at each month-end: sign of carry, value z-score of the trade's yield combination over 36 months (threshold 0.5), three-month momentum, their combination, and a pooled XGBoost regression of next-month return retrained each January from 2000; costs of 0.25 bp of DV01 per leg traded; Newey–West t-statistics with 6 lags.

## Suggested commit plan

1. `treasury-curve-trades: add Treasury curve, bill rate and month-end curves`
2. `treasury-curve-trades: add par-bond holding-period returns, carry and roll-down`
3. `treasury-curve-trades: add principal-component P&L attribution`
4. `treasury-curve-trades: add carry, value, momentum and XGBoost signals after costs`
5. `treasury-curve-trades: add charts, dashboard and narrative`

## References

- Board of Governors of the Federal Reserve System. *The U.S. Treasury yield curve: 1961 to the present* (feds200628.csv: Svensson parameters, daily).
- Federal Reserve Bank of St. Louis. *FRED: 3-month Treasury bill secondary market rate (TB3MS), effective federal funds rate (DFF).*
- Gürkaynak, R. S., B. Sack, and J. H. Wright (2007). The U.S. Treasury yield curve: 1961 to the present. *Journal of Monetary Economics*, 54(8), 2291–2304.
- Litterman, R., and J. Scheinkman (1991). Common factors affecting bond returns. *Journal of Fixed Income*, 1(1), 54–61.
- Tuckman, B., and A. Serrat (2022). *Fixed Income Securities: Tools for Today's Markets*, 4th edition. Wiley.
- Ilmanen, A. (1995). Time-varying expected returns in international bond markets. *Journal of Finance*, 50(2), 481–506.
- Cochrane, J. H., and M. Piazzesi (2005). Bond risk premia. *American Economic Review*, 95(1), 138–160.
- Koijen, R. S. J., T. J. Moskowitz, L. H. Pedersen, and E. B. Vrugt (2018). Carry. *Journal of Financial Economics*, 127(2), 197–225.
- Asness, C. S., T. J. Moskowitz, and L. H. Pedersen (2013). Value and momentum everywhere. *Journal of Finance*, 68(3), 929–985.
- Fama, E. F., and R. R. Bliss (1987). The information in long-maturity forward rates. *American Economic Review*, 77(4), 680–692.
- Bieri, D. S., and L. P. Chincarini (2005). Riding the yield curve: A variety of strategies. *Journal of Fixed Income*, 15(2), 6–35.
- Newey, W. K., and K. D. West (1987). A simple, positive semi-definite, heteroskedasticity and autocorrelation consistent covariance matrix. *Econometrica*, 55(3), 703–708.
- Chen, T., and C. Guestrin (2016). XGBoost: A scalable tree boosting system. *Proceedings of the 22nd ACM SIGKDD Conference*, 785–794.
