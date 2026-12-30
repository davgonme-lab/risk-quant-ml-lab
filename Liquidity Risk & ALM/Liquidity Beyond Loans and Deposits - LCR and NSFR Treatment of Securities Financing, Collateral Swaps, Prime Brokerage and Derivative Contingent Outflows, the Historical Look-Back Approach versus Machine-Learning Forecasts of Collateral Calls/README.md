# Liquidity Beyond Loans and Deposits: LCR and NSFR Treatment of Securities Financing, Collateral Swaps, Prime Brokerage and Derivative Contingent Outflows, the Historical Look-Back Approach versus Machine-Learning Forecasts of Collateral Calls

Most liquidity models start from loans and deposits. In a dealer bank, the largest and fastest liquidity swings come from somewhere else: repos and reverse repos that roll overnight, collateral swaps that exchange high-quality for lower-quality securities, prime-brokerage balances that clients can withdraw, and derivative margin calls that arrive daily when markets move. The Basel liquidity coverage ratio (LCR) has specific rules for each. One of them, the **historical look-back approach (HLBA)**, sets the outflow for derivative valuation changes as the largest net 30-day collateral flow of the past 24 months. It is simple and auditable, but it looks backward: after a quiet period it is small, just when the next shock arrives. This notebook builds a stylised dealer balance sheet, values a derivatives book with daily market moves since 2000 to generate the collateral it would have posted and received, computes the LCR and NSFR line by line, and tests whether machine-learning quantile forecasts of 30-day collateral outflows would have covered the calls that the look-back approach missed.

**What it does.**

1. It reads daily Treasury yields, exchange rates, oil, investment-grade credit spreads and the VIX from FRED, and S&P 500 prices from Yahoo, since 2000.
2. It values a stylised derivatives book (interest-rate swaps, FX forwards, an equity total-return swap, an oil swap and credit protection sold) under daily variation-margin agreements, and records the collateral that would have moved each day.
3. It computes the HLBA outflow every day, and compares it with forward-looking 99% forecasts of the next 30 days' net collateral outflow: a two-year historical quantile, volatility-scaled filtered historical simulation, linear quantile regression and LightGBM quantile regression, all estimated out of time.
4. It builds the LCR of a stylised dealer bank with the Basel run-off and inflow rates for secured funding and lending, collateral swaps, prime brokerage, derivatives and downgrade triggers, and its NSFR with the Basel available and required stable funding factors.
5. It replays the March 2020 market moves on today's book, and shows how much each element moves the two ratios.

**Data.** Treasury constant-maturity yields, dollar exchange rates, WTI crude, Moody's Baa corporate spread over 10-year Treasuries and the VIX (FRED); S&P 500 index (Yahoo Finance). The balance sheet is stylised and documented in the notebook.

**Methods.** Sensitivity-based valuation (DV01, CS01, delta), variation-margin flows, the Basel LCR and NSFR, the historical look-back approach, historical and filtered historical simulation, quantile regression, LightGBM quantile regression, and Kupiec coverage tests.

**Key output.** Daily collateral flows and HLBA since 2001; out-of-time coverage of each 30-day outflow forecast; the LCR and NSFR line by line; and the ratios under a downgrade, a replay of March 2020 and with the look-back replaced by a forward-looking measure.

---

## Why it matters

In a dealer bank the fastest liquidity swings come from repos, collateral swaps, prime brokerage and derivative margin calls, not from deposits. Valuing a stylised derivatives book with daily market moves since 2000, the Basel historical look-back approach covered the next 30 days' collateral outflow 99.6% of the time but held about 50% more HQLA than forward-looking measures and still fell short by \$1.8bn in autumn 2008; volatility-scaled forecasts held about 35% less with smaller misses, while LightGBM under-covered. In the stylised LCR (138%), securities financing, the collateral swap and prime brokerage make up a third of outflows and derivative lines another sixth; a run on non-Level-1 repo funding would cut the ratio to 95%.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (yields, FX, WTI, Baa spread, VIX); S&P 500 from Yahoo Finance (no key).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (under a minute on CPU).

## Data sources

