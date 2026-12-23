# Country Risk in Latin America - EMBIG Spreads for Seven Countries since 2000, Global versus Local Drivers, Fundamental Fair Values, Implied Default Probabilities, Stress Tests, and LightGBM and LSTM Forecasts

**Country risk** is the extra return investors demand to lend to a country rather than to the U.S. Treasury. The standard market measure is the **EMBIG spread**: J.P. Morgan's Emerging Markets Bond Index Global stripped spread over Treasuries, for each country's dollar-denominated sovereign bonds. It feeds the cost of capital of every company in the country, the price of its banks' foreign funding, and the PD of its sovereign exposures.

**What it does.**
1. Collects the daily EMBIG spreads that Peru's central bank (BCRP) republishes for **Argentina, Brazil, Colombia, Ecuador, Mexico and Peru since 2000**, plus **Chile** and the EM aggregate monthly since 2017.
2. Describes levels, crises and defaults (2008, the 2015–16 commodity slump, the 2020 defaults of Argentina and Ecuador, the 2022 rate shock). It turns spreads into **default probabilities** and into the country risk premium used in valuations.
3. Separates **global from local** drivers:
   - a principal-components analysis of the spreads;
   - country regressions on the VIX, Treasury yields, the dollar and each country's main commodity.
4. Estimates a **fair spread** from IMF fundamentals (debt, deficit, current account, inflation, growth) and the global factors, by panel OLS and LightGBM. It then tests whether the gap to fair value predicts the next six months.
5. Forecasts next month's spread change, against a random walk:
   - panel ridge regression, **LightGBM** and an **LSTM**;
   - classifiers of a **spread blow-out**.
6. Runs a **global stress scenario** and reports stressed spreads and PDs by country.

**Data.**
- BCRP statistics API (EMBIG spreads);
- IMF World Economic Outlook (DataMapper API);
- FRED (VIX, Treasury yields, the broad dollar index, oil, copper and soybeans).

*Related projects in this repository:*
- *Cost of Capital in Latin America* uses country risk premiums in WACC.
- *Early Warning of Sovereign Defaults since 1975* is global and annual.
- *Sovereign Credit Outlooks with an Open LLM* reads the news.

This notebook models the market spread itself, monthly, for Latin America.

---

## Why it matters

Country risk sets the cost of capital, the price of foreign funding and the PD of sovereign exposures across Latin America. This notebook uses the EMBIG spreads republished by Peru's central bank for Argentina, Brazil, Chile, Colombia, Ecuador, Mexico and Peru. It converts spreads into implied default probabilities and equity country risk premiums. One global factor explains 74% of monthly spread changes, and global variables alone explain 50–60% for the larger countries. IMF fundamentals add little beyond each country's own average level, and neither a fair-value gap, LightGBM nor an LSTM beats a random walk for next month or anticipates blow-outs. A global risk-off scenario adds 45–320 bp depending on the country.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| Banco Central de Reserva del Perú: EMBIG spreads (statistics API) | https://estadisticas.bcrp.gob.pe/ |
| IMF World Economic Outlook (DataMapper API): public debt, fiscal balance, current account, inflation, growth | https://www.imf.org/external/datamapper/ |
| FRED: VIX, 10-year Treasury yield, broad dollar index, WTI oil, copper and soybean prices | https://fred.stlouisfed.org/ |

## Outputs (`outputs/`)

- `01_country_risk_latam.png`
- `blowout_classification.csv`
- `dashboard.html`
- `dashboard.png`
- `embig_monthly_panel.csv`
- `fair_value_coefficients.csv`
- `fair_value_out_of_sample.csv`
- `fair_value_today.csv`
- `forecast_scores.csv`
- `forecast_scores_by_country.csv`
- `global_factor_regressions.csv`
- `pca_variance.csv`
- `spread_levels_and_implied_pd.csv`
- `stress_scenario.csv`

## Key assumptions

- Daily spreads averaged by month; Chile and the EM aggregate monthly from 2017.
- IMF fundamentals of the previous year used for every month (today's vintage).
- Implied default probability with a constant hazard and 30% recovery; equity country risk premium = 1.5 × spread.
- Forecasts and fair values walk forward by year from 2014, pooled across countries; the LSTM reads 12 months of features.
- Stress responses from three-month regressions on global factors since 2006, capped at each country's worst three-month rise.

## Suggested commit plan

1. `latam-country-risk: add EMBIG spreads from the BCRP, IMF fundamentals and global factors`
2. `latam-country-risk: add levels, implied default probabilities and the global-versus-local analysis`
3. `latam-country-risk: add fundamental fair values and their out-of-sample test`
4. `latam-country-risk: add monthly forecasts, blow-out classification and the stress scenario`
5. `latam-country-risk: add charts, dashboard and narrative`

## References

- Longstaff, F. A., Pan, J., Pedersen, L. H., and Singleton, K. J. (2011). "How Sovereign Is Sovereign Credit Risk?" *American Economic Journal: Macroeconomics*, 3(2), 75–103.
- González-Rozada, M., and Levy Yeyati, E. (2008). "Global Factors and Emerging Market Spreads." *Economic Journal*, 118(533), 1917–1936.
- Edwards, S. (1984). "LDC Foreign Borrowing and Default Risk: An Empirical Investigation, 1976–80." *American Economic Review*, 74(4), 726–734.
- Hilscher, J., and Nosbusch, Y. (2010). "Determinants of Sovereign Risk: Macroeconomic Fundamentals and the Pricing of Sovereign Debt." *Review of Finance*, 14(2), 235–262.
- Reinhart, C. M., and Rogoff, K. S. (2009). *This Time Is Different: Eight Centuries of Financial Folly*. Princeton University Press.
- Damodaran, A. (2025). "Country Risk: Determinants, Measures and Implications." NYU Stern working paper (annual update).
- Duffie, D., and Singleton, K. J. (1999). "Modeling Term Structures of Defaultable Bonds." *Review of Financial Studies*, 12(4), 687–720.
- Hochreiter, S., and Schmidhuber, J. (1997). "Long Short-Term Memory." *Neural Computation*, 9(8), 1735–1780.
- Banco Central de Reserva del Perú. Estadísticas: indicadores de riesgo para países emergentes (EMBIG), API de series. https://estadisticas.bcrp.gob.pe/
- International Monetary Fund. World Economic Outlook database, DataMapper API. https://www.imf.org/external/datamapper/
