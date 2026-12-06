# Pay versus Performance for S&P 500 Chief Executives: Compensation Actually Paid under the SEC's 2023 Rule, How Much Is Stock Price, Company-Selected Measures, Say-on-Pay Votes, and What LightGBM Learns about Pay

Governance is the **G** in ESG, and executive pay is where investors test it most often. Since 2023 the SEC's **pay-versus-performance** rule requires every listed company to report, in its proxy statement and in machine-readable inline XBRL:

- the **summary compensation table (SCT) total** of the chief executive (the principal executive officer, PEO), as before;
- the new **compensation actually paid (CAP)**, which replaces the grant-date value of stock awards with their change in fair value during the year;
- the company's **total shareholder return (TSR)**, the TSR of its peer group, its net income, and one **company-selected measure** that it says links pay to performance most.

Shareholders also cast an advisory **say-on-pay** vote on executive compensation every year; results are filed under item 5.07 of form 8-K.

The notebook:

1. Collects five years of pay-versus-performance data for S&P 500 companies from their proxy statements.
2. Measures how far CAP departs from the SCT and **how much of CAP is simply the share price**.
3. Classifies the **company-selected measures**.
4. Parses **say-on-pay** results and asks which companies get low support.
5. Uses **LightGBM** (with OLS benchmarks and grouped cross-validation) to model CAP and low say-on-pay support, with SHAP explanations.

**Data.** SEC EDGAR: company submissions, inline XBRL instances of DEF 14A proxy statements (pay-versus-performance taxonomy `ecd`), 8-K item 5.07 filings; iShares Core S&P 500 ETF holdings (members and sectors).

**Methods.** XBRL parsing, panel regressions with clustered errors, rank correlations, keyword classification, logistic regression and LightGBM with grouped cross-validation, SHAP.

**Key output.** CAP against SCT pay; the share of CAP explained by TSR; the measures companies choose; say-on-pay support and what predicts dissent.

---

## Why it matters

Since 2023 the SEC requires companies to report compensation actually paid (CAP), which marks executives' equity to market. Parsing the tagged tables of 490 S&P 500 companies shows that CAP swings with the stock market: 1.7 times reported pay in the 2021 rally, below it in 2022 when one CEO in five had negative CAP. CAP rewards peers' returns almost as much as the company's own, earnings and revenue metrics dominate the measures companies say matter most, and say-on-pay support stays near 94% with little link to performance.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` and `SEC_USER_AGENT` (your name and email, required by the SEC).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes with cached data; the first run downloads proxy statements and 8-K filings from EDGAR (about 90 minutes at the SEC's rate limit)).

## Data sources

| Data | Source |
|---|---|
| SEC EDGAR: DEF 14A inline XBRL instances with the pay-versus-performance (ecd) taxonomy | https://www.sec.gov/edgar |
| SEC EDGAR: Form 8-K item 5.07 voting results and the submissions API | https://www.sec.gov/edgar |
| iShares Core S&P 500 ETF (IVV) holdings: current S&P 500 members | https://www.ishares.com/us/products/239726/ |

## Outputs (`outputs/`)

- `01_pay_versus_performance.png`
- `cap_tsr_regressions.csv`
- `company_selected_measures.csv`
- `dashboard.html`
- `dashboard.png`
- `low_support_models.csv`
- `pay_by_year.csv`
- `pay_versus_performance.csv`
- `say_on_pay_votes.csv`

## Key assumptions

- Current S&P 500 members; principal executive officer pay from the pay-versus-performance table of each proxy (amounts summed when a company had several CEOs in a year); annual TSR from the reported cumulative TSR index; ratios winsorised at the 2nd and 98th percentiles.
- CAP/SCT regressed on TSR, relative TSR and net-income growth with year effects and company-clustered errors; say-on-pay support parsed from 8-K item 5.07 and matched to the previous fiscal year; low support defined as below 80%.
- OLS versus LightGBM for CAP/SCT and logistic regression versus LightGBM for low support, five-fold cross-validation grouped by company, SHAP values from LightGBM.

## Suggested commit plan

1. `pay-versus-performance-sp500: add S&P 500 universe and EDGAR proxy XBRL parsing`
2. `pay-versus-performance-sp500: add say-on-pay votes from 8-K filings`
3. `pay-versus-performance-sp500: add CAP versus reported pay and TSR regressions`
4. `pay-versus-performance-sp500: add company-selected measures and say-on-pay analysis`
5. `pay-versus-performance-sp500: add LightGBM models, charts and narrative`

## References

- U.S. Securities and Exchange Commission (2022). *Pay Versus Performance*, Release No. 34-95607 (Item 402(v) of Regulation S-K), and the Executive Compensation Disclosure (ecd) XBRL taxonomy.
- U.S. Securities and Exchange Commission. *EDGAR submissions API, DEF 14A proxy statements and Form 8-K Item 5.07 (submission of matters to a vote of security holders).* sec.gov/edgar.
- Jensen, M. C., and Murphy, K. J. (1990). "Performance Pay and Top-Management Incentives." *Journal of Political Economy*, 98(2), 225–264.
- Core, J. E., Guay, W. R., and Larcker, D. F. (2008). "The Power of the Pen and Executive Compensation." *Journal of Financial Economics*, 88(1), 1–25.
- Ertimur, Y., Ferri, F., and Oesch, D. (2013). "Shareholder Votes and Proxy Advisors: Evidence from Say on Pay." *Journal of Accounting Research*, 51(5), 951–996.
- Edmans, A., Gabaix, X., and Jenter, D. (2017). "Executive Compensation: A Survey of Theory and Evidence." In *Handbook of the Economics of Corporate Governance*, vol. 1, 383–539.
- CFA Institute (2025). *CFA Program Curriculum: Corporate Issuers* (corporate governance, ESG considerations and stakeholder management).
- Ke, G., et al. (2017). "LightGBM: A Highly Efficient Gradient Boosting Decision Tree." *NeurIPS 30*.
- Lundberg, S. M., and Lee, S.-I. (2017). "A Unified Approach to Interpreting Model Predictions." *NeurIPS 30*.
