# Real Options in an Oil Field Development: When to Invest and When to Abandon, with Trees, Least-Squares Monte Carlo and Deep Learning

A discounted-cash-flow model treats an investment as now or never, and its operation as fixed. Real projects come with choices: an oil company can wait before developing a field, and can shut it down if prices collapse. Those choices are options on the oil price, and when the static NPV is close to zero they can be most of the value. This notebook values them for a realistic oil field with exact and machine-learning methods.

**What it does.** It values an onshore oil development whose owner can **delay** the investment for up to three years and **abandon** the field once it produces, using today's WTI futures curve and oil-price dynamics estimated from 40 years of spot prices.

- A one-factor mean-reverting model is solved exactly on a **trinomial tree**: the static NPV, the value of waiting, the value of abandonment and the investment trigger price.
- The same timing option is then valued by simulation with three methods: **Longstaff–Schwartz** regression, Longstaff–Schwartz with **neural-network** regressions, and **deep optimal stopping**. Each is checked against the tree.
- The simulation methods are then applied to a **two-factor** price model (short-term deviations plus a random-walk long-term level), where a tree is no longer practical.

**Data.** FRED (WTI spot since 1986, Treasury yields) and Yahoo Finance (NYMEX WTI futures for every listed month).

**Methods.** Ornstein–Uhlenbeck estimation, risk-neutral calibration to the futures curve, a Hull–White trinomial tree, Longstaff–Schwartz Monte Carlo, Keras 3 regression networks, deep optimal stopping in PyTorch and the Schwartz–Smith two-factor model.

**Key output.** The expanded NPV and its decomposition, investment trigger prices, a comparison of methods against the exact tree, and sensitivity to volatility and mean reversion.

---

## Why it matters

Capital budgeting in energy is where discounted cash flow most often gives the wrong decision. An onshore field priced against today's backwardated WTI curve has a static NPV of −$16mm, while holding today's $102 spot flat would show +$533mm. Valued as real options on a mean-reverting price (κ = 0.35, σ = 34% from 26 years of spot data), the abandonment and timing options make it worth +$20mm, and the optimal rule is to wait until oil reaches about $121, not the $108 break-even. Least-squares Monte Carlo (polynomial or neural network) and deep optimal stopping all match the exact tree within 0.2%, and they extend to a two-factor model where the option is worth 2.5 times more.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| WTI spot price and 5-year Treasury yield (FRED) | https://fred.stlouisfed.org |
| NYMEX WTI futures by contract month (Yahoo Finance via yfinance) | https://finance.yahoo.com |

## Outputs (`outputs/`)

- `01_oil_real_options.png`
- `dashboard.html`
- `dashboard.png`
- `expanded_npv_decomposition.csv`
- `investment_trigger.csv`
- `oil_model_parameters.csv`
- `sensitivities.csv`
- `timing_option_by_method.csv`
- `wti_futures_curve.csv`

## Key assumptions

- Stylised project: $470mm capex, one year of construction, 28 mm bbl over 15 years, $16/bbl plus $24mm a year of opex, 12.5% royalty, 21% linear tax, $60mm decommissioning, three-year licence.
- One-factor log-OU price fitted exactly to the futures curve (flat beyond the last contract); two-factor parameters from Schwartz and Smith (2000).
- Hull–White trinomial tree with half-month steps; Monte Carlo policies valued on independent paths.

## Suggested commit plan

1. `oil-real-options: add WTI data, OU estimation and futures-curve calibration`
2. `oil-real-options: add trinomial tree for timing and abandonment options`
3. `oil-real-options: add LSM, neural LSM and deep optimal stopping, two-factor model`

## References

### Finance and regulation

- Dixit, A. K., & Pindyck, R. S. (1994). *Investment under uncertainty*. Princeton University Press. https://doi.org/10.1515/9781400830176
- Brennan, M. J., & Schwartz, E. S. (1985). Evaluating natural resource investments. *The Journal of Business, 58*(2), 135–157. https://doi.org/10.1086/296288
- Schwartz, E. S. (1997). The stochastic behavior of commodity prices: Implications for valuation and hedging. *The Journal of Finance, 52*(3), 923–973. https://doi.org/10.1111/j.1540-6261.1997.tb02721.x
- Schwartz, E., & Smith, J. E. (2000). Short-term variations and long-term dynamics in commodity prices. *Management Science, 46*(7), 893–911. https://doi.org/10.1287/mnsc.46.7.893.12034
- Longstaff, F. A., & Schwartz, E. S. (2001). Valuing American options by simulation: A simple least-squares approach. *The Review of Financial Studies, 14*(1), 113–147. https://doi.org/10.1093/rfs/14.1.113

### Machine learning and deep learning

- Becker, S., Cheridito, P., & Jentzen, A. (2019). Deep optimal stopping. *Journal of Machine Learning Research, 20*(74), 1–25. https://jmlr.org/papers/v20/18-232.html
- Lapeyre, B., & Lelong, J. (2021). Neural network regression for Bermudan option pricing. *Monte Carlo Methods and Applications, 27*(3), 227–247. https://doi.org/10.1515/mcma-2021-2091
- Hull, J., & White, A. (1994). Numerical procedures for implementing term structure models I: Single-factor models. *The Journal of Derivatives, 2*(1), 7–16. https://doi.org/10.3905/jod.1994.407902
