# Open Interest and Positioning in U.S. Futures: Commitments of Traders since 2010 for 23 Markets, K-Means Positioning Regimes, k-Nearest-Neighbour Analogues and a GRU Forecasting Returns and Open Interest

Every Friday the U.S. Commodity Futures Trading Commission (CFTC) publishes the **Commitments of Traders** (COT): for each futures market, the open interest (contracts outstanding) as of Tuesday and how it splits between types of traders. In commodities the report separates producers and merchants (hedgers), swap dealers and **managed money** (hedge funds and commodity trading advisers). In financial futures it separates dealers, asset managers and **leveraged funds**. Traders watch it for crowding: when speculators are already very long, who is left to buy?

This notebook tests what the report can and cannot tell:

- **The data**: weekly positions for 15 commodity and 8 financial futures markets since 2010, matched to weekly returns of the front contracts.
- **What drives open interest**: how it moves with prices, volatility and speculative positioning.
- **K-means positioning regimes**: market-weeks clustered on speculative positioning, its change, open-interest growth, past returns and volatility, and the returns that followed each regime.
- **Forecasting**: next four weeks' return and open-interest change, predicted with k-nearest-neighbour **analogues** (find the most similar past weeks), ridge regression, LightGBM and a **GRU recurrent network** that reads the last 12 weeks, against naive baselines. Models are trained on 2010–2018 and tested on 2020–2026.

**Data.** CFTC Commitments of Traders, Disaggregated (commodities) and Traders in Financial Futures (financials) reports, via the CFTC public reporting API; Yahoo Finance (continuous front-month futures prices).

**Methods.** Positioning indices and z-scores, K-means with silhouette selection, k-nearest-neighbour regression, ridge, LightGBM, gated recurrent units (PyTorch), out-of-time R², directional accuracy and rank correlation.

**Key output.** Positioning and open interest by market since 2010; the positioning regimes and their forward returns; and how much of the next month's return and open-interest change any model can predict.

---

## Why it matters

Across 23 U.S. futures markets from 2010 to 2026, speculators' positions follow prices (median correlation of the four-week change with the four-week return 0.42) and hedgers mirror them (−0.67). K-means positioning regimes do not keep their forward returns out of sample, and no model, from ridge to a GRU, forecasts four-week returns better than zero. The change in open interest is modestly predictable: a GRU reaches an R² of 0.09 and a cross-market rank correlation of 0.28 in 2020–2026.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` in `.env` (required by the shared setup cell); the CFTC API and Yahoo Finance need no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 3 minutes).

## Data sources

| Data | Source |
|---|---|
| CFTC Commitments of Traders, Disaggregated and Traders in Financial Futures (public reporting API) | https://publicreporting.cftc.gov/ |
| Yahoo Finance (continuous front-month futures) | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_cot_overview.png`
- `contemporaneous_correlations.csv`
- `cot_panel.csv`
- `dashboard.html`
- `dashboard.png`
- `forecasts_out_of_time.csv`
- `positioning_regimes.csv`

## Key assumptions

- 15 commodity markets (Disaggregated report, managed money vs producers/merchants) and 8 financial markets (TFF report, leveraged funds vs asset managers and dealers); futures-only positions; weekly since January 2010.
- Features for week t use only the report published on Friday t (positions as of Tuesday); targets are the return and the log change in open interest over the next four weeks; speculative positioning as % of open interest and its 3-year z-score.
- K-means with k chosen by silhouette between 3 and 7; models trained on 2010–2018 and tested on 2020–2026; GRU on 12-week sequences averaged over five seeds; k-NN analogues on standardised features.

## Suggested commit plan

1. `cot-positioning-open-interest: add CFTC COT data for 23 markets and futures prices`
2. `cot-positioning-open-interest: add positioning features and correlations`
3. `cot-positioning-open-interest: add K-means positioning regimes`
4. `cot-positioning-open-interest: add ridge, LightGBM, k-NN and GRU forecasts`
5. `cot-positioning-open-interest: add charts, dashboard and narrative`

## References

- U.S. Commodity Futures Trading Commission. *Commitments of Traders* (Disaggregated and Traders in Financial Futures reports), Public Reporting Environment. https://publicreporting.cftc.gov/
- Bessembinder, H., & Seguin, P. J. (1993). Price volatility, trading volume, and market depth: Evidence from futures markets. *Journal of Financial and Quantitative Analysis*, 28(1), 21–39.
- de Roon, F. A., Nijman, T. E., & Veld, C. (2000). Hedging pressure effects in futures markets. *Journal of Finance*, 55(3), 1437–1456.
- Hong, H., & Yogo, M. (2012). What does futures market interest tell us about the macroeconomy and asset prices? *Journal of Financial Economics*, 105(3), 473–490.
- Kang, W., Rouwenhorst, K. G., & Tang, K. (2020). A tale of two premiums: The role of hedgers and speculators in commodity futures markets. *Journal of Finance*, 75(1), 377–417.
- Lloyd, S. (1982). Least squares quantization in PCM. *IEEE Transactions on Information Theory*, 28(2), 129–137.
- Cho, K., van Merriënboer, B., Gulcehre, C., Bahdanau, D., Bougares, F., Schwenk, H., & Bengio, Y. (2014). Learning phrase representations using RNN encoder–decoder for statistical machine translation. In *Proceedings of EMNLP 2014*.
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. In *Advances in Neural Information Processing Systems 30*.
