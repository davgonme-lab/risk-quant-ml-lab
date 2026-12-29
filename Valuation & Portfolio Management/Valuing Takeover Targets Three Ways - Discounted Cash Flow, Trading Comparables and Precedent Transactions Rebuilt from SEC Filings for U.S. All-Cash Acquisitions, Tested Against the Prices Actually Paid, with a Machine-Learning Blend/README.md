# Valuing Takeover Targets Three Ways: Discounted Cash Flow, Trading Comparables and Precedent Transactions Rebuilt from SEC Filings for U.S. All-Cash Acquisitions, Tested Against the Prices Actually Paid, with a Machine-Learning Blend

Every acquisition pitch book shows a "football field": the range of values for the target from a discounted cash flow (DCF), from the multiples at which similar companies trade, and from the multiples paid in earlier deals. The three methods rarely agree, and the price finally paid usually sits above most of them. This notebook builds the three valuations for about 500 U.S. public companies acquired for cash since 2012, using only what was public before the deal, and measures how close each one came to the price the buyer paid.

**What it does.**

1. It reads every definitive merger proxy (form DEFM14A) filed with the SEC from 2012 to 2025 and extracts the cash price per share. It keeps the deals paid entirely in cash, without stock or contingent value rights.
2. For each target it takes the last annual financials filed before the proxy from SEC XBRL data: revenue, EBIT, depreciation, cash flow, capital expenditure, debt, cash and shares. From them it computes the **deal enterprise value**: price × shares + debt − cash.
3. It values each target three ways:
   - a **DCF** of free cash flow to the firm, with a growth fade and a WACC from industry betas;
   - **trading comparables:** the EV/EBITDA and EV/revenue multiples of listed companies in the same industry at the previous year-end, rebuilt from XBRL frames and month-end prices;
   - **precedent transactions:** the median multiples paid in earlier cash deals in the same industry over the previous three years.
4. It measures each method's error against the price paid. Then it trains a **machine-learning blend** (ridge regression and LightGBM) that combines the methods with company features, trained on 2012–2019 deals and tested on 2020–2025.
5. It draws the football field for one well-known deal.

**Data.** SEC EDGAR full-text index and merger proxies (DEFM14A), SEC XBRL company facts and frames, SEC company tickers and submissions (industry codes); month-end prices from Yahoo Finance; 10-year Treasury yield (FRED).

**Methods.** Text extraction of deal terms with regular expressions, XBRL point-in-time financials, enterprise value bridge, FCFF DCF with Gordon terminal value, CAPM-based WACC with industry betas, industry-median trading and transaction multiples, log valuation errors, ridge regression and LightGBM, and SHAP.

**Key output.** The deal database; each method's median error, bias and hit rate within ±20% of the price paid; the out-of-time accuracy of the blend; and a football field.

---

## Why it matters

Every pitch book shows a football field of DCF, trading comparables and precedent transactions. Rebuilt only from public SEC data for 505 U.S. companies acquired for cash from 2012 to 2025, trading comps on EBITDA value the median target 28% below the price paid (a premium of about 39%), precedent EBITDA multiples are almost unbiased and the most accurate (median miss 58%, within ±20% in one deal in five), and a DCF from reported numbers is a floor, 44% below. Out of time, a ridge blend anchored on the average of methods cuts the median miss from 75% to 62%; LightGBM, with 325 training deals, does not help.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (10-year Treasury yield) and `SEC_USER_AGENT` (a name and contact the SEC asks automated clients to send).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 hours the first time (merger proxies, company facts and submissions are downloaded from the SEC at under 10 requests a second), under a minute afterwards).

## Data sources

| Data | Source |
|---|---|
| SEC EDGAR full index and DEFM14A merger proxies | https://www.sec.gov/Archives/edgar/full-index/ |
| SEC XBRL company facts, frames, submissions and company tickers | https://www.sec.gov/edgar/sec-api-documentation |
| Month-end prices (Yahoo Finance) | https://finance.yahoo.com/ |
| 10-year Treasury yield (FRED) | https://fred.stlouisfed.org/series/DGS10 |

## Outputs (`outputs/`)

- `01_takeover_valuation.png`
- `blend_out_of_time.csv`
- `blend_shap.csv`
- `dashboard.html`
- `dashboard.png`
- `deal_valuations.csv`
- `football_field.csv`
- `method_errors.csv`

## Key assumptions

- All-cash deals only; price per share from the proxy summary, ignoring worked examples; non-financial targets with revenue of at least \$50 million and deal EV between 0.1x and 30x revenue.
- Deal EV = price × cover-page shares + debt − cash, from the last annual report filed at least 45 days before the proxy.
- Comps: median multiple of listed peers in the same 3-digit (else 2-digit) SIC at the previous year-end; precedents: median multiple of cash deals in the same 2-digit SIC over the previous three years.
- DCF: last margin, growth faded to 2.5% over five years, WACC from CAPM with industry betas and a 5.5% equity risk premium, new investment earning its cost of capital.
- Blend trained on 2012–2019 deals, tested on 2020–2025; target = log(deal EV / geometric mean of available methods).

## Suggested commit plan

1. `takeover-valuation-three-methods: add DEFM14A deal extraction and target financials from XBRL`
2. `takeover-valuation-three-methods: add trading comparables and industry betas from XBRL frames and prices`
3. `takeover-valuation-three-methods: add DCF, comps and precedent valuations and their errors`
4. `takeover-valuation-three-methods: add out-of-time ridge and LightGBM blend with SHAP`
5. `takeover-valuation-three-methods: add football field, charts, dashboard and narrative`

## References

### Finance and regulation

- Kaplan, S. N., & Ruback, R. S. (1995). The valuation of cash flow forecasts: An empirical analysis. *The Journal of Finance, 50*(4), 1059–1093. https://doi.org/10.1111/j.1540-6261.1995.tb04050.x
- Gilson, S. C., Hotchkiss, E. S., & Ruback, R. S. (2000). Valuation of bankrupt firms. *Review of Financial Studies, 13*(1), 43–74. https://doi.org/10.1093/rfs/13.1.43
- Alford, A. W. (1992). The effect of the set of comparable firms on the accuracy of the price-earnings valuation method. *Journal of Accounting Research, 30*(1), 94–108. https://doi.org/10.2307/2491093
- Liu, J., Nissim, D., & Thomas, J. (2002). Equity valuation using multiples. *Journal of Accounting Research, 40*(1), 135–172. https://doi.org/10.1111/1475-679X.00042
- Bhojraj, S., & Lee, C. M. C. (2002). Who is my peer? A valuation-based approach to the selection of comparable firms. *Journal of Accounting Research, 40*(2), 407–439. https://doi.org/10.1111/1475-679X.00054
- Betton, S., Eckbo, B. E., & Thorburn, K. S. (2008). Corporate takeovers. In B. E. Eckbo (Ed.), *Handbook of empirical corporate finance* (Vol. 2, pp. 291–429). Elsevier. https://doi.org/10.1016/B978-0-444-53265-7.50007-X
- U.S. Securities and Exchange Commission. (2026). *EDGAR full index, XBRL company facts and frames APIs* [Data set]. https://www.sec.gov/edgar/sec-api-documentation

### Machine learning and deep learning

- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/8a20a8621978632d76c43dfd28b67767-Abstract.html
