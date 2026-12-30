# Cash Flow Analysis from Public Filings: Direct-Method Operating Cash Flow Rebuilt from the Indirect Statement, Free Cash Flow to the Firm and to Equity, the Persistence of Accruals, and Cash-Flow Forecasts with Gradient Boosting

Earnings are an opinion; cash is a fact. The CFA curriculum's cash-flow readings cover four tools, all applied here to every U.S. listed company that reports the inputs in XBRL:

1. **Direct vs indirect operating cash flow.** Almost all U.S. companies report operating cash flow (CFO) by the indirect method (net income plus adjustments). The **direct** view (cash collected from customers, paid to suppliers and employees, paid in interest and taxes) can be reconstructed from the income statement and the working-capital changes in the cash-flow statement.
2. **Free cash flow to the firm and to equity.** FCFF = CFO + after-tax interest paid − capital expenditure; FCFE = CFO − capital expenditure + net borrowing. These are the cash flows a DCF discounts.
3. **Cash conversion and accruals.** CFO / net income, and total accruals = (net income − CFO) / average assets.
4. **The accrual anomaly.** Sloan (1996) showed that the accrual part of earnings is less persistent than the cash part: a company whose profits come from accruals will, on average, see them fall. The notebook re-estimates that persistence and asks whether machine learning forecasts next year's cash flows better than persistence or the classic regression.

**Data.** SEC XBRL frames API (cash-flow statement, income statement and balance sheet items of every filer, 2009–2025); SEC Financial Statement Data Sets (industry codes).

**Methods.** Direct-method reconstruction from indirect cash flows, FCFF and FCFE, cash conversion, total accruals, Sloan persistence regressions, persistence, accrual-weighted and LightGBM forecasts of next year's CFO and FCF, rolling out-of-sample evaluation.

**Key output.** How well the direct reconstruction matches reported CFO; FCFF, FCFE and cash conversion by sector; the persistence of cash and accrual earnings; and the accuracy of each cash-flow forecast.

---

## Why it matters

Operating cash flow of about 3,900 U.S. non-financial companies (2010–2025) is decomposed with XBRL data. The direct method rebuilt from the income statement and working-capital changes lands within 5% of revenue of reported CFO for 58% of companies; in aggregate, USD 3.5 trillion collected from customers became USD 497 billion of operating cash in fiscal 2024. Free cash flow to the firm ranges from 15% of revenue in software to 4–5% in retail and utilities. Accruals are much less persistent than cash flows (coefficients 0.44 vs 0.70 for next earnings, 0.06 vs 0.64 for next CFO), and LightGBM forecasts next year's CFO and FCFF 12–13% more accurately than persistence.

## How to run

1. `conda activate quant-risk`. Put `SEC_USER_AGENT` and `FRED_API_KEY` in `.env` (the FRED key is required by the shared setup cell).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 7 minutes on the first run (SEC downloads), 1 minute afterwards).

## Data sources

| Data | Source |
|---|---|
| SEC XBRL frames API and Financial Statement Data Sets | https://www.sec.gov/edgar/sec-api-documentation |

## Outputs (`outputs/`)

- `01_cash_flow_analysis.png`
- `accrual_persistence.csv`
- `aggregate_direct_statement.csv`
- `cash_flow_by_sector.csv`
- `cash_flow_forecasts.csv`
- `dashboard.html`
- `dashboard.png`
- `direct_method_reconciliation.csv`

## Key assumptions

- Non-financial companies with revenue above USD 100 m; direct CFO = revenue − Δreceivables − (cost of sales + Δinventories − Δpayables) − (SG&A − share-based compensation) − interest paid − taxes paid.
- FCFF = CFO + interest paid × (1 − tax rate) − capital expenditure on PP&E; FCFE = CFO − capex + debt issued − debt repaid; accruals = (net income − CFO) / average assets.
- Forecasts of next year's CFO and FCFF / assets for 2014–2025 trained only on earlier outcomes: persistence, Sloan regression and LightGBM.

## Suggested commit plan

1. `cash-flow-analysis-accruals: add XBRL cash-flow, income-statement and balance-sheet items`
2. `cash-flow-analysis-accruals: add direct-method reconstruction and reconciliation`
3. `cash-flow-analysis-accruals: add FCFF, FCFE, cash conversion and accruals by sector`
4. `cash-flow-analysis-accruals: add accrual persistence and cash-flow forecasts`
5. `cash-flow-analysis-accruals: add charts, dashboard and narrative`

## References

- U.S. Securities and Exchange Commission. XBRL frames API and Financial Statement Data Sets. https://www.sec.gov/edgar/sec-api-documentation
- CFA Institute. *CFA Program Curriculum Level I*, Financial Statement Analysis: Understanding Cash Flow Statements; Analyzing Statements of Cash Flows.
- Sloan, R. G. (1996). Do stock prices fully reflect information in accruals and cash flows about future earnings? *The Accounting Review*, 71(3), 289–315.
- Dechow, P. M., Kothari, S. P., & Watts, R. L. (1998). The relation between earnings and cash flows. *Journal of Accounting and Economics*, 25(2), 133–168.
- Richardson, S. A., Sloan, R. G., Soliman, M. T., & Tuna, İ. (2005). Accrual reliability, earnings persistence and stock prices. *Journal of Accounting and Economics*, 39(3), 437–485.
- Hribar, P., & Collins, D. W. (2002). Errors in estimating accruals: Implications for empirical research. *Journal of Accounting Research*, 40(1), 105–134.
