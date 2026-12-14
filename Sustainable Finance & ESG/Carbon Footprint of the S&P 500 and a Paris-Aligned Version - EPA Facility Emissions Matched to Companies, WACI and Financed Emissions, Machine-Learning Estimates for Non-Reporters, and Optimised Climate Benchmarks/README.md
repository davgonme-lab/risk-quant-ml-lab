# Carbon Footprint of the S&P 500 and a Paris-Aligned Version: EPA Facility Emissions Matched to Companies, WACI and Financed Emissions, Machine-Learning Estimates for Non-Reporters, and Optimised Climate Benchmarks

Asset managers now report the **carbon footprint** of their portfolios, and many offer **climate benchmarks**: versions of a broad index whose companies emit less, built so that they still track the parent index closely. The European rules for a **Paris-Aligned Benchmark (PAB)** ask for a carbon intensity at least 50% below the parent index at launch and a further 7% cut every year; a **Climate Transition Benchmark (CTB)** asks for 30% below and the same 7% a year.

Commercial carbon data are expensive. This notebook builds the footprint of the S&P 500 from public data instead: the U.S. **Greenhouse Gas Reporting Program (GHGRP)** of the EPA reports the emissions of every large U.S. facility and names its parent companies.

The notebook:

1. Adds up facility emissions by parent company and **matches** parents to S&P 500 members.
2. Computes **carbon intensity** (tonnes per million dollars of revenue), the **weighted average carbon intensity (WACI)** and **financed emissions** of the index.
3. **Estimates emissions** for members without matched facilities with OLS, k-nearest neighbours and LightGBM, as data vendors do, and measures how wrong such estimates are.
4. Builds **CTB and PAB versions** of the index each year since 2015 by minimising tracking error under the intensity limits, and backtests them.

**Data.** EPA GHGRP through Envirofacts (facility emissions and parent companies); SEC XBRL company facts (revenue, assets, plant, debt, shares); iShares Core S&P 500 ETF holdings (members and sectors); Yahoo Finance (prices).

**Methods.** Name matching, carbon accounting (intensity, WACI, financed emissions), OLS, k-nearest neighbours and LightGBM with grouped cross-validation, Ledoit–Wolf covariance, convex optimisation of tracking error under carbon constraints.

**Key output.** Who emits in the S&P 500; WACI and financed emissions over time; how accurate emission estimates are; the tracking error and returns of CTB and PAB versions.

---

## Why it matters

Commercial carbon data are expensive, but the EPA publishes the emissions of every large U.S. facility and names its owners. Matched to the S&P 500, those data show the index's carbon intensity (WACI) falling from 128 to 44 tonnes per million dollars of revenue between 2012 and 2023, with 2% of index weight in utilities carrying 62% of it. Estimating emissions for companies without reported data is very imprecise: estimates are typically off by a factor of 2.5 to 3.5, and LightGBM and k-nearest neighbours do no better than a sector median. Climate Transition and Paris-Aligned versions of the index, optimised for tracking error, halve the intensity by trimming a handful of utilities and refiners, at a tracking error below 0.1%.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` and `SEC_USER_AGENT` (a descriptive user agent for EDGAR requests).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 15 minutes on the first run (SEC and EPA downloads), seconds afterwards).

## Data sources

| Data | Source |
|---|---|
| EPA Envirofacts: Greenhouse Gas Reporting Program facility emissions and parent companies | https://www.epa.gov/ghgreporting |
| SEC EDGAR: XBRL company facts and company tickers | https://www.sec.gov/edgar |
| iShares Core S&P 500 ETF holdings | https://www.ishares.com/us/products/239726/ |
| Yahoo Finance: weekly prices | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_carbon_footprint.png`
- `climate_benchmark_backtest.csv`
- `climate_benchmark_rebalances.csv`
- `dashboard.html`
- `dashboard.png`
- `emission_estimate_accuracy.csv`
- `epa_parent_matches.csv`
- `index_footprint.csv`
- `sector_contributions.csv`
- `top_emitters.csv`
- `waci_with_estimates.csv`

## Key assumptions

- Scope 1 emissions of U.S. facilities above 25,000 t CO2e (suppliers of fuels and gases excluded), allocated to parents by ownership share and matched to today's S&P 500 by normalised name (exact, prefix of two or more words, or similarity of 94 or more for names of eight or more characters).
- Intensity per million dollars of same-year revenue; WACI with market-capitalisation weights; financed emissions per PCAF with EVIC = market capitalisation plus debt; capitalisations outside 0.5 billion to 6 trillion dollars dropped as XBRL scale errors.
- Emission estimates for unmatched members from OLS, k-nearest neighbours and LightGBM on sector, size and capital intensity, validated with company-grouped five-fold cross-validation; CTB and PAB rebalanced every 1 November from 2015 by minimising Ledoit–Wolf tracking error under a WACI cap 30% or 50% below launch and falling 7% a year, weights capped at five times the parent weight or the parent weight plus 1%.

## Suggested commit plan

1. `sp500-carbon-footprint-paris-aligned: add EPA GHGRP facility emissions and parent ownership`
2. `sp500-carbon-footprint-paris-aligned: add SEC XBRL financials and S&P 500 universe`
3. `sp500-carbon-footprint-paris-aligned: add name matching, WACI and financed emissions`
4. `sp500-carbon-footprint-paris-aligned: add emission estimates with OLS, KNN and LightGBM`
5. `sp500-carbon-footprint-paris-aligned: add CTB and PAB optimisation and backtest`
6. `sp500-carbon-footprint-paris-aligned: add charts, dashboard and narrative`

## References

- U.S. Environmental Protection Agency. *Greenhouse Gas Reporting Program (GHGRP): facility emissions and parent companies*, via Envirofacts. data.epa.gov.
- U.S. Securities and Exchange Commission. *XBRL company facts API.* data.sec.gov.
- European Commission (2020). *Commission Delegated Regulation (EU) 2020/1818 on minimum standards for EU Climate Transition Benchmarks and EU Paris-aligned Benchmarks.*
- EU Technical Expert Group on Sustainable Finance (2019). *Final Report on Climate Transition Benchmarks, Paris-Aligned Benchmarks and Benchmarks' ESG Disclosures.*
- Partnership for Carbon Accounting Financials (2022). *The Global GHG Accounting and Reporting Standard for the Financial Industry*, 2nd ed.
- Task Force on Climate-related Financial Disclosures (2021). *Guidance on Metrics, Targets, and Transition Plans.*
- Bolton, P., and Kacperczyk, M. (2021). "Do Investors Care about Carbon Risk?" *Journal of Financial Economics*, 142(2), 517–549.
- Aswani, J., Raghunandan, A., and Rajgopal, S. (2024). "Are Carbon Emissions Associated with Stock Returns?" *Review of Finance*, 28(1), 75–106.
- Ledoit, O., and Wolf, M. (2004). "A Well-Conditioned Estimator for Large-Dimensional Covariance Matrices." *Journal of Multivariate Analysis*, 88(2), 365–411.
- Ke, G., et al. (2017). "LightGBM: A Highly Efficient Gradient Boosting Decision Tree." *NeurIPS 30*.
