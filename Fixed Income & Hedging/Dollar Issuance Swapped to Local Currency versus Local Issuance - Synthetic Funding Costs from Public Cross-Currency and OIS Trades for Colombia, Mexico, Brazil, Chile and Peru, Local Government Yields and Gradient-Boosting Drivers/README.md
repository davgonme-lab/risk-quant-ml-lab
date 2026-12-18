# Dollar Issuance Swapped to Local Currency versus Local Issuance: Synthetic Funding Costs from Public Cross-Currency and OIS Trades for Colombia, Mexico, Brazil, Chile and Peru, Local Government Yields and Gradient-Boosting Drivers

A Latin American company, bank or government that needs long-term funding in its own currency has two routes:

1. **Issue locally:** sell a bond in pesos (or reais, or soles) at the local yield.
2. **Issue in dollars and swap:** sell a dollar bond, where the investor base is deeper, and convert the dollar payments into local-currency payments with a **cross-currency swap** (CCS). The cost is then the local swap rate plus the cross-currency basis, plus the issuer's dollar credit spread.

Treasurers of multilateral banks, sovereigns and large corporates compare the two all the time. The comparison hinges on two market prices, rarely shown side by side because both trade over the counter:
- the **local swap spread**, the gap between government bond yields and swap rates in local currency;
- the **cross-currency basis** against SOFR, the extra cost of turning dollars into local currency for years.

Since 2023, every swap with a U.S. person, including cross-currency swaps in Latin American currencies, is published by the DTCC swap data repository. This notebook rebuilds both prices from a year of those public trade reports:

- **Local OIS curves:** fixed against the compounded overnight rate (Colombia's IBR, Mexico's TIIE de fondeo, Brazil's CDI, Chile's Cámara), and the SOFR OIS curve.
- **Floating-floating CCS** (local overnight index plus a spread against SOFR) for the Mexican, Colombian and Chilean pesos: the cross-currency basis.
- **Fixed-floating CCS** (a local fixed rate against SOFR) for the Peruvian sol, the Brazilian real and the Colombian peso: the **synthetic local fixed rate** a dollar issuer would pay, observed directly.
- **Local government yields:** Banco de la República's daily TES zero-coupon curve and the OECD's 10-year yields for Mexico and Chile.

With these it measures when swapped dollar issuance beats local issuance and by how much, and uses **gradient boosting with SHAP values** to explain what moves the advantage.

**Data.** DTCC public price dissemination (CFTC cumulative rates reports, every business day of the last year); Banco de la República (TES zero-coupon yields, policy rate); FRED (OECD long-term government yields, SOFR, VIX, broad dollar index, exchange rates for MXN and BRL).

**Methods.** Notional-weighted medians of trades by tenor, synthetic fixed rates from OIS plus basis, swap spreads, cross-sectional and weekly panel comparisons, LightGBM with SHAP values, one-week-ahead forecasts against a random walk.

**Key output.** Synthetic local fixed rates and local OIS rates by tenor; the cross-currency basis of each currency; the advantage of swapped dollar issuance over local issuance under equal credit spreads, and the break-even dollar spread; its drivers.

---

## Why it matters

A year of public DTCC trade reports (220,000 trades) rebuilds local OIS curves for Colombia, Mexico, Brazil and Chile, cross-currency basis curves against SOFR and Peru's fixed sol rates, and compares the synthetic local rate a dollar issuer gets by swapping with local government yields. The basis is +60 bp for the Colombian peso, +17 bp for the Mexican peso and −40 to −65 bp for the Chilean peso, where pension-fund hedging makes swapping into pesos cheap. With equal credit spreads, swapped dollar issuance beat local issuance all year: by 1.4–1.6 points at 5 and 10 years in Colombia, where TES trade 2 points above IBR swaps, 0.8 points in Mexico and 0.6 points in Chile. The currency explains most of the basis; its weekly changes are not predictable.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 15 minutes on the first run (a year of daily DTCC files); a few minutes afterwards).

## Data sources

| Data | Source |
|---|---|
| DTCC public price dissemination: CFTC cumulative rates reports | https://pddata.dtcc.com/ |
| Banco de la República: TES zero-coupon yields | https://www.banrep.gov.co/es/estadisticas |
| FRED: OECD long-term government yields, SOFR, VIX, dollar index, exchange rates | https://fred.stlouisfed.org/ |

## Outputs (`outputs/`)

- `01_swapped_vs_local_issuance.png`
- `basis_forecast.csv`
- `basis_summary.csv`
- `brazil_peru_ccs_fixed.csv`
- `curves_last_four_weeks.csv`
- `dashboard.html`
- `dashboard.png`
- `swapped_issuance_advantage.csv`
- `swapped_vs_local_panel.csv`
- `trade_counts.csv`
- `weekly_rates_by_tenor.csv`

## Key assumptions

- New spot-starting trades executed within a week of their report; per currency, product, standard tenor and week the notional-weighted median (notionals winsorised at the 95th percentile).
- Synthetic local fixed rate = local OIS + floating-floating basis against SOFR; advantage of swapped issuance = government yield − synthetic rate, assuming equal credit spreads and no swap costs.
- Colombia weekly with TES zero-coupon yields at 5 and 10 years (sparse basis weeks carried forward); Mexico and Chile monthly with OECD 10-year yields.

## Suggested commit plan

1. `swapped-vs-local-issuance: add DTCC local OIS and cross-currency swap trades`
2. `swapped-vs-local-issuance: add OIS, basis and synthetic local curves`
3. `swapped-vs-local-issuance: add comparison with TES and OECD government yields`
4. `swapped-vs-local-issuance: add LightGBM and SHAP drivers of the basis and forecasts`
5. `swapped-vs-local-issuance: add charts, dashboard and narrative`

## References

- Banco de la República. *Curva cero cupón de TES*, statistics service. https://www.banrep.gov.co/es/estadisticas
- Borio, C., McCauley, R. N., McGuire, P., & Sushko, V. (2016). Covered interest parity lost: Understanding the cross-currency basis. *BIS Quarterly Review*, September 2016, 45–64.
- Du, W., & Schreger, J. (2016). Local currency sovereign risk. *Journal of Finance*, 71(3), 1027–1070.
- DTCC Data Repository. *Public price dissemination: CFTC cumulative rates reports*. https://pddata.dtcc.com/
- Hale, G., Jones, P., & Spiegel, M. M. (2020). Home currency issuance in international bond markets. *Journal of International Economics*, 122, 103256.
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems*, 30.
- McBrady, M. R., & Schill, M. J. (2007). Foreign currency-denominated borrowing in the absence of operating incentives. *Journal of Financial Economics*, 86(1), 145–177.
- OECD. *Long-term interest rates*, via FRED. https://fred.stlouisfed.org/
