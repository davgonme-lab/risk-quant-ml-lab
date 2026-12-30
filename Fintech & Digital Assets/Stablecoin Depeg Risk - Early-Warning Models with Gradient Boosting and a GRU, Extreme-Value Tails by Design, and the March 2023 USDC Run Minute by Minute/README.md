# Stablecoin Depeg Risk: Early-Warning Models with Gradient Boosting and a GRU, Extreme-Value Tails by Design, and the March 2023 USDC Run Minute by Minute

A stablecoin promises to be worth one dollar, and most of the time it is. But in March 2023 USDC fell to 88 cents in a weekend when its issuer's bank failed, and TerraUSD lost almost all its value in 2022. Exchanges, DeFi protocols and corporate treasuries that hold stablecoins as cash need to know which ones can break, and how early the warning signs appear. This notebook builds that early-warning system.

**What it does.** It follows 14 U.S.-dollar stablecoins since 2019, covering three designs:

- **fiat-backed**: USDT, USDC, BUSD, TUSD, USDP, GUSD, FDUSD, PYUSD, RLUSD;
- **crypto-collateralised**: DAI, LUSD;
- **algorithmic or partly algorithmic**: FRAX, USDD, and TerraUSD (UST, now USTC).

It measures how far each trades from $1 and builds early-warning models that estimate, on a calm day, the probability that the coin **closes below $0.99 within the next seven days**: a logistic regression, LightGBM and a GRU that reads the last 30 days.

It then fits **extreme-value (generalised Pareto) tails** to each coin's deviations to compare designs. Finally, it replays the **USDC depeg of 10–13 March 2023**, after Silicon Valley Bank failed with $3.3 billion of Circle's reserves, from one-minute Binance data.

**Data.** Yahoo Finance (daily stablecoin, BTC and ETH prices and volumes; the 13-week T-bill yield `^IRX`), DefiLlama (total DeFi TVL and each coin's circulating supply) and Binance public data (USDC/USDT one-minute klines).

**Methods.** Downside depeg events defined on calm days, a time-ordered train / validation / test split, class-weighted LightGBM with an explicit early-stopping metric and a Keras GRU over 30-day sequences.

The models are scored on AUC, PR-AUC, Brier score and lead time per episode, and the tails with peaks-over-threshold GPD fits and return levels.

---

## Why it matters

Fourteen U.S.-dollar stablecoins since 2019 are compared by design (fiat-backed, crypto-collateralised, algorithmic). An early-warning model for closes below $0.99 within seven days (LightGBM, PR-AUC 0.13 against a 1.3% base rate) warns ahead of 46% of 2023–2026 episodes, but a one-line persistence rule ranks days as well. The depegs that mattered, USDC after Silicon Valley Bank and TUSD in 2024, left no trace in market data beforehand. Generalised Pareto tails put the one-in-a-year discount at 52–72 bp for large fiat-backed coins against 150–460 bp for DAI, LUSD, FRAX and USDD. One-minute data replay USDC's fall to $0.88.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (setup only).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 3 minutes).

## Data sources

| Data | Source |
|---|---|
| Stablecoin, BTC, ETH and T-bill prices (Yahoo Finance) | https://finance.yahoo.com |
| DeFi TVL and stablecoin supply (DefiLlama) | https://defillama.com |
| USDC/USDT one-minute klines (Binance public data) | https://data.binance.vision |

## Outputs (`outputs/`)

- `01_stablecoin_depeg_risk.png`
- `coins_summary.csv`
- `dashboard.html`
- `dashboard.png`
- `gpd_tails_by_coin.csv`
- `model_scores_test.csv`
- `test_depeg_episodes.csv`
- `usdc_march_2023_run.csv`

## Key assumptions

- Depeg = close below $0.99 (downside only); predicted on calm days (close ≥ $0.995); horizon seven days.
- Train 2019–June 2022, validation July–December 2022, test 2023 onward; TerraUSD dropped 30 days after its collapse.
- GPD fitted to downside deviations above 20 bp; return level for 365 days.

## Suggested commit plan

1. `stablecoin-depeg-risk: add stablecoin prices, supply, TVL and downside depeg events`
2. `stablecoin-depeg-risk: add logistic, LightGBM and Keras GRU early-warning models with episode lead times`
3. `stablecoin-depeg-risk: add GPD tails by design, the March 2023 USDC replay and dashboard`

## References

### Finance and regulation

- Diamond, D. W., & Dybvig, P. H. (1983). Bank runs, deposit insurance, and liquidity. *Journal of Political Economy, 91*(3), 401–419. https://doi.org/10.1086/261155
- Gorton, G. B., & Zhang, J. (2023). Taming wildcat stablecoins. *University of Chicago Law Review, 90*(3), 909–971. https://doi.org/10.2139/ssrn.3888752
- Liu, J., Makarov, I., & Schoar, A. (2023). *Anatomy of a run: The Terra Luna crash* (NBER Working Paper No. 31160). National Bureau of Economic Research. https://doi.org/10.3386/w31160
- Embrechts, P., Klüppelberg, C., & Mikosch, T. (1997). *Modelling extremal events for insurance and finance*. Springer. https://doi.org/10.1007/978-3-642-33483-2
- Lyons, R. K., & Viswanath-Natraj, G. (2023). What keeps stablecoins stable? *Journal of International Money and Finance, 131*, 102777. https://doi.org/10.1016/j.jimonfin.2022.102777

### Machine learning and deep learning

- Cho, K., van Merriënboer, B., Gulcehre, C., Bougares, F., Schwenk, H., & Bengio, Y. (2014). Learning phrase representations using RNN encoder–decoder for statistical machine translation. In *Proceedings of EMNLP 2014*. https://doi.org/10.3115/v1/D14-1179
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html
- Saito, T., & Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. *PLOS ONE, 10*(3), e0118432. https://doi.org/10.1371/journal.pone.0118432
