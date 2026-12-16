# Performance Measurement and GIPS: Time-Weighted versus Money-Weighted Returns, Composite Construction, Dispersion and the Cost of Cherry-Picking, Brinson-Fachler Attribution, and an ML Check of Composite Membership

The Global Investment Performance Standards (GIPS) exist because performance can be presented in many flattering ways: picking the best accounts, choosing the return formula, or hiding dispersion. The CFA curriculum's performance-measurement readings and the GIPS standards for firms require:

- **Time-weighted returns** for portfolios whose clients control the cash flows, valued at least monthly and on the date of any large cash flow, so that a manager is not rewarded or penalised for the timing of contributions and withdrawals. **Money-weighted returns** (the internal rate of return) measure the client's own experience instead.
- **Composites**: every actual, fee-paying, discretionary portfolio included in at least one composite of portfolios with the same strategy, from the first full period after it joins, with asset-weighted composite returns.
- **Disclosure** of the number of portfolios, composite assets, **internal dispersion** and the **three-year annualised ex-post standard deviation** of the composite and its benchmark.

This notebook builds a firm from the ground up:

1. **Ninety client accounts** in three strategies (U.S. large-cap equity, balanced, core fixed income) invested in real ETFs from 2010, each with its own weights, opening date, contributions, withdrawals, closings and fees.
2. **Return calculation**: true daily time-weighted returns, the monthly **Modified Dietz** approximation, revaluation at large cash flows, and money-weighted returns.
3. **GIPS composites**: monthly asset-weighted and equal-weighted returns, internal dispersion, three-year standard deviations, and a GIPS-style annual presentation.
4. **Cherry-picking**: the composite return a firm would show by dropping its worst or closed accounts.
5. **Attribution**: Brinson–Fachler allocation, selection and interaction for the balanced composite.
6. **An ML check of composite membership**: LightGBM, trained on each account's return behaviour, flags accounts placed in the wrong composite, tested on deliberately misassigned accounts.

**Data.** Yahoo Finance (adjusted daily prices of 13 ETFs since 2010). The client accounts are simulated; prices, returns and benchmarks are real.

**Methods.** Time-weighted return, Modified Dietz, internal rate of return, GIPS composite construction (asset weighting, dispersion, ex-post standard deviation, significant cash flows), Brinson–Fachler attribution, LightGBM with cross-validated predictions.

**Key output.** Errors of Modified Dietz against true TWR, the TWR–MWR gap, the composite presentation, the bias from cherry-picking, the attribution of the balanced composite, and how many misassigned accounts the model finds.

---

## Why it matters

Ninety simulated client accounts in three strategies, run on real ETF prices since 2010 with contributions, withdrawals, fees and closures, show why GIPS rules exist. Modified Dietz misses the true time-weighted return by up to 37 bp in months with a large flow, and revaluing at the flow removes the error. Individual clients' money-weighted returns differ from TWR by up to 1.8 points a year. Presenting only the best half of accounts adds 0.4 points a year. Brinson–Fachler attribution of the balanced composite adds up exactly, and LightGBM on return behaviour flags all six deliberately misassigned accounts (precision 55%).

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env` (required by the shared setup cell; the data themselves need no key).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 3 minutes).

## Data sources

| Data | Source |
|---|---|
| Yahoo Finance: adjusted daily ETF prices | https://finance.yahoo.com/ |
| CFA Institute: Global Investment Performance Standards | https://www.gipsstandards.org/ |

## Outputs (`outputs/`)

- `01_performance_gips.png`
- `attribution_balanced.csv`
- `cherry_picking.csv`
- `composite_membership_check.csv`
- `dashboard.html`
- `dashboard.png`
- `gips_presentation.csv`
- `return_method_errors.csv`
- `twr_vs_mwr_by_account.csv`

## Key assumptions

- Accounts simulated around three model portfolios (Dirichlet tilts, quarterly rebalancing, random flows in about one month in six, flat quarterly fees); prices and benchmarks are real.
- Composites: entry at the first full month, removal for months with a flow above 25%, asset weighting by beginning value; dispersion over accounts present the full year (at least six).
- Attribution on the asset-weighted target weights of member accounts, linked with Carino; six accounts deliberately misassigned to test the membership check.

## Suggested commit plan

1. `gips-performance-measurement: add ETF prices and simulated client accounts`
2. `gips-performance-measurement: add true TWR, Modified Dietz, revaluation at large flows and MWR`
3. `gips-performance-measurement: add GIPS composites, presentation and cherry-picking tests`
4. `gips-performance-measurement: add Brinson–Fachler attribution and composite membership check`
5. `gips-performance-measurement: add charts, dashboard and narrative`

## References

- Yahoo Finance. Adjusted daily prices of U.S.-listed ETFs. https://finance.yahoo.com/
- CFA Institute (2019). Global Investment Performance Standards (GIPS) for Firms, 2020 edition. https://www.gipsstandards.org/
- CFA Institute. CFA Program Level I curriculum, Portfolio Management: Portfolio Risk and Return; Level III, Performance Measurement and Attribution.
- Brinson, G. P., & Fachler, N. (1985). Measuring non-U.S. equity portfolio performance. *Journal of Portfolio Management*, 11(3), 73–76.
- Brinson, G. P., Hood, L. R., & Beebower, G. L. (1986). Determinants of portfolio performance. *Financial Analysts Journal*, 42(4), 39–44.
- Carino, D. (1999). Combining attribution effects over time. *Journal of Performance Measurement*, 3(4), 5–14.
- Dietz, P. O. (1966). *Pension Funds: Measuring Investment Performance*. Free Press.
- Bacon, C. R. (2008). *Practical Portfolio Performance Measurement and Attribution* (2nd ed.). Wiley.
- Dichev, I. D. (2007). What are stock investors' actual historical returns? Evidence from dollar-weighted returns. *American Economic Review*, 97(1), 386–401.
- Ke, G., et al. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