| Data | Source |
|---|---|
| Treasury yields, dollar exchange rates, WTI crude, Moody's Baa–Treasury spread and VIX (FRED) | https://fred.stlouisfed.org/ |
| S&P 500 index (Yahoo Finance via yfinance) | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_lcr_derivatives_collateral.png`
- `collateral_flows_daily.csv`
- `collateral_summary.csv`
- `dashboard.html`
- `dashboard.png`
- `desk_risk.csv`
- `lcr_line_by_line.csv`
- `nsfr_line_by_line.csv`
- `outflow_forecast_coverage.csv`
- `scenarios.csv`

## Key assumptions

- Stylised book: \$60bn receive-fixed 10y, \$45bn pay-fixed 5y and \$15bn receive-fixed 30y swaps, \$24bn long EUR, \$15bn short JPY and \$9bn long GBP forwards, \$12bn short S&P 500 TRS, \$6bn long WTI swaps, \$9bn IG protection sold; 70–90% under daily variation margin settled next day.
- HLBA = largest absolute net 21-business-day collateral flow over the previous 504 business days; forecasts of the next 21-day net outflow at the 99% level re-estimated each January from 2006, evaluated every fifth business day.
- LCR and NSFR factors from BCBS 238 and BCBS 295 (U.S. 5% derivative-liability add-on in the base case); Level 2 caps without the unwinding adjustment; stylised \$300bn balance sheet documented in the notebook.

## Suggested commit plan

1. `lcr-nsfr-sft-derivative-outflows: add market factors and stylised derivatives book with daily variation margin`
2. `lcr-nsfr-sft-derivative-outflows: add historical look-back approach and 30-day outflow forecasts with coverage tests`
3. `lcr-nsfr-sft-derivative-outflows: add LCR and NSFR line by line for securities financing, prime brokerage and derivatives`
4. `lcr-nsfr-sft-derivative-outflows: add scenarios, charts, dashboard and narrative`

## References

### Regulation

- Basel Committee on Banking Supervision. (2013). *Basel III: The liquidity coverage ratio and liquidity risk monitoring tools*. Bank for International Settlements. https://www.bis.org/publ/bcbs238.htm
- Basel Committee on Banking Supervision. (2014). *Basel III: The net stable funding ratio*. Bank for International Settlements. https://www.bis.org/bcbs/publ/d295.htm
- Office of the Comptroller of the Currency, Board of Governors of the Federal Reserve System, & Federal Deposit Insurance Corporation. (2014). Liquidity coverage ratio: Liquidity risk measurement standards. *Federal Register, 79*(197), 61440–61541. https://www.federalregister.gov/documents/2014/10/10/2014-22520/liquidity-coverage-ratio-liquidity-risk-measurement-standards
- Office of the Comptroller of the Currency, Board of Governors of the Federal Reserve System, & Federal Deposit Insurance Corporation. (2021). Net stable funding ratio: Liquidity risk measurement standards and disclosure requirements. *Federal Register, 86*(27), 9120–9221. https://www.federalregister.gov/documents/2021/02/11/2020-26546/net-stable-funding-ratio-liquidity-risk-measurement-standards-and-disclosure-requirements

### Methods

- Koenker, R., & Bassett, G. (1978). Regression quantiles. *Econometrica, 46*(1), 33–50. https://doi.org/10.2307/1913643
- Kupiec, P. H. (1995). Techniques for verifying the accuracy of risk measurement models. *The Journal of Derivatives, 3*(2), 73–84. https://doi.org/10.3905/jod.1995.407942
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html

### Data

- Board of Governors of the Federal Reserve System, U.S. Energy Information Administration, Moody's and Chicago Board Options Exchange. (2026). *Treasury constant-maturity yields, dollar exchange rates, WTI crude oil, Moody's seasoned Baa corporate bond yield relative to the 10-year Treasury and VIX* [Data sets]. Federal Reserve Bank of St. Louis (FRED). https://fred.stlouisfed.org/
- Yahoo Finance. (2026). *S&P 500 index (^GSPC)* [Data set], accessed with the `yfinance` package. https://finance.yahoo.com/
