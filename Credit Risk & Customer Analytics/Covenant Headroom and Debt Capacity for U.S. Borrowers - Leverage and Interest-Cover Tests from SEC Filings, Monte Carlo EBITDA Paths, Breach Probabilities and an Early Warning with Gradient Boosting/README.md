# Covenant Headroom and Debt Capacity for U.S. Borrowers: Leverage and Interest-Cover Tests from SEC Filings, Monte Carlo EBITDA Paths, Breach Probabilities and an Early Warning with Gradient Boosting

Bank loans and many private credit facilities carry **maintenance covenants**: financial ratios the borrower must meet every quarter, typically a maximum **net debt / EBITDA** and a minimum **interest cover** (EBITDA / interest). A breach lets lenders re-price, demand repayment or take control of the restructuring, so the distance to the covenant, the **headroom**, is one of the first numbers a credit analyst and a CFO look at. The same logic defines **debt capacity**: how much a company can borrow before a normal bad year pushes it through its covenants.

This notebook measures both for every U.S. company that files XBRL statements with the SEC:

1. **Headroom** today: how far EBITDA could fall before the company breaches a 4.5 × leverage or a 3.0 × interest-cover covenant.
2. **Monte Carlo breach probabilities:** 2,000 EBITDA paths per company, drawn from the company's own EBITDA growth history (shrunk towards the market-wide distribution when the history is short), with today's debt and interest held fixed.
3. **Debt capacity:** the largest net debt that keeps the two-year breach probability below 10%, compared with the debt each company actually carries.
4. **An early warning tested out of time:** which companies that complied with both ratios crossed one of them within the next two years? A simple headroom ranking, the Monte Carlo probability, a logistic regression and LightGBM are trained on 2010–2016 and tested on 2019–2023.

**Data.** SEC XBRL frames API (annual revenue, operating income, depreciation, interest expense, debt, cash, capital expenditure and operating cash flow of every filer, 2010–2025).

**Methods.** Covenant ratios and headroom, Monte Carlo simulation of EBITDA with shrinkage of company volatility, debt capacity by bisection, logistic regression, LightGBM, out-of-time ROC AUC, Brier score and calibration by decile.

**Key output.** The distribution of covenant headroom across U.S. companies; each company's two-year breach probability and spare debt capacity; and which early-warning method best predicts covenant stress.

---

## Why it matters

Across 4,333 U.S. borrowers filing XBRL, the share meeting a 4.5× leverage and 3.0× interest-cover covenant fell from 58% in 2010 to 46% in 2025, and median headroom from 48% to 33% of EBITDA. Monte Carlo EBITDA paths with fat-tailed shocks give each company's two-year breach probability and debt capacity (median 1.6× EBITDA at a 10% breach probability). Out of time, a logistic regression on headroom, volatility, size and cash flow predicts covenant stress best (AUC 0.71) and is calibrated; the static-balance-sheet simulation ranks well but under-predicts stress (16% vs 25%) because companies keep adding debt.

## How to run

1. `conda activate quant-risk`. `.env` needs `SEC_USER_AGENT` and `FRED_API_KEY` in `.env`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 5 minutes on first run (XBRL frames); about 2 minutes afterwards).

## Data sources

| Data | Source |
|---|---|
| SEC XBRL frames API (annual statements of every filer) | https://www.sec.gov/search-filings/edgar-application-programming-interfaces |

## Outputs (`outputs/`)

- `01_covenant_headroom.png`
- `borrowers_latest_year.csv`
- `calibration_by_decile.csv`
- `dashboard.html`
- `dashboard.png`
- `early_warning_out_of_time.csv`

## Key assumptions

- Borrowers: revenue ≥ USD 50 million, positive debt and interest expense, interest below 30% of revenue; covenants of 4.5× net debt/EBITDA and 3.0× EBITDA/interest applied to annual figures.
- Monte Carlo: two-year EBITDA paths with company growth centre and spread (median and MAD) shrunk towards the market with five pseudo-observations, and fat-tailed shocks resampled from standardised EBITDA-growth surprises up to 2016; debt and interest held fixed.
- Early warning: compliant company-years labelled by a breach within two years; logistic regression and LightGBM trained on 2010–2016, tested on 2019–2023.

## Suggested commit plan

1. `covenant-headroom-debt-capacity: add XBRL frames and covenant ratios`
2. `covenant-headroom-debt-capacity: add Monte Carlo breach probabilities with fat-tailed shocks`
3. `covenant-headroom-debt-capacity: add debt capacity by bisection`
4. `covenant-headroom-debt-capacity: add out-of-time early warning and calibration`
5. `covenant-headroom-debt-capacity: add charts, dashboard and narrative`

## References

- U.S. Securities and Exchange Commission. XBRL frames API. https://www.sec.gov/search-filings/edgar-application-programming-interfaces
- Chava, S., & Roberts, M. R. (2008). How does financing impact investment? The role of debt covenants. *Journal of Finance*, 63(5), 2085–2121.
- Dichev, I. D., & Skinner, D. J. (2002). Large-sample evidence on the debt covenant hypothesis. *Journal of Accounting Research*, 40(4), 1091–1123.
- Demerjian, P. R., & Owens, E. L. (2016). Measuring the probability of financial covenant violation in private debt contracts. *Journal of Accounting and Economics*, 61(2–3), 433–447.
- Becker, B., & Ivashina, V. (2016). Covenant-light contracts and creditor coordination. Riksbank Research Paper Series No. 149 / Swedish House of Finance Research Paper No. 16-09.
- Nini, G., Smith, D. C., & Sufi, A. (2012). Creditor control rights, corporate governance, and firm value. *Review of Financial Studies*, 25(6), 1713–1761.
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. In *Advances in Neural Information Processing Systems 30*.
