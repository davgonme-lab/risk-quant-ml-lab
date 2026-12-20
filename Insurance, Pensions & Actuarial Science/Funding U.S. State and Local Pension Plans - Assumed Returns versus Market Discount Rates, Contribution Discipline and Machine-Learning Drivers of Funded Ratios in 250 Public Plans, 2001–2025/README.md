# Funding U.S. State and Local Pension Plans: Assumed Returns versus Market Discount Rates, Contribution Discipline and Machine-Learning Drivers of Funded Ratios in 250 Public Plans, 2001–2025

State and local governments promise pensions to about 15 million active workers and 12 million retirees, and set aside money in pension funds to pay them. Whether that money is enough depends on two choices the governments make themselves: the investment return they assume when they discount the promises, and whether they actually pay the contributions their actuaries ask for. Public plans discount at the return they hope to earn, around 7%, while the promises are close to riskless for the workers; private plans and economists discount at bond yields. This notebook measures how far apart the two views are, what has driven funded ratios over a quarter of a century, and what the next twenty years could look like.

**What it does.**

1. It assembles 25 years of financial and actuarial data for about 250 major public plans from the Public Plans Database and tracks funded ratios, assumed returns and contributions.
2. It remeasures every plan's liability at Treasury yields instead of the assumed return and recomputes funded ratios and the national unfunded liability.
3. It explains year-to-year changes in funded ratios with a fixed-effects panel model (investment returns against the assumption, the share of required contributions paid, negative cash flow, maturity, changes in assumptions).
4. It predicts each plan's funded ratio five years ahead with LightGBM and a Keras network and tests the forecasts out of time on 2016–2020 starting points.
5. It projects every plan to 2045 under thousands of market paths, with contributions frozen at today's rate of payroll or set each year to the full actuarial amount.

**Data.** Public Plans Database (Center for Retirement Research at Boston College, MissionSquare Research Institute and NASRA) through its API; 10- and 20-year Treasury yields (FRED).

**Methods.** Actuarial and market funded ratios, duration-based remeasurement of liabilities, within-plan (fixed-effects) regression with plan-clustered errors, LightGBM and a Keras network with out-of-time testing and within-year rank correlation, and a stochastic asset–liability projection with a common market factor.

**Key output.** Funded ratios and unfunded liabilities on the plans' own basis and at market rates; the drivers of funded-ratio changes; the accuracy of five-year forecasts; and each plan's probability of being below 50% funded in 2045, or of running out of assets, under two contribution rules.

---

## Why it matters

U.S. state and local pension plans owe about \$6.9 trillion on their own books, discounted at an average assumed return of 6.9%. Restated at 20-year Treasury yields, the unfunded liability is \$3.4 trillion instead of \$1.5 trillion, and the gap moves more with yields than with anything the plans do. Within plans, smoothing spreads each year's market result over five years, and today's funded ratio is most of what anyone can forecast five years ahead. Projected to 2045 with a 6.25% expected return, the aggregate median stays near 79% under either contribution rule; what the full actuarial contribution buys is protection in bad markets (plans with 14% of the liabilities have a better than one-in-four chance of being below 50% funded, against 41% if contributions stay at today's dollars).

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (20-year and 10-year Treasury yields). The Public Plans Database API needs no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 3 minutes on CPU).

## Data sources

| Data | Source |
|---|---|
| Public Plans Database: plan basics, GASB schedules and assumptions, income statements, investment returns, actuarial costs and membership, FY 2001–2025 | https://publicplansdata.org/ |
| 10- and 20-year Treasury constant-maturity yields (DGS10, DGS20) | https://fred.stlouisfed.org/ |

## Outputs (`outputs/`)

- `01_public_pensions.png`
- `dashboard.html`
- `dashboard.png`
- `duration_sensitivity.csv`
- `excess_return_recognition.csv`
- `five_year_forecast_scores.csv`
- `funded_ratio_drivers_panel.csv`
- `lightgbm_importance.csv`
- `market_value_liabilities.csv`
- `national_aggregates.csv`
- `projection_national.csv`
- `projection_risk_by_plan.csv`

## Key assumptions

- Plan-level records only (no separate employee groups or tiers); funded ratios outside 5–250% treated as missing; returns and rates reported in percent rescaled.
- Market remeasurement: L × ((1 + assumed return) / (1 + 20-year Treasury))^12 at each plan's fiscal year-end; durations 10 and 14 as sensitivity.
- Within-plan regressions with plan-clustered errors; excess returns enter with four annual lags for the actuarial (smoothed) funded ratio.
- Five-year forecasts trained on starting years up to 2013 and tested on 2016–2020; LightGBM and Keras compared with no change and ridge.
- Projection to 2045: one market factor (6.25% mean, 12% volatility) plus 2% plan noise; benefits at a constant share of the liability; contributions at the 2022–2025 median in dollars growing 3% a year, or normal cost plus a 20-year level-percent amortisation of the unfunded liability.

## Suggested commit plan

1. `public-pension-funding: add Public Plans Database download and plan-year panel`
2. `public-pension-funding: add Treasury-basis remeasurement of liabilities`
3. `public-pension-funding: add within-plan drivers of funded-ratio changes`
4. `public-pension-funding: add five-year funded-ratio forecasts with LightGBM and Keras`
5. `public-pension-funding: add stochastic projection to 2045 under two contribution rules`
6. `public-pension-funding: add charts, dashboard and narrative`

## References

### Finance and regulation

- Novy-Marx, R., & Rauh, J. (2011). Public pension promises: How big are they and what are they worth? *The Journal of Finance, 66*(4), 1211–1249. https://doi.org/10.1111/j.1540-6261.2011.01664.x
- Brown, J. R., & Wilcox, D. W. (2009). Discounting state and local pension liabilities. *American Economic Review, 99*(2), 538–542. https://doi.org/10.1257/aer.99.2.538
- Andonov, A., Bauer, R. M. M. J., & Cremers, K. J. M. (2017). Pension fund asset allocation and liability discount rates. *The Review of Financial Studies, 30*(8), 2555–2595. https://doi.org/10.1093/rfs/hhx020
- Mohan, N., & Zhang, T. (2014). An analysis of risk-taking behavior for public defined benefit pension plans. *Journal of Banking & Finance, 40*, 403–419. https://doi.org/10.1016/j.jbankfin.2013.12.011
- Lenney, J., Lutz, B., Schüle, F., & Sheiner, L. (2021). The sustainability of state and local pensions: A public finance approach. *Brookings Papers on Economic Activity, 2021*(1), 1–48. https://doi.org/10.1353/eca.2021.0007
- Center for Retirement Research at Boston College, MissionSquare Research Institute, & National Association of State Retirement Administrators. (2026). *Public Plans Data* [Data set]. https://publicplansdata.org/

### Machine learning and deep learning

- Friedman, J. H. (2001). Greedy function approximation: A gradient boosting machine. *The Annals of Statistics, 29*(5), 1189–1232. https://doi.org/10.1214/aos/1013203451
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html
- Kingma, D. P., & Ba, J. (2015). Adam: A method for stochastic optimization. *3rd International Conference on Learning Representations*. https://arxiv.org/abs/1412.6980
