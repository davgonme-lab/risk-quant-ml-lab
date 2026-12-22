# Settlement Risk in Securities and Foreign Exchange: Two Decades of SEC Fails-to-Deliver, Regulation SHO and the Move to T+1, Machine-Learning Forecasts of Persistent Fails, and Netting and Herstatt Risk by Simulation

A trade is a promise; **settlement** is when the securities and the money actually change hands. Between the two lies settlement risk: the counterparty may fail to deliver, or may default after you have paid and before you have received. In equities the risk shows up as **fails to deliver**, shares not delivered on the settlement date. In foreign exchange it has a name, **Herstatt risk**, after the German bank closed in 1974 after receiving its counterparties' Deutsche marks but before paying their dollars.

The industry's answers are shorter settlement cycles, central counterparties that net trades, payment-versus-payment systems such as CLS for currencies, and rules that punish persistent fails. This notebook looks at each with data:

- **Two decades of U.S. fails to deliver**, from the SEC's twice-monthly files (every security with fails at the NSCC's Continuous Net Settlement system since 2004): the collapse in fails after **Regulation SHO's** close-out rule of 2008, the January 2021 meme-stock episode, and the move from T+2 to **T+1** settlement on 28 May 2024.
- **Which fails persist?** Logistic regression, LightGBM and k-nearest neighbours predict whether a security failing now will still be failing on most days of the next half-month, the situation that puts it on an exchange's threshold list.
- **Why central clearing nets**: a simulated day of trading among 40 dealers, settled gross, netted bilaterally and netted multilaterally by a central counterparty.
- **Why currencies need payment-versus-payment**: the principal at risk in an FX trade settled without PvP compared with the replacement cost of the same trade, from 20 years of exchange-rate moves.

**Data.** U.S. Securities and Exchange Commission, *Fails-to-Deliver Data* (2004–today); Yahoo Finance (exchange rates).

**Methods.** Event windows and segmented regressions, logistic regression, LightGBM and k-nearest neighbours with out-of-time testing, Monte Carlo simulation of trade networks and netting, historical value-at-risk of replacement cost.

**Key output.** Daily fails since 2004 with regulatory events; the effect of T+1; how predictable persistent fails are; netting ratios; and the gap between principal and replacement-cost risk in FX.

---

## Why it matters

Across 5,638 settlement dates of SEC fails-to-deliver data since 2004, Regulation SHO's Rule 204 cut the daily value failing by about 80% in 2008, while the move to T+1 in May 2024 left fail balances unchanged. Whether a security keeps failing next half-month is predictable out of time (ROC AUC 0.81, mostly from its own recent failing days). A simulated day of dealer trading shows multilateral netting cutting cash obligations by 93%, and in foreign exchange the principal at risk without payment-versus-payment is 20–47 times the 99% replacement cost.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` and `SEC_USER_AGENT` (your name and email, as the SEC requires) in `.env`; Yahoo Finance needs no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 10 minutes with stored data; the first run downloads all SEC files (about 8 minutes) and needs about 4 GB of memory).

## Data sources

| Data | Source |
|---|---|
| SEC Fails-to-Deliver Data (current and FOIA quarterly files) | https://www.sec.gov/data-research/sec-markets-data/fails-deliver-data |
| Yahoo Finance (exchange rates) | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_settlement_overview.png`
- `dashboard.html`
- `dashboard.png`
- `event_effects.csv`
- `ftd_daily_totals.csv`
- `fx_principal_vs_replacement.csv`
- `netting_simulation.csv`
- `persistent_fails_models.csv`

## Key assumptions

- Every SEC file since March 2004 is read (half-monthly files and quarterly archives before 2009); daily totals of securities, shares and value; one row per security and half-month with days failing, average and peak value; values exist from April 2007, and before 16 September 2008 only fails of at least 10,000 shares are listed.
- Event effects: segmented regressions of log daily value failing on 250 settlement days on each side of Rule 204 (2008, 2009), the January 2021 squeeze and T+1 (28 May 2024); persistent = failing on at least 6 days of the next half-month; models trained on 2010–2019 and tested from July 2021.
- Netting simulation: 40 dealers with power-law activity, 400 securities, 50,000 lognormal trades; FX replacement cost as the 99% two-day move of eight currency pairs since 2005 against 100% principal at risk without PvP.

## Suggested commit plan

1. `settlement-risk-fails-netting: add SEC fails-to-deliver files since 2004`
2. `settlement-risk-fails-netting: add regulatory event effects`
3. `settlement-risk-fails-netting: add persistent-fails models`
4. `settlement-risk-fails-netting: add netting simulation and FX settlement risk`
5. `settlement-risk-fails-netting: add charts, dashboard and narrative`

## References

- U.S. Securities and Exchange Commission. *Fails-to-Deliver Data*. https://www.sec.gov/data-research/sec-markets-data/fails-deliver-data
- U.S. Securities and Exchange Commission. (2008, 2009). *Amendments to Regulation SHO* (Rule 204 temporary and final rules), Release Nos. 34-58773 and 34-60388.
- U.S. Securities and Exchange Commission. (2023). *Shortening the Securities Transaction Settlement Cycle*, Release No. 34-96930.
- U.S. Securities and Exchange Commission, Staff Report. (2021). *Staff Report on Equity and Options Market Structure Conditions in Early 2021*.
- Boni, L. (2006). Strategic delivery failures in U.S. equity markets. *Journal of Financial Markets*, 9(1), 1–26.
- Fotak, V., Raman, V., & Yadav, P. K. (2014). Fails-to-deliver, short selling, and market quality. *Journal of Financial Economics*, 114(3), 493–516.
- Stratmann, T., & Welborn, J. W. (2013). Exchange-traded funds, fails-to-deliver, and market volatility. Working paper, George Mason University.
- Committee on Payment and Settlement Systems. (1996). *Settlement Risk in Foreign Exchange Transactions* (the Allsopp report). Bank for International Settlements.
- Basel Committee on Banking Supervision. (2013). *Supervisory guidance for managing risks associated with the settlement of foreign exchange transactions*. Bank for International Settlements.
- CPMI–IOSCO. (2012). *Principles for Financial Market Infrastructures*. Bank for International Settlements.
- Duffie, D., & Zhu, H. (2011). Does a central clearing counterparty reduce counterparty risk? *Review of Asset Pricing Studies*, 1(1), 74–95.
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. In *Advances in Neural Information Processing Systems 30*.
