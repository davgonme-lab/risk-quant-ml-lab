# Sources and Uses of Funds of S&P 500 Companies: Cash-Flow Statements from SEC Filings since 2009, K-Means Financing Archetypes, and a GRU Recurrent Network Forecasting Next Year's Mix against Persistence, Ridge and LightGBM

Every year a company raises money from a few **sources**: cash from operations, new debt, new shares, asset sales, or its own cash pile. It spends that money on a few **uses**: capital expenditure, acquisitions, dividends, buybacks, debt repayment, or adding to cash. The statement of sources and uses is the oldest tool of corporate finance. It shows at a glance whether a company is investing, consolidating, returning cash or refinancing, and lenders and analysts read it before any ratio.

This notebook builds it for the non-financial companies of the S&P 500 from their 10-K cash-flow statements, and uses machine learning in two ways:

- **K-means clustering** groups company-years by their mix of sources and uses into financing **archetypes**, without labels, and measures how often companies switch between them.
- **Forecasting next year's mix of uses.** A **GRU recurrent network** reads each company's last five years and predicts the shares of capex, acquisitions, dividends, buybacks, debt repayment and cash accumulation next year. It is compared with persistence (next year = this year), a three-year average, ridge regression and LightGBM, trained up to fiscal 2019 and tested on 2021–2025.

**Data.** SEC EDGAR XBRL company facts (10-K cash-flow statements as first filed, total assets); iShares Core S&P 500 ETF holdings (constituents and sectors).

**Methods.** Sources-and-uses accounting from XBRL cash-flow elements, compositional shares, K-means with silhouette selection, transition matrices, persistence and moving-average baselines, ridge regression, LightGBM, gated recurrent unit (GRU) networks with a softmax output and cross-entropy loss, total-variation distance, out-of-time testing.

**Key output.** Aggregate sources and uses of S&P 500 companies since 2009; the financing archetypes and their persistence; each company's current archetype; and how predictable next year's capital allocation is.

---

## Why it matters

Cash-flow statements of 390 non-financial S&P 500 companies show capex passing USD 1 trillion in 2025, five companies accounting for most of the increase, after buybacks peaked at USD 732 bn in 2022 and companies hoarded USD 451 bn of borrowed cash in 2020. K-means finds five financing archetypes: buyback returners, refinancers, cash accumulators, capex investors and acquirers. Investors and buyback returners keep their policy about 60% of the time and acquirers only 18%. A GRU and LightGBM forecast next year's mix of uses only about 9% better than persistence.

## How to run

1. `conda activate quant-risk`. `.env` needs `SEC_USER_AGENT` in `.env` (and `FRED_API_KEY`, required by the shared setup cell); iShares needs no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 1 minute with cached data; the first SEC download takes about 5 minutes).

## Data sources

| Data | Source |
|---|---|
| SEC EDGAR XBRL company facts API (10-K cash-flow statements, total assets) | https://www.sec.gov/edgar/sec-api-documentation |
| iShares Core S&P 500 ETF holdings (constituents and sectors) | https://www.ishares.com/us/products/239726/ |

## Outputs (`outputs/`)

- `01_sources_uses_overview.png`
- `aggregate_sources_uses_usd_bn.csv`
- `archetype_profiles.csv`
- `archetype_transitions.csv`
- `dashboard.html`
- `dashboard.png`
- `forecast_accuracy_out_of_time.csv`
- `forecast_error_by_use.csv`
- `sources_uses_company_years.csv`

## Key assumptions

- Today's S&P 500 members excluding financials and real estate; 10-K values as first filed; the first available element in a fixed priority list for each cash-flow item; net short-term borrowing split into a source or a use by sign; negative operating cash flow counted as a use.
- Shares of total sources and total uses as clustering features; K-means with 50 starts, k chosen by silhouette between 4 and 7.
- Forecast target: next year's seven use shares; features: up to five past years of shares and scale plus sector; models trained on targets to fiscal 2019, tested on 2021–2025; GRU averaged over five seeds with early stopping.

## Suggested commit plan

1. `sources-uses-of-funds: add S&P 500 universe and SEC cash-flow facts`
2. `sources-uses-of-funds: add sources and uses of funds`
3. `sources-uses-of-funds: add K-means archetypes and transitions`
4. `sources-uses-of-funds: add forecasting baselines, LightGBM and GRU`
5. `sources-uses-of-funds: add charts, dashboard and narrative`

## References

- Brealey, R. A., Myers, S. C., & Allen, F. (2022). *Principles of Corporate Finance* (14th ed.). McGraw-Hill. (Chapters on financial analysis and payout policy.)
- Myers, S. C., & Majluf, N. S. (1984). Corporate financing and investment decisions when firms have information that investors do not have. *Journal of Financial Economics*, 13(2), 187–221.
- Lintner, J. (1956). Distribution of incomes of corporations among dividends, retained earnings, and taxes. *American Economic Review*, 46(2), 97–113.
- Grullon, G., & Michaely, R. (2002). Dividends, share repurchases, and the substitution hypothesis. *Journal of Finance*, 57(4), 1649–1684.
- MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations. In *Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics and Probability* (Vol. 1, pp. 281–297).
- Rousseeuw, P. J. (1987). Silhouettes: A graphical aid to the interpretation and validation of cluster analysis. *Journal of Computational and Applied Mathematics*, 20, 53–65.
- Cho, K., van Merriënboer, B., Gulcehre, C., Bahdanau, D., Bougares, F., Schwenk, H., & Bengio, Y. (2014). Learning phrase representations using RNN encoder–decoder for statistical machine translation. In *Proceedings of EMNLP 2014* (pp. 1724–1734).
- U.S. Securities and Exchange Commission. *EDGAR XBRL company facts API*. https://www.sec.gov/edgar/sec-api-documentation
- BlackRock iShares. *iShares Core S&P 500 ETF (IVV) holdings*. https://www.ishares.com/us/products/239726/
