# Monetary Policy Rules in Latin America: Taylor Rules for Colombia, Mexico, Brazil, Chile and Peru, Estimated Inflation Responses and Neutral Rates, and Machine-Learning Predictions of Central-Bank Rate Decisions

Central banks set a short-term policy rate to keep inflation near target. The CFA curriculum's monetary-policy reading describes policy as **expansionary** or **contractionary** relative to a **neutral rate**, the rate that neither stimulates nor restrains the economy. The **Taylor rule** (Taylor, 1993) turns this into a formula:

$$i_t = r^* + \pi_t + 0.5\,(\pi_t - \pi^*) + 0.5\,\text{gap}_t$$

The rate rises more than one-for-one with inflation (the Taylor principle) and responds to the output gap.

This notebook applies it to the five large inflation-targeting economies of Latin America:

1. **Data:**
   - **Policy rates:** Banco de la República (Colombia), Banco Central de Reserva del Perú (Peru), and OECD central-bank and overnight rates via FRED (Mexico, Brazil, Chile).
   - **Inflation:** Colombia's is derived from the UVR, which is indexed to the CPI; Peru's is the Lima CPI from its central bank; the others' CPI comes from FRED.
   - **Activity:** real GDP from FRED or the World Bank.
2. **The classic Taylor rule** with each country's inflation target: when was policy looser or tighter than the rule?
3. **Estimated rules with interest-rate smoothing:** how strongly does each central bank respond to inflation and activity, and what neutral rate do the estimates imply?
4. **Predicting decisions:** next month's move (cut, hold or hike), trained on 2000–2015 and tested from 2016, comparing "repeat the last decision", multinomial logistic regression and LightGBM.

**Data.** Banco de la República (SDMX web service: policy rate, UVR, TRM); Banco Central de Reserva del Perú (statistics API: reference rate, Lima CPI, exchange rate); FRED (OECD policy and overnight rates, CPI, exchange rates; IMF quarterly real GDP; federal funds rate); World Bank (annual real GDP).

**Methods.** Taylor rule, Hodrick–Prescott output gaps (one-sided), non-linear least squares for smoothed rules, multinomial logistic regression, LightGBM, out-of-time classification (accuracy, macro-F1).

**Key output.** Taylor-rule gaps by country and period, estimated inflation responses and neutral rates, and how predictable policy decisions are.

---

## Why it matters

For Colombia, Mexico, Brazil, Chile and Peru since 2000, the classic Taylor rule says policy was tighter than prescribed in 2000–07, while the new targeting regimes built credibility, and mostly looser after 2008. Brazil's gap reached −9 points in 2020–21 and Peru's −4 points in 2008–09. Estimated smoothed rules show every central bank raising rates more than one-for-one with inflation (β 1.3–2.5) and moving gradually (ρ 0.91–0.98); Banco de la República adjusts fastest. Next month's decision is 75% predictable by repeating the last one. Multinomial logistic regression and LightGBM get 15–16% of turning points right and beat repetition for Colombia.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 3 minutes).

## Data sources

| Data | Source |
|---|---|
| Banco de la República: SDMX web service (policy rate, UVR, TRM) | https://totoro.banrep.gov.co/estadisticas-economicas/ |
| Banco Central de Reserva del Perú: statistics API (reference rate, Lima CPI, exchange rate) | https://estadisticas.bcrp.gob.pe/estadisticas/series/ |
| FRED: OECD rates, CPI and exchange rates, IMF real GDP, federal funds | https://fred.stlouisfed.org/ |
| World Bank: real GDP | https://datahelpdesk.worldbank.org/knowledgebase/articles/889392 |

## Outputs (`outputs/`)

- `01_taylor_rules.png`
- `dashboard.html`
- `dashboard.png`
- `decision_forecast_test.csv`
- `estimated_rules.csv`
- `taylor_gaps_by_period.csv`
- `taylor_gaps_estimated_neutral_rate.csv`
- `taylor_panel_monthly.csv`

## Key assumptions

- Colombian inflation derived from the UVR, which is indexed to the previous month's CPI change; Peru's rates, CPI and exchange rate from its central bank; overnight interbank rates stand in for policy rates in Mexico, Brazil and Chile.
- One-sided Hodrick–Prescott output gaps, lagged to when GDP is published; quarterly for Mexico and Brazil, annual for Colombia, Chile and Peru.
- Classic rule with r* = average real policy rate since 2000; decisions are moves above 10 bp; models trained on 2000–2015 and tested from 2016.

## Suggested commit plan

1. `taylor-rules-latin-america: add policy rates, inflation, activity and exchange rates for five countries`
2. `taylor-rules-latin-america: add classic Taylor rule and policy gaps by period`
3. `taylor-rules-latin-america: add estimated smoothed rules and neutral rates`
4. `taylor-rules-latin-america: add decision forecasts with repetition, logistic regression and LightGBM`
5. `taylor-rules-latin-america: add charts, dashboard and narrative`

## References

- Banco de la República. SDMX web service: monetary policy rate, UVR and TRM. https://totoro.banrep.gov.co/estadisticas-economicas/
- Federal Reserve Bank of St. Louis. FRED: OECD Main Economic Indicators (immediate interest rates, CPI, exchange rates), IMF real GDP, effective federal funds rate. https://fred.stlouisfed.org/
- World Bank. World Development Indicators API (GDP, constant prices). https://datahelpdesk.worldbank.org/knowledgebase/articles/889392
- CFA Institute. CFA Program Level I curriculum, Economics: Monetary and Fiscal Policy.
- Taylor, J. B. (1993). Discretion versus policy rules in practice. *Carnegie-Rochester Conference Series on Public Policy*, 39, 195–214.
- Clarida, R., Galí, J., & Gertler, M. (1998). Monetary policy rules in practice: Some international evidence. *European Economic Review*, 42(6), 1033–1067.
- Mohanty, M. S., & Klau, M. (2005). Monetary policy rules in emerging market economies: Issues and evidence. In *Monetary Policy and Macroeconomic Stabilization in Latin America*, Springer, 205–245.
- Laubach, T., & Williams, J. C. (2003). Measuring the natural rate of interest. *Review of Economics and Statistics*, 85(4), 1063–1070.
- Hodrick, R. J., & Prescott, E. C. (1997). Postwar U.S. business cycles: An empirical investigation. *Journal of Money, Credit and Banking*, 29(1), 1–16.
- Ke, G., et al. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
