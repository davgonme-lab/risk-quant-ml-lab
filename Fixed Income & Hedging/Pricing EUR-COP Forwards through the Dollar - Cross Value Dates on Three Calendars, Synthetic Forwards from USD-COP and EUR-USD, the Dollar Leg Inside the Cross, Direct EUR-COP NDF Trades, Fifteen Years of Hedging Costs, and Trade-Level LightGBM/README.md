# Pricing EUR/COP Forwards through the Dollar: Cross Value Dates on Three Calendars, Synthetic Forwards from USD/COP and EUR/USD, the Dollar Leg Inside the Cross, Direct EUR/COP NDF Trades, Fifteen Years of Hedging Costs, and Trade-Level LightGBM

A Colombian company that imports machinery from Germany owes euros, not dollars. Almost nobody trades euros against pesos directly: the peso trades against the dollar, and the euro trades against the dollar, so a EUR/COP price is a **cross** built from two dollar prices. The dollar is inside every euro–peso trade even though neither side wants dollars. In theory its interest rate drops out of the forward price; in practice the cross carries two value-date calendars plus the dollar's, two bid–ask spreads and two cross-currency bases. Since 2024 a small offshore market in **direct EUR/COP non-deliverable forwards** also exists, which lets us see what the market charges against what the two dollar legs imply.

**What it does.**
1. Builds TARGET2, Colombian and Federal Reserve calendars and shows how the dollar's holidays move EUR/COP value dates.
2. Prices a EUR/COP forward ladder from the TRM, EUR/USD, the IBR and the euro area AAA government curve, with forward points and the implied devaluation of the peso against the euro in three conventions, and decomposes it into the USD/COP leg and the EUR/USD leg.
3. Reconstructs fifteen years of **synthetic EUR/COP devaluation** from Colombian residents' USD/COP forwards and euro–dollar parity, including the years of negative euro rates.
4. Compares, day by day over the last six months, the forward premium of **direct EUR/COP NDFs** with the synthetic premium of USD/COP NDFs plus EUR/USD forwards, all from DTCC public trade reports, and measures the cost of the dollar leg: extra basis and extra bid–ask.
5. Trains a trade-level **LightGBM** model to explain which direct EUR/COP trades price away from the synthetic fair value.

**Data.** datos.gov.co (TRM); FRED (EUR/USD noon rate, Treasury bills); Banco de la República (IBR; resident USD/COP forwards); European Central Bank (euro area AAA government spot curve, €STR); New York Fed (SOFR); DTCC public price dissemination (EUR/COP and USD/COP NDFs, deliverable EUR/USD forwards).

**Methods.** Rule-based calendars and cross value-date rules, covered interest parity for crosses, devaluation conventions, robust (Huber) forward-curve slopes, spread proxies from robust residual dispersion, LightGBM with grouped time-block cross-validation, SHAP.

**Key output.** A EUR/COP forward engine with its dollar decomposition; fifteen years of synthetic EUR/COP devaluation; the direct–synthetic gap and the cost of hedging euros through the dollar.

---

## Why it matters

Euros and pesos rarely trade directly: a EUR/COP forward is a cross of two dollar prices. The dollar's interest rate cancels from the price, but the dollar still adds a third holiday calendar, a second basis and a second bid–ask. The notebook prices the cross and its dollar decomposition, rebuilds fifteen years of synthetic EUR/COP devaluation (hedging euros cost Colombians 2–3 points a year more than hedging dollars whenever dollar rates exceeded euro rates), and compares direct EUR/COP NDFs with the two dollar legs: both routes sit about 60 bp above parity, and individual direct trades price within 23–35 bp of the synthetic value.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env`; the other sources need no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 15 minutes the first time (DTCC download), under a minute afterwards).

## Data sources

| Data | Source |
|---|---|
| datos.gov.co: TRM | https://www.datos.gov.co/ |
| Banco de la República: IBR and resident forward trades | https://www.banrep.gov.co/ |
| European Central Bank: euro area yield curve and €STR | https://data.ecb.europa.eu/ |
| FRED: EUR/USD, Treasury bills, ECB deposit rate | https://fred.stlouisfed.org/ |
| New York Fed: SOFR | https://markets.newyorkfed.org/ |
| DTCC public price dissemination (CFTC FX) | https://pddata.dtcc.com/ |

## Outputs (`outputs/`)

- `01_eurcop_forwards.png`
- `cost_of_the_dollar_leg.csv`
- `dashboard.html`
- `dashboard.png`
- `direct_vs_synthetic_premium_daily.csv`
- `direct_vs_synthetic_summary.csv`
- `eurcop_forward_ladder_today.csv`
- `synthetic_eurcop_devaluation_by_year.csv`
- `trade_gap_by_maturity.csv`
- `trade_level_model.csv`
- `usd_holidays_moving_eurcop_spot.csv`

## Key assumptions

- Cross spot date two business days after the trade on the Colombian, TARGET2 and Federal Reserve calendars; modified following.
- Euro rates from the ECB AAA government spot curve (continuous, converted to simple actual/360) and €STR; before October 2019 the ECB deposit rate minus 8.5 bp.
- Synthetic history: residents' USD/COP devaluation (effective annual, 61–90-day bucket) plus euro–dollar parity, added in continuous terms.
- Daily forward premiums from robust slopes of log forwards between 20 and 200 days; direct EUR/COP days need at least five trades over 60 days of maturities; trade-level model validated by holding out whole weeks.

## Suggested commit plan

1. `eurcop-forwards-through-the-dollar: add TARGET2, Colombian and U.S. calendars and cross value dates`
2. `eurcop-forwards-through-the-dollar: add EUR/COP ladder with its dollar decomposition`
3. `eurcop-forwards-through-the-dollar: add synthetic EUR/COP devaluation since 2011`
4. `eurcop-forwards-through-the-dollar: compare direct EUR/COP NDFs with the two dollar legs`
5. `eurcop-forwards-through-the-dollar: add trade-level LightGBM, charts and narrative`

## References

**Finance and regulation**

- Akram, Q. F., Rime, D., & Sarno, L. (2008). Arbitrage in the foreign exchange market: Turning on the microscope. *Journal of International Economics, 76*(2), 237–253. https://doi.org/10.1016/j.jinteco.2008.07.004
- Du, W., Tepper, A., & Verdelhan, A. (2018). Deviations from covered interest rate parity. *The Journal of Finance, 73*(3), 915–957. https://doi.org/10.1111/jofi.12620
- European Central Bank. (2026). *Euro area yield curves* and *Euro short-term rate (€STR)* [Data sets]. https://data.ecb.europa.eu
- Krugman, P. (1980). Vehicle currencies and the structure of international exchange. *Journal of Money, Credit and Banking, 12*(3), 513–526. https://doi.org/10.2307/1991725
- Rime, D., Schrimpf, A., & Syrstad, O. (2022). Covered interest parity arbitrage. *The Review of Financial Studies, 35*(11), 5185–5227. https://doi.org/10.1093/rfs/hhac026
- Svensson, L. E. O. (1994). *Estimating and interpreting forward interest rates: Sweden 1992–1994* (NBER Working Paper No. 4871). National Bureau of Economic Research. https://doi.org/10.3386/w4871

**Machine learning and deep learning**

- Huber, P. J. (1964). Robust estimation of a location parameter. *The Annals of Mathematical Statistics, 35*(1), 73–101. https://doi.org/10.1214/aoms/1177703732
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*, 3146–3154.
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems, 30*, 4765–4774.
