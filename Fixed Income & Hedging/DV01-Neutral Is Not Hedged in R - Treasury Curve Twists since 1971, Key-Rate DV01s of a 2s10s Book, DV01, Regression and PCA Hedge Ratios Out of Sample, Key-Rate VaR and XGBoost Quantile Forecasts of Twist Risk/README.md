# DV01-Neutral Is Not Hedged in R: Treasury Curve Twists since 1971, Key-Rate DV01s of a 2s10s Book, DV01, Regression and PCA Hedge Ratios Out of Sample, Key-Rate VaR and XGBoost Quantile Forecasts of Twist Risk

A bank holds a long 10-year Treasury position and hedges it by selling 2-year Treasuries in the amount that makes the two **DV01s** (dollar value of a basis point) equal and opposite. The book's net DV01 is zero, so a **parallel** move of the yield curve leaves it unchanged. But the curve rarely moves in parallel: if the 2-year yield falls 30 bp while the 10-year yield rises 40 bp, a book with key-rate DV01s of +4,000 and −4,000 dollars per basis point loses about 280,000 dollars. A zero net DV01 hides two offsetting exposures at different maturities.

This notebook measures that hidden risk with 55 years of daily Treasury curves:

1. the **key-rate DV01s** of the book, and the post-style scenarios (parallel shift, twist) repriced exactly and with the first-order key-rate formula;
2. the **history of curve twists** since 1971: daily and monthly P&L of the DV01-neutral book, how often a month costs more than the 280,000-dollar example, the worst episodes, and the share of curve moves that are not parallel (**principal components**);
3. **hedge ratios compared out of sample**: matching DV01s, a minimum-variance regression hedge, a hedge that neutralises the first principal component (level), and a two-instrument hedge (2-year and 5-year) that neutralises level and slope;
4. **value at risk** of the book from parallel shifts only, from full key-rate historical simulation and from one, two and three principal components;
5. **XGBoost quantile forecasts** of next-month steepening (the book's loss) at 95% and 99%, against historical-quantile and EWMA benchmarks, with exception tests and SHAP attributions.

The notebook is written in **R** (data.table, httr2, ggplot2 and xgboost).

**Data.** Federal Reserve Board: the Gürkaynak–Sack–Wright Treasury yield curve (Svensson parameters and zero-coupon yields, daily since 1961); FRED: effective federal funds rate.

**Methods.** Svensson zero curve; par-bond pricing and bump-and-reprice DV01s; key-rate (tent) shifts; first-order key-rate P&L; principal component analysis of yield changes; minimum-variance and factor-neutral hedge ratios estimated on rolling two-year windows; historical-simulation and factor VaR and expected shortfall; Kupiec and Christoffersen tests; XGBoost quantile regression with yearly expanding-window training and SHAP values; pinball loss.

**Key output.** Key-rate DV01 profile and scenario P&L; monthly loss distribution and frequency of twist losses by decade; principal-component shares; hedge effectiveness and tail losses by hedge method; VaR by method; quantile-forecast coverage and losses.

---

## Why it matters

A 2s10s book with zero net DV01 looks hedged but carries about 3,800 dollars per bp of opposite exposures at 2 and 10 years. On 55 years of daily Treasury curves it lost more than 280,000 dollars in 0.6% of months, and 855,000 in April 1980; a DV01-matched hedge of a 10-year long had a worse worst month than no hedge at all. Adding a 5-year bond to neutralise level and slope removes 77% of the variance against 48% for DV01 matching, two principal components capture 97% of key-rate VaR, and XGBoost quantile forecasts of steepening do not beat a simple historical quantile.

## How to run

1. Install R 4.3 or later once, then, from an R console, the packages and the Jupyter kernel: `install.packages(c("data.table", "ggplot2", "httr2", "jsonlite", "xgboost", "patchwork", "scales", "zoo", "IRkernel"))` and `IRkernel::installspec()`.
2. `.env` at the repository root needs `FRED_API_KEY`.
3. Open the notebook in Jupyter, choose the **R** kernel, **Run All** (about 5 minutes).

## Data sources

| Data | Source |
|---|---|
| Federal Reserve Board: Gürkaynak–Sack–Wright Treasury yield curve (Svensson parameters and zero yields, daily) | https://www.federalreserve.gov/data/nominal-yield-curve.htm |
| FRED: effective federal funds rate (DFF) | https://fred.stlouisfed.org/series/DFF |

## Outputs (`outputs/`)

- `01_dv01_neutral_curve_risk.png`
- `dashboard.png`
- `hedge_effectiveness_by_decade.csv`
- `hedge_ratio_comparison.csv`
- `key_rate_dv01s.csv`
- `monthly_book_pnl.csv`
- `principal_components.csv`
- `quantile_forecast_evaluation.csv`
- `scenarios.csv`
- `twist_losses_by_decade.csv`
- `var_by_method.csv`
- `xgboost_shap.csv`

## Key assumptions

- Long 10-year and short 2-year par bonds with semiannual coupons rebuilt daily from the Svensson curve, each leg sized to a DV01 of 4,000 dollars; key-rate DV01s by tent shifts at 1, 2, 3, 5, 7 and 10 years; P&L from price changes only (no carry, financing or costs).
- Hedge ratios (DV01, regression beta, PCA level, level and slope with 2- and 5-year bonds) estimated on 504 trading days of zero-yield changes and applied to the next month from 1974; historical-simulation and principal-component VaR of today's key-rate DV01s.
- XGBoost quantile models (95% and 99%) of the next 21-day 2s10s change retrained each January from 1990 on curve, volatility and federal funds features; benchmarks: five-year historical quantile and EWMA (0.97) normal; Kupiec, Christoffersen and pinball loss.

## Suggested commit plan

1. `dv01-neutral-curve-risk: add Gurkaynak-Sack-Wright curve and Svensson pricing`
2. `dv01-neutral-curve-risk: add key-rate DV01s and twist scenarios`
3. `dv01-neutral-curve-risk: add twist history, principal components and hedge ratios`
4. `dv01-neutral-curve-risk: add key-rate and factor VaR`
5. `dv01-neutral-curve-risk: add XGBoost quantile forecasts, charts and narrative`

## References

- Board of Governors of the Federal Reserve System. *The U.S. Treasury yield curve: 1961 to the present* (feds200628.csv: Svensson parameters and zero-coupon yields, daily).
- Federal Reserve Bank of St. Louis. *FRED: effective federal funds rate (DFF).*
- Gürkaynak, R. S., B. Sack, and J. H. Wright (2007). The U.S. Treasury yield curve: 1961 to the present. *Journal of Monetary Economics*, 54(8), 2291–2304.
- Svensson, L. E. O. (1994). Estimating and interpreting forward interest rates: Sweden 1992–1994. NBER Working Paper 4871.
- Nelson, C. R., and A. F. Siegel (1987). Parsimonious modeling of yield curves. *Journal of Business*, 60(4), 473–489.
- Ho, T. S. Y. (1992). Key rate durations: Measures of interest rate risks. *Journal of Fixed Income*, 2(2), 29–44.
- Litterman, R., and J. Scheinkman (1991). Common factors affecting bond returns. *Journal of Fixed Income*, 1(1), 54–61.
- Tuckman, B., and A. Serrat (2022). *Fixed Income Securities: Tools for Today's Markets*, 4th edition. Wiley.
- Kupiec, P. H. (1995). Techniques for verifying the accuracy of risk measurement models. *Journal of Derivatives*, 3(2), 73–84.
- Christoffersen, P. F. (1998). Evaluating interval forecasts. *International Economic Review*, 39(4), 841–862.
- Koenker, R., and G. Bassett (1978). Regression quantiles. *Econometrica*, 46(1), 33–50.
- Chen, T., and C. Guestrin (2016). XGBoost: A scalable tree boosting system. *Proceedings of the 22nd ACM SIGKDD Conference*, 785–794.
- Lundberg, S. M., and S.-I. Lee (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems*, 30.
- Basel Committee on Banking Supervision (2016). *Interest rate risk in the banking book.* Bank for International Settlements.
