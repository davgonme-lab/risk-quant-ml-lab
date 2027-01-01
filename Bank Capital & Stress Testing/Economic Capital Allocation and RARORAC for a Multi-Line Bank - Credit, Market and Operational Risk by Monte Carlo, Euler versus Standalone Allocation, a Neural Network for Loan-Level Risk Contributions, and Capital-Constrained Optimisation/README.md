# Economic Capital Allocation and RARORAC for a Multi-Line Bank - Credit, Market and Operational Risk by Monte Carlo, Euler versus Standalone Allocation, a Neural Network for Loan-Level Risk Contributions, and Capital-Constrained Optimisation

A bank holds one pool of equity against all its risks. To judge each business by its risk-adjusted return, the bank must divide that capital among them, and the division is not obvious. A credit-card book and a trading desk rarely lose at the same time, so the bank needs less capital than the sum of their standalone needs. Who gets the benefit of that diversification? The answer changes each line's RAROC, its RARORAC (RAROC minus the cost of equity) and the bank's decisions about where to grow.

**What it does.**
1. Builds a representative **$150 billion U.S. regional bank** from real data:
   - its loan mix is that of U.S. banks with $50–250 billion of assets in the December 2025 call reports (FDIC);
   - default rates, asset correlations and the correlations between lines come from 35 years of FRED charge-off rates;
   - margins come from today's product rates and matched Treasury funding.
2. Simulates one-year losses with **Monte Carlo**:
   - a multi-factor credit model with **1,400 named obligors** in C&I and CRE, where concentration matters, and granular pools for retail;
   - a **trading book** of six ETFs by block bootstrap of daily returns since 2007;
   - **operational risk** by a loss distribution approach;
   - all joined by a Gaussian copula.
3. Measures economic capital at 99.9% and allocates it three ways (standalone, covariance and **Euler** expected-shortfall contributions), then computes RAROC, RORAC and RARORAC for each line.
4. Machine learning:
   - Monte Carlo contributions of single loans are noisy, because only a few hundred tail scenarios decide them. A **neural network** (and LightGBM) trained on one half of the scenarios predicts the other half's contributions better than the Monte Carlo estimate itself does. It then gives an instant **marginal capital and minimum spread** for any new loan.
   - A **capital-constrained optimiser** grows or shrinks each line to maximise economic value added with the same capital.

*Related projects in this repository:*
- *An ICAAP for a U.S. Regional Bank* aggregates risks for the capital plan.
- *RAROC, RORAC and RARORAC by Business Line for Mid-Size and Large U.S. Banks* measures line returns across the banking system.

This notebook is about how the capital is **allocated** and what that does to each line's return.

---

## Why it matters

A bank holds one pool of capital against all its risks, and how it divides that capital decides which businesses look profitable. For a $150 billion bank calibrated to U.S. call reports, FRED charge-offs and ETF returns, this notebook simulates credit, market and operational losses and finds that diversification saves 45% of the standalone capital. It shows how standalone, covariance and Euler allocation reorder the lines' RAROC, and how a neural network trained on half the scenarios predicts loan-level risk contributions better than the Monte Carlo estimate itself, giving an instant minimum spread for any new loan. A capital-constrained optimiser raises economic value added by 27% with the same capital.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| FDIC BankFind financials API: loan mix of U.S. banks with $50–250 billion of assets | https://api.fdic.gov/banks/docs/ |
| FRED: charge-off rates since 1991, lending rates, Treasury yields | https://fred.stlouisfed.org/ |
| Yahoo Finance (yfinance): SPY, IEF, LQD, HYG, EEM, GLD daily prices | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_economic_capital_allocation.png`
- `calibration.csv`
- `capital_allocation.csv`
- `contribution_denoising.csv`
- `dashboard.html`
- `dashboard.png`
- `factor_correlations.csv`
- `minimum_spreads.csv`
- `obligor_contributions.csv`
- `optimal_line_sizes.csv`
- `raroc_by_line_and_allocation.csv`

## Key assumptions

- $150 billion bank with the peer group's loans-to-assets ratio and mix; 800 C&I and 600 CRE named obligors simulated.
- PD from long-run charge-offs / LGD; Vasicek correlation from the variance of probit PDs, capped at 25%; line factors correlated as charge-offs.
- Trading book 3% of assets, block bootstrap of daily returns since 2007; operational LDA with Poisson(25) and lognormal severities.
- Gaussian copula: market 0.5 and operational 0.2 with the average credit factor; 100,000 scenarios.
- EC = VaR 99.9% − EL; Euler contributions from ES 99% scaled to EC; tax 21%; cost of equity = 10-year Treasury + 1.1 × 5.5%.

## Suggested commit plan

1. `economic-capital-euler: add the calibration from call reports, charge-offs and ETF returns`
2. `economic-capital-euler: add the Monte Carlo of credit, market and operational losses`
3. `economic-capital-euler: add standalone, covariance and Euler allocation with RAROC, RORAC and RARORAC`
4. `economic-capital-euler: add the neural network and LightGBM for loan-level contributions and minimum spreads`
5. `economic-capital-euler: add the capital-constrained optimiser`
6. `economic-capital-euler: add charts, dashboard and narrative`

## References

- Tasche, D. (1999). "Risk Contributions and Performance Measurement." Working paper, Technische Universität München; (2008). "Capital Allocation to Business Units and Sub-Portfolios: the Euler Principle." In *Pillar II in the New Basel Accord*, Risk Books.
- Denault, M. (2001). "Coherent Allocation of Risk Capital." *Journal of Risk*, 4(1), 1–34.
- Kalkbrener, M. (2005). "An Axiomatic Approach to Capital Allocation." *Mathematical Finance*, 15(3), 425–437.
- Zaik, E., Walter, J., Kelling, G., and James, C. (1996). "RAROC at Bank of America: From Theory to Practice." *Journal of Applied Corporate Finance*, 9(2), 83–93.
- Gordy, M. B. (2003). "A Risk-Factor Model Foundation for Ratings-Based Bank Capital Rules." *Journal of Financial Intermediation*, 12(3), 199–232.
- Glasserman, P., and Li, J. (2005). "Importance Sampling for Portfolio Credit Risk." *Management Science*, 51(11), 1643–1656.
- Rosenberg, J. V., and Schuermann, T. (2006). "A General Approach to Integrated Risk Management with Skewed, Fat-Tailed Risks." *Journal of Financial Economics*, 79(3), 569–614.
- Basel Committee on Banking Supervision (2009). *Range of Practices and Issues in Economic Capital Frameworks*.
- Stoughton, N. M., and Zechner, J. (2007). "Optimal Capital Allocation Using RAROC and EVA." *Journal of Financial Intermediation*, 16(3), 312–342.
- Federal Deposit Insurance Corporation. BankFind Suite financials API. https://api.fdic.gov/banks/docs/
- Federal Reserve Bank of St. Louis. FRED: charge-off rates, lending rates and Treasury yields. https://fred.stlouisfed.org/
