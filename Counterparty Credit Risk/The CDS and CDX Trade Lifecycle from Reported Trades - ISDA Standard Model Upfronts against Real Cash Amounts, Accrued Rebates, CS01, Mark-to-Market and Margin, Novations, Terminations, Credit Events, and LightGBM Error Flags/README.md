# The CDS and CDX Trade Lifecycle from Reported Trades: ISDA Standard Model Upfronts against Real Cash Amounts, Accrued Rebates, CS01, Mark-to-Market and Margin, Novations, Terminations, Credit Events, and LightGBM Error Flags

A credit default swap moves the credit risk of a company (single-name CDS) or of a basket of 100 or 125 companies (an index such as CDX or iTraxx) from a **protection buyer** to a **protection seller**. Since the 2009 "Big Bang", contracts are standardised: a fixed coupon (100 or 500 bp in North America, 100 or 500 in Europe), quarterly payments on the 20th of March, June, September and December, a **full first coupon** compensated by an **accrued rebate** at the trade, and an **upfront payment** that makes up the difference between the fixed coupon and the market spread, computed with the **ISDA CDS Standard Model**. Then the trade lives: it is confirmed and usually cleared, marked to market and margined every day, may be **novated** to another dealer or **terminated** early, and when a company in the index defaults, an **auction** fixes the recovery and the index notional shrinks by that name's weight.

All these steps follow a practitioner's walk through the OTC credit-derivatives lifecycle (understanding, trade economics, booking and confirmation, lifecycle events, valuation and settlement), and every index trade reported by U.S. persons is published by the DTCC with its coupon, quoted spread or price, notional and the cash upfront. That allows the textbook conventions to be checked against real cash flows.

**What it does.**
1. Downloads 70 business days of DTCC credit derivatives reports (about 200,000 records) and keeps the new trades in the main North American and European indices.
2. Implements the **ISDA CDS Standard Model** (flat hazard rate, standard dates, accrual on default), converts each trade's quoted spread or price into an upfront and an accrued rebate, and compares the result with the **cash amount actually reported**.
3. Builds the daily on-the-run index levels and follows a USD 10 million position through its life: **CS01**, daily **mark-to-market** and **variation margin**, an estimate of **initial margin**, the quarterly coupon and the September **roll**.
4. Counts the **lifecycle events** in the reports (novations, early terminations, clearing, corrections, errors) and reads **index factors** to show how credit events shrink older series, with the settlement of a default through the auction.
5. Trains **LightGBM** to flag new trades that will later be corrected or cancelled as errors, using the reported fields and the gap between the reported cash and the model upfront, and compares it with a logistic regression and simple rules.

**Data.** DTCC public price dissemination (cumulative credit files); FRED (Treasury yields for the dollar discount curve; ICE BofA corporate option-adjusted spreads for the margin estimate); ECB (euro-area AAA spot curve for the euro discount curve).

**Methods.** ISDA CDS Standard Model, IMM date conventions, hazard-rate calibration, CS01 and mark-to-market, historical-simulation initial margin, lifecycle event linking by dissemination identifier, LightGBM and logistic classification.

**Key output.** Model against reported upfronts; index levels and CS01; margin of a position; lifecycle event statistics; index factors; error-flag accuracy.

---

## Why it matters

Standard CDS contracts settle a fixed coupon plus an upfront computed with the ISDA standard model, an accrued rebate, daily margin, novations, terminations and credit events. Checking the model against 54,357 real index trades reported to the DTCC reproduces the cash to within 1 bp for CDX HY and iTraxx Main, measures margin and CS01 of a position from the September roll, reads defaults in index factors, and shows that a LightGBM model flags trades likely to be corrected or cancelled (AUC 0.95) where a simple price rule fails.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env`; DTCC and ECB data need no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 10 minutes the first time (DTCC download), 1 minute afterwards).

## Data sources

| Data | Source |
|---|---|
| DTCC public price dissemination: cumulative credit files | https://pddata.dtcc.com/ |
| FRED: Treasury yields and ICE BofA option-adjusted spreads | https://fred.stlouisfed.org/ |
| ECB Data Portal: euro-area AAA government spot curve | https://data.ecb.europa.eu/ |

## Outputs (`outputs/`)

- `01_cds_lifecycle.png`
- `dashboard.html`
- `dashboard.png`
- `error_flag_models.csv`
- `index_factors.csv`
- `isda_model_vs_reported.csv`
- `lifecycle_events.csv`
- `position_cs01_margin.csv`

## Key assumptions

- ISDA standard model with a flat hazard rate, 40% recovery (CDX IG, iTraxx Main and Crossover), quarterly IMM dates adjusted for weekends, accrual on default and an extra day in the last period.
- Discount curves: Treasury curve for USD and ECB AAA spot curve for EUR, in place of SOFR and €STR swap curves; CDX HY checked through its quoted price.
- Index level = median of on-the-run quotes after removing implausible values; position of 10 million opened at the first day after the roll.
- Initial margin = 99% of 5-day ICE BofA IG or HY OAS changes since 2007, scaled to each index's daily volatility, times CS01 (spread risk only).
- Error labels from later CORR or EROR messages pointing to the trade's dissemination identifier; train on the first two thirds of days, test on the rest except the last ten.

## Suggested commit plan

1. `cds-cdx-lifecycle: add DTCC credit reports and discount curves`
2. `cds-cdx-lifecycle: implement the ISDA standard model and check reported cash`
3. `cds-cdx-lifecycle: add index levels, CS01, margin and coupons of a position`
4. `cds-cdx-lifecycle: add lifecycle events, index factors and default settlement`
5. `cds-cdx-lifecycle: add LightGBM error flags, charts and narrative`

## References

**Credit derivatives**

- Hull, J., & White, A. (2000). Valuing credit default swaps I: No counterparty default risk. *The Journal of Derivatives, 8*(1), 29–40. https://doi.org/10.3905/jod.2000.319115
- International Swaps and Derivatives Association. (2014). *2014 ISDA Credit Derivatives Definitions*. https://www.isda.org/
- International Swaps and Derivatives Association. (2009). *ISDA CDS Standard Model*. https://www.cdsmodel.com/
- O'Kane, D. (2008). *Modelling single-name and multi-name credit derivatives*. Wiley.
- Duffie, D., & Singleton, K. J. (1999). Modeling term structures of defaultable bonds. *The Review of Financial Studies, 12*(4), 687–720. https://doi.org/10.1093/rfs/12.4.687

**Machine learning and deep learning**

- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*, 3146–3154.
