# Cross-Currency Basis and the Cost of Dollar Funding for the Colombian Peso and Sterling: Covered-Interest-Parity Deviations from Peso Forwards and Sterling Futures, Banks' Foreign-Currency Funding, and Machine-Learning Drivers

Covered interest parity (CIP) says that borrowing dollars directly should cost the same as borrowing another currency and swapping it into dollars with a forward contract. Since 2008 it has not held: synthetic dollars obtained through FX forwards and swaps have usually cost more than cash dollars, and the gap (the cross-currency basis) widens precisely when dollar funding is scarce, as in March 2020. For a Colombian bank, the basis is the price of turning pesos into dollar liquidity and of hedging dollar debt; for a UK bank or corporate, it is the cost of hedging sterling assets funded in dollars.

This notebook measures the basis for the Colombian peso from the forward rates that residents actually agreed, as reported to Banco de la República, and for sterling from CME futures prices, relates it to Colombian banks' foreign-currency funding, and asks what drives it: global dollar stress, the dollar's strength, oil prices for Colombia, or local factors.

**What it does.**

1. It downloads the implied annual devaluation of peso–dollar forwards by maturity bucket agreed by residents (2011–2025), the IBR and policy rate (Banco de la República), U.S. Treasury bill yields, SONIA, the VIX, the broad dollar index and Brent (FRED), sterling spot and futures prices (Yahoo Finance), the peso's representative exchange rate (TRM) and the foreign-currency balance sheet of Colombian banks (Superintendencia Financiera).
2. It computes, month by month, the synthetic dollar rate implied by peso forwards and IBR at one, three and six months, and by sterling futures and SONIA at three months, and the basis against Treasury bills.
3. It describes the basis through calm periods and stress episodes, and its relation to banks' foreign-currency borrowing.
4. It forecasts next month's basis with a persistence benchmark, a linear model and LightGBM on global and local drivers, out of time from 2020, and explains the forecasts with tree SHAP values.

**Data.** Banco de la República (forward devaluation by maturity; IBR; policy rate), FRED (Treasury bills, SONIA, VIX, broad dollar index, Brent), Yahoo Finance (GBP/USD spot and futures), datos.gov.co (TRM; CUIF in foreign currency).

**Methods.** Covered-interest-parity arithmetic with rate-convention conversions, maturity-bucket matching, amount-weighted monthly aggregation, IMM-date futures maturities, linear regression and LightGBM with expanding-window out-of-time validation, tree SHAP.

**Key output.** Monthly peso and sterling bases by maturity; their behaviour in stress episodes; the link with banks' foreign-currency funding; and forecast accuracy and drivers.

---

## Why it matters

Peso forwards agreed by Colombian residents show that covered interest parity was badly violated while the market was thin (hundreds of basis points before 2017) but has held on average since volumes doubled: the three-month basis against Treasury bills has a median of 3 bp since 2017, turned negative in the 2023 carry boom and barely moved in March 2020. The sterling basis spiked in 2008 and March 2020 and went the other way in the 2022 gilt crisis. Banks' foreign-currency funding does not co-move with the basis; LightGBM forecasts the peso basis 20% better than persistence, driven by the peso, the dollar and oil rather than the VIX.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` in `.env`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| Peso forward implied devaluation by maturity, residents (Banco de la República) | https://www.banrep.gov.co/es/estadisticas |
| IBR and policy rate (Banco de la República statistics service) | https://suameca.banrep.gov.co/estadisticas-economicas/ |
| Treasury bills, SONIA, VIX, broad dollar index, Brent (FRED) | https://fred.stlouisfed.org/series/DTB3 |
| GBP/USD spot and futures (Yahoo Finance) | https://finance.yahoo.com/quote/6B=F/ |
| TRM and CUIF in foreign currency (datos.gov.co) | https://www.datos.gov.co/d/32sa-8pi3 |

## Outputs (`outputs/`)

- `01_cross_currency_basis.png`
- `banks_fx_funding.csv`
- `dashboard.html`
- `dashboard.png`
- `episodes.csv`
- `forecast_evaluation.csv`
- `fx_funding_correlations.csv`
- `peso_basis_monthly.csv`
- `peso_basis_summary.csv`
- `shap_shares.csv`
- `sterling_basis_monthly.csv`
- `sterling_basis_summary.csv`

## Key assumptions

- Forward records below USD 1 million or with implied devaluation outside −30% to +60% are dropped; monthly amount-weighted medians by bucket (1, 3 and 6 months matched to IBR and T-bill tenors).
- Rates converted to effective annual; T-bills stand for cash dollars and overnight SONIA for the three-month sterling rate; sterling futures mature on IMM dates, days within 20 days of expiry are dropped.
- Forecasts re-estimated monthly from 2020 on all earlier months; banks' foreign-currency share lagged two months.

## Suggested commit plan

1. `cross-currency-basis-cop-gbp: add peso forward, rate, sterling futures and banking data`
2. `cross-currency-basis-cop-gbp: add peso and sterling basis calculations`
3. `cross-currency-basis-cop-gbp: add stress episodes and banks' foreign-currency funding`
4. `cross-currency-basis-cop-gbp: add out-of-time basis forecasts with SHAP`
5. `cross-currency-basis-cop-gbp: add charts, dashboard and narrative`

## References

- Avdjiev, S., Du, W., Koch, C., & Shin, H. S. (2019). The dollar, bank leverage, and deviations from covered interest parity. *American Economic Review: Insights*, 1(2), 193–208. https://doi.org/10.1257/aeri.20180322
- Borio, C., McCauley, R. N., McGuire, P., & Sushko, V. (2016). Covered interest parity lost: Understanding the cross-currency basis. *BIS Quarterly Review*, September 2016, 45–64.
- Du, W., Tepper, A., & Verdelhan, A. (2018). Deviations from covered interest rate parity. *Journal of Finance*, 73(3), 915–957. https://doi.org/10.1111/jofi.12620
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. In *Advances in Neural Information Processing Systems 30* (pp. 3146–3154).
- Lundberg, S. M., Erion, G., Chen, H., DeGrave, A., Prutkin, J. M., Nair, B., Katz, R., Himmelfarb, J., Bansal, N., & Lee, S.-I. (2020). From local explanations to global understanding with explainable AI for trees. *Nature Machine Intelligence*, 2(1), 56–67. https://doi.org/10.1038/s42256-019-0138-9
- Banco de la República. (2026). *Montos pactados por plazo en el mercado forward peso dólar y devaluación implícita anualizada* and *Portal de estadísticas económicas* [Data]. https://www.banrep.gov.co/es/estadisticas
