# Said versus Emitted in R: Climate Language and Targets in the 10-Ks of S&P 500 Emitters against EPA-Reported Facility Emissions, Required versus Realised Reduction Rates, and Whether Words Predict the Cuts

Companies say a great deal about climate change in their annual reports: risks, strategies, **net-zero pledges** and percentage targets for cutting emissions. Investors and supervisors increasingly ask whether those words are backed by action, and the U.S. has an unusually good check for the largest industrial emitters: the EPA's **Greenhouse Gas Reporting Program (GHGRP)**, which publishes the emissions of every large facility every year, together with its parent companies.

This notebook, written in **R** (data.table, httr2, stringr, ggplot2, ranger), puts the two sides together for S&P 500 companies that own GHGRP facilities:

1. **emitted**: facility emissions since 2011 aggregated to parent companies by ownership share, and matched to S&P 500 members by name;
2. **said**: the climate vocabulary of each company's 10-K for fiscal 2019 and for the latest year, net-zero mentions, and **quantified targets** (percentage cuts and target years) extracted with regular expressions;
3. **said versus emitted**: did companies that talked more, or committed in 2019, cut more by the latest EPA year? Are they on track for the reduction rate their own targets imply?
4. **machine learning**: do text features predict emission changes beyond sector and past trend (random forests with cross-validation)?

**Data.** EPA Envirofacts (GHGRP facility table and sector emissions); iShares Core S&P 500 ETF holdings; SEC EDGAR (company tickers, submissions API and 10-K primary documents).

**Methods.** Ownership-weighted aggregation; name normalisation and edit-distance matching; dictionary and regular-expression text measures; required versus realised compound reduction rates; OLS with robust errors; random forests (regression and classification) with cross-validation, AUC and permutation importance.

**Key output.** Matched emitters and their emission paths; climate-language intensity in 2019 and now; extracted targets; emission changes by commitment group; on-track share; regression and random-forest results.

---

## Why it matters

Climate language in annual reports has exploded, but are the words backed by emission cuts? Matching EPA facility emissions to 85 large S&P 500 emitters shows that net-zero mentions in their 10-Ks rose from 9% to 47% between fiscal 2019 and the latest filing, while quantified company targets barely moved (18% to 21%). Companies that committed early cut more in raw terms, but not once sector and past trends are controlled for; only 2 of 18 companies with targets are on track on U.S. Scope 1 emissions, both through divestments; and text features do not help a random forest predict who cuts.

## How to run

1. Install R 4.3 or later once, then, from an R console, the packages and the Jupyter kernel: `install.packages(c("data.table", "ggplot2", "httr2", "jsonlite", "stringr", "sandwich", "lmtest", "ranger", "patchwork", "scales", "IRkernel"))` and `IRkernel::installspec()`.
2. `.env` at the repository root needs `FRED_API_KEY` and `SEC_USER_AGENT` (your name and email, required by the SEC).
3. Open the notebook in Jupyter, choose the **R** kernel, **Run All** (about 25 minutes the first time (EPA tables and 170 10-K documents); a few minutes with cached data).

## Data sources

| Data | Source |
|---|---|
| EPA Envirofacts: GHGRP facility table and sector emissions | https://data.epa.gov/efservice/ |
| iShares Core S&P 500 ETF (IVV) holdings: current S&P 500 members | https://www.ishares.com/us/products/239726/ |
| SEC EDGAR: company tickers, submissions API and 10-K documents | https://www.sec.gov/edgar |

## Outputs (`outputs/`)

- `01_said_versus_emitted.png`
- `dashboard.png`
- `emission_change_by_statement.csv`
- `matched_emitters.csv`
- `random_forest_fit.csv`
- `reduction_regression.csv`
- `targets_on_track.csv`
- `tenk_text_features.csv`

## Key assumptions

- GHGRP Scope 1 emissions excluding fuel and gas suppliers, attributed to parents by reported ownership shares and matched to S&P 500 members by normalised names (exact, edit-distance similarity ≥ 0.94 for long names, or multi-word prefix); companies with at least 100,000 t in 2019; comparison 2019 → latest EPA year.
- 10-K text for the fiscal-2019 report and the latest one: climate-term dictionary per 10,000 words, net-zero mentions, and company-level targets extracted when one sentence states the company's own goal with a forward-looking reduction verb, an emissions word, a percentage and a later target year (base year from the sentence or 2019); required rate = 1 − (1 − p)^(1/(T − base)).
- OLS of the realised annual reduction rate on 2019 text measures with sector (small sectors pooled), size and 2011–2019 trend, HC1 errors; random forests (500 trees) with and without text features, five-fold cross-validation repeated five times, R² and AUC for a cut of at least 10%.

## Suggested commit plan

1. `said-versus-emitted: add EPA GHGRP emissions by parent company`
2. `said-versus-emitted: add matching of EPA parents to S&P 500 members`
3. `said-versus-emitted: add 10-K text measures and target extraction`
4. `said-versus-emitted: add said-versus-emitted comparison and on-track test`
5. `said-versus-emitted: add random forests, charts and narrative`

## References

- U.S. Environmental Protection Agency. *Greenhouse Gas Reporting Program (GHGRP), Envirofacts data service: facility and sector emission tables.* data.epa.gov.
- U.S. Environmental Protection Agency. *40 CFR Part 98, Mandatory Greenhouse Gas Reporting.*
- BlackRock iShares. *iShares Core S&P 500 ETF (IVV): holdings file.*
- U.S. Securities and Exchange Commission. *EDGAR company tickers file, submissions API and 10-K filings.* sec.gov.
- U.S. Securities and Exchange Commission (2010). *Commission Guidance Regarding Disclosure Related to Climate Change*, Release No. 33-9106.
- Science Based Targets initiative (2021). *SBTi Corporate Net-Zero Standard.*
- Task Force on Climate-related Financial Disclosures (2017). *Recommendations of the Task Force on Climate-related Financial Disclosures.*
- Bolton, P., and M. Kacperczyk (2021). Do investors care about carbon risk? *Journal of Financial Economics*, 142(2), 517–549.
- Bingler, J. A., M. Kraus, M. Leippold and N. Webersinke (2022). Cheap talk and cherry-picking: what ClimateBert has to say on corporate climate risk disclosures. *Finance Research Letters*, 47, 102776.
- Sautner, Z., L. van Lent, G. Vilkov and R. Zhang (2023). Firm-level climate change exposure. *Journal of Finance*, 78(3), 1449–1498.
- Loughran, T., and B. McDonald (2011). When is a liability not a liability? Textual analysis, dictionaries, and 10-Ks. *Journal of Finance*, 66(1), 35–65.
- Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5–32.
- Wright, M. N., and A. Ziegler (2017). ranger: a fast implementation of random forests for high dimensional data in C++ and R. *Journal of Statistical Software*, 77(1), 1–17.
