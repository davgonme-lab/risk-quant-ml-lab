# SOFR and Fed Funds Futures for a Treasury Desk: the Fed Path Implied by Monthly Contracts, Futures against OIS and the Convexity Adjustment, a Strip Hedge of a Floating-Rate Loan, Margin Calls against an FRA, and LightGBM Liquidity Buffers

A bank that will borrow USD 20 million in three months and fears higher rates can lock today's rate with a **forward rate agreement** (FRA), settled once, or by **selling SOFR futures**, which are cheaper and more liquid but are marked to market every day. The futures hedge can work perfectly in economic terms and still drain cash: if rates fall, the bank pays **variation margin** today and recovers it only later, through lower interest on the loan. A rate hedge is not a liquidity hedge. Futures prices also carry information: the one-month contracts spell out the path of policy rates the market expects, and the three-month contracts sit slightly above the rates of overnight index swaps for the same periods, by a **convexity adjustment** that compensates the short side for daily settlement.

**What it does.**
1. Reads the current strips of one-month and three-month **SOFR futures** and the one-month **fed funds futures**, and turns them into the **path of monthly overnight rates** the market expects for the next year, together with the SOFR–fed funds spread.
2. Compares each three-month futures rate with the **OIS forward rate** for the same reference quarter, bootstrapped from three weeks of public OIS trades, and sets the gap against the **Ho–Lee convexity adjustment** computed from the futures' own volatility.
3. Builds a **strip hedge** for a USD 20 million one-year floating-rate loan: contracts per quarter, the rate it locks, and its daily variation margin over the last three months, against the single settlement of an FRA.
4. Uses four years of daily prices of fed funds futures that are still trading (some listed in late 2021) to measure how much cash a short futures hedge can demand before the hedged interest is paid: the largest cumulative margin outflow, its duration, and the worst 20-day call.
5. Sizes a **liquidity buffer** for the next 20 days of margin with a LightGBM quantile model and compares its coverage and cost with an EWMA volatility rule.

**Data.** Yahoo Finance (hourly SOFR futures, daily fed funds futures); New York Fed (SOFR); FRED (effective fed funds rate, VIX); DTCC public price dissemination (SOFR OIS trades of the last three weeks).

**Methods.** Futures pricing on compounded and averaged rates, OIS bootstrapping, Ho–Lee convexity adjustment, strip hedging with DV01 matching, variation-margin simulation, drawdown analysis, LightGBM quantile regression against EWMA volatility.

**Key output.** The implied policy path; futures-minus-OIS gaps against the convexity model; the strip hedge and its margin path; the historical distribution of margin outflows; buffer coverage.

---

## Why it matters

Futures give a treasury the market's path for policy rates and a cheap hedge, but they settle in cash every day. The notebook reads the one-month SOFR and fed funds strips (rates priced 66 bp higher by late 2027), compares three-month SOFR futures with OIS forwards and the Ho–Lee convexity adjustment, builds a strip hedge for a USD 20 million loan, measures four years of margin calls on fed funds futures (up to 173 bp per contract before the hedged interest arrives, around the March 2023 bank failures) and finds that an EWMA rule sizes a 20-day margin buffer more safely than a LightGBM quantile model.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env`; Yahoo Finance and DTCC need no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| Yahoo Finance: SOFR and fed funds futures | https://finance.yahoo.com/ |
| New York Fed: SOFR | https://markets.newyorkfed.org/ |
| FRED: effective fed funds rate, VIX | https://fred.stlouisfed.org/ |
| DTCC public price dissemination (CFTC rates) | https://pddata.dtcc.com/ |

## Outputs (`outputs/`)

- `01_futures_desk.png`
- `dashboard.html`
- `dashboard.png`
- `fed_funds_futures_margin_history.csv`
- `futures_vs_ois_convexity.csv`
- `implied_monthly_path.csv`
- `margin_buffer_accuracy.csv`
- `margin_buffer_by_year.csv`
- `strip_hedge.csv`
- `strip_margin_daily.csv`
- `strip_margin_summary.csv`

## Key assumptions

- Daily closes of SOFR futures from the last hourly bar of each day (three months available); fed funds futures with their full daily history; expired contracts are not available.
- OIS forwards from a bootstrapped curve of three weeks of spot-starting SOFR OIS trades (annual, actual/360); Ho–Lee adjustment with the median normal volatility of the six front SR3 contracts.
- Strip hedge: 20 SR3 contracts per quarter for USD 20 million (USD 500 per bp per quarter); variation margin without interest on balances or initial margin.
- Buffer target: worst cumulative 20-day outflow of one short contract; 95% EWMA rule (decay 0.94) and LightGBM quantile model trained on data before each test year (2024–2026).

## Suggested commit plan

1. `sofr-fed-funds-futures-desk: add SOFR and fed funds futures strips and OIS trades`
2. `sofr-fed-funds-futures-desk: add implied monthly path and SOFR–fed funds spread`
3. `sofr-fed-funds-futures-desk: compare futures with OIS forwards and the convexity adjustment`
4. `sofr-fed-funds-futures-desk: add strip hedge and margin history`
5. `sofr-fed-funds-futures-desk: add margin buffer models, charts and narrative`

## References

**Finance and regulation**

- Gupta, A., & Subrahmanyam, M. G. (2000). An empirical examination of the convexity bias in the pricing of interest rate swaps. *Journal of Financial Economics, 55*(2), 239–279. https://doi.org/10.1016/S0304-405X(99)00051-3
- Heitfield, E., & Park, Y.-H. (2019). *Inferring term rates from SOFR futures prices* (Finance and Economics Discussion Series 2019-014). Board of Governors of the Federal Reserve System. https://doi.org/10.17016/FEDS.2019.014
- Ho, T. S. Y., & Lee, S.-B. (1986). Term structure movements and pricing interest rate contingent claims. *The Journal of Finance, 41*(5), 1011–1029. https://doi.org/10.1111/j.1540-6261.1986.tb02528.x
- Kuttner, K. N. (2001). Monetary policy surprises and interest rates: Evidence from the Fed funds futures market. *Journal of Monetary Economics, 47*(3), 523–544. https://doi.org/10.1016/S0304-3932(01)00055-1
- J.P. Morgan/Reuters. (1996). *RiskMetrics: Technical document* (4th ed.). Morgan Guaranty Trust Company.

**Machine learning and deep learning**

- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*, 3146–3154.
- Koenker, R., & Bassett, G. (1978). Regression quantiles. *Econometrica, 46*(1), 33–50. https://doi.org/10.2307/1913643
