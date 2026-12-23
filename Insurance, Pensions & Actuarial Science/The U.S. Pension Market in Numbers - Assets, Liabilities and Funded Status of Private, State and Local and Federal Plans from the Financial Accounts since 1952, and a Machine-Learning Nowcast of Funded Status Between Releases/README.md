# The U.S. Pension Market in Numbers: Assets, Liabilities and Funded Status of Private, State and Local and Federal Plans from the Financial Accounts since 1952, and a Machine-Learning Nowcast of Funded Status Between Releases

Americans hold their retirement savings in three kinds of employer plan:
- defined-benefit (DB) pensions, which promise an income;
- defined-contribution (DC) plans, which hold an account;
- federal pensions, mostly backed by promises of the U.S. government.

The Federal Reserve's Financial Accounts measure all of them every quarter: what they hold, what they owe and how much of the promise is not funded. This notebook is a market report built from those accounts, and a tool for the gap between releases. The accounts appear about ten weeks after each quarter, while markets move every day.

**What it does.**

1. It reads the quarterly Financial Accounts series for private DB, state and local DB, federal DB and DC plans since 1952: total financial assets, assets actually funded, pension entitlements (the liabilities) and the plans' claims on their sponsors (the unfunded part).
2. It describes the market:
   - its size and its shift from DB to DC;
   - funded ratios and unfunded liabilities by sector;
   - the asset mix (equities, corporate bonds, Treasuries, mutual funds), and how private plans de-risked while public plans did not.
3. It builds a **nowcast** of each quarter's funded ratio before the release, using only market data available at quarter-end: equity and bond returns and changes in Treasury and corporate yields. Four methods are compared out of time, from 2008 onwards:
   - no change from the last release;
   - a replicating portfolio using the last known asset mix;
   - ridge regression;
   - LightGBM.
4. It gives the latest nowcast for the quarter that has not yet been published.

**Data.** Financial Accounts of the United States (Z.1), pension fund sectors (Federal Reserve, via FRED); S&P 500 total return index (Yahoo Finance); Treasury yields and Moody's Aaa and Baa corporate yields (FRED).

**Methods.** Sector balance-sheet aggregation, funded-ratio and unfunded-liability measures, asset-allocation decomposition, duration-based liability approximation, expanding-window nowcasting with ridge regression and LightGBM, and error comparison against naive and replicating benchmarks.

**Key output.** The size and composition of U.S. pension assets; funded ratios and unfunded liabilities by sector since the 1990s; allocation trends; the accuracy of each nowcast; and the latest estimate of funded status.

---

## Why it matters

The Federal Reserve's Financial Accounts value every U.S. employer pension plan on one actuarial basis, so private, state and local and federal plans can be compared over seven decades. In mid-2026 the plans held \$27.4 trillion: private DB plans were 111% funded, state and local plans 76% and federal plans 82%, and DC plans held about half of all assets. Private plans cut their equity share from 60% in 2000 to 25% in 2019; public plans kept 52–56%. Because the accounts arrive about ten weeks after each quarter, a ridge regression on quarter-end equity returns and yield changes nowcasts the funded ratio and halves the error of assuming no change for private and state and local plans (2.5 and 1.8 points against 5.1 and 4.5), with LightGBM slightly worse.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (Financial Accounts series, Treasury and corporate yields).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about a minute on CPU).

## Data sources

| Data | Source |
|---|---|
| Financial Accounts of the United States (Z.1), pension fund sectors (FRED) | https://www.federalreserve.gov/releases/z1/ |
| S&P 500 total return index (Yahoo Finance) | https://finance.yahoo.com/quote/%5ESP500TR/ |
| 10- and 30-year Treasury yields, Moody's Aaa and Baa corporate yields (FRED) | https://fred.stlouisfed.org/ |

## Outputs (`outputs/`)

- `01_pension_market.png`
- `allocation_by_year.csv`
- `dashboard.html`
- `dashboard.png`
- `funded_status_by_year.csv`
- `latest_nowcast.csv`
- `latest_snapshot.csv`
- `nowcast_scores.csv`
- `nowcast_test_quarters.csv`

## Key assumptions

- Funded ratio = funded financial assets / pension entitlements as published in the Financial Accounts (accumulated benefits discounted at an AAA-based rate); federal funded assets = total financial assets − claims on the sponsor.
- Nowcast target = quarterly change in the log funded ratio; expanding-window training, out-of-time test from 2008Q1.
- Replicating portfolio: last known equity and bond shares, 8-year bond duration, 12-year private liability duration on the Aaa yield, no rate sensitivity for public liabilities.

## Suggested commit plan

1. `us-pension-market-nowcast: add Financial Accounts pension sectors and the market snapshot`
2. `us-pension-market-nowcast: add funded status and asset allocation over time`
3. `us-pension-market-nowcast: add out-of-time funded-status nowcast and latest estimate`
4. `us-pension-market-nowcast: add charts, dashboard and narrative`

## References

### Pensions and the Financial Accounts

- Board of Governors of the Federal Reserve System. (2026). *Financial Accounts of the United States – Z.1* [Data set]. https://www.federalreserve.gov/releases/z1/
- Stefanescu, I., & Vidangos, I. (2014). Introducing actuarial liabilities and funding status of defined-benefit pensions in the U.S. Financial Accounts. *FEDS Notes*. Board of Governors of the Federal Reserve System. https://doi.org/10.17016/2380-7172.0034
- Novy-Marx, R., & Rauh, J. (2011). Public pension promises: How big are they and what are they worth? *The Journal of Finance, 66*(4), 1211–1249. https://doi.org/10.1111/j.1540-6261.2011.01664.x
- Andonov, A., Bauer, R. M. M. J., & Cremers, K. J. M. (2017). Pension fund asset allocation and liability discount rates. *The Review of Financial Studies, 30*(8), 2555–2595. https://doi.org/10.1093/rfs/hhx020
- Rauh, J. D. (2009). Risk shifting versus risk management: Investment policy in corporate pension plans. *The Review of Financial Studies, 22*(7), 2687–2733. https://doi.org/10.1093/rfs/hhn068
- Federal Reserve Bank of St. Louis. (2026). *Federal Reserve Economic Data (FRED)* [Data set]. https://fred.stlouisfed.org/

### Nowcasting and machine learning

- Giannone, D., Reichlin, L., & Small, D. (2008). Nowcasting: The real-time informational content of macroeconomic data. *Journal of Monetary Economics, 55*(4), 665–676. https://doi.org/10.1016/j.jmoneco.2008.05.010
- Hoerl, A. E., & Kennard, R. W. (1970). Ridge regression: Biased estimation for nonorthogonal problems. *Technometrics, 12*(1), 55–67. https://doi.org/10.1080/00401706.1970.10488634
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html
