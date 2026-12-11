# From Markowitz to the CAPM, Step by Step: the Efficient Frontier, the Capital Market Line and the Tangency Portfolio on U.S. Industry Portfolios since 1926, Tests of Market Efficiency, and the Cost of Estimation Error

Modern portfolio theory is a chain of four ideas. **Markowitz (1952)** showed that an investor who cares about mean and variance should only hold portfolios on the **efficient frontier**, the set with the lowest risk for each expected return. **Tobin (1958)** added a risk-free asset: the best risky portfolio is then the same for everyone, the **tangency portfolio** with the highest Sharpe ratio, and every investor mixes it with cash along the **capital market line** (CML). **Sharpe (1964)**, Lintner (1965) and Mossin (1966) closed the argument: if everyone holds the tangency portfolio, it must be the **market portfolio**, and expected excess returns line up with **beta** along the **security market line** (SML), the **CAPM**. Then the evidence: the CAPM line is too flat, the market proxy is not exactly efficient, and **Roll (1977)** warned that the theory can only be tested against a market portfolio nobody observes. Finally, in practice the frontier has to be estimated, and **estimation error** can make the "optimal" portfolio one of the worst.

The notebook builds each link with the Kenneth French U.S. industry portfolios, monthly since July 1926, with no machine learning: the subject is the theory and how well it survives contact with the data.

**What it does.**
1. Shows how correlation creates diversification with two industries, then builds the **analytic efficient frontier** of ten industries (the A, B, C constants of Merton, 1972), the **global minimum-variance portfolio** and the **long-only frontier** solved as a quadratic program.
2. Adds the risk-free asset: **CML**, **tangency portfolio** and maximum Sharpe ratio, **two-fund separation**, and the kinked CML when borrowing costs more than lending.
3. Moves from the CML to the **CAPM**: time-series alphas and betas, the **SML**, the **Gibbons–Ross–Shanken test** of whether the market is mean-variance efficient, **Fama–MacBeth** cross-sectional regressions with rolling betas, and the **Roll critique** in numbers.
4. Measures **diversification** with random portfolios of 1 to 30 industries: total, systematic and idiosyncratic risk.
5. Tests the theory **out of sample**: rolling ten-year estimates rebalanced monthly from 1936, comparing the sample tangency portfolio, its long-only version, **Ledoit–Wolf** shrinkage, **Michaud resampling**, minimum variance, **1/N** and the market, with Sharpe ratios, turnover, the gap between promised and realised Sharpe, sub-periods and the Jobson–Korkie–Memmel test.

**Data.** Kenneth French Data Library: 10 and 30 value-weighted industry portfolios and the Fama–French factors (market excess return and the one-month Treasury bill), monthly, July 1926 to the latest month published.

**Methods.** Mean-variance optimisation (closed form and quadratic programming), capital market line and tangency portfolio, OLS market-model regressions, GRS test, Fama–MacBeth regressions with Newey–West errors, random-portfolio diversification curves, rolling-window backtests, Ledoit–Wolf covariance shrinkage, Michaud resampled efficiency, Jobson–Korkie test with the Memmel correction.

**Key output.** Frontier, CML and SML charts; tangency weights; CAPM alphas, betas and GRS statistics; Fama–MacBeth premia; diversification curve; out-of-sample Sharpe ratios, turnover and tests; an interactive dashboard.

---

## Why it matters

The efficient frontier, the tangency portfolio and the CAPM are the core of portfolio theory, and each one makes a testable claim. Built on ninety-nine years of U.S. industry returns, the frontier puts the market well inside the efficient set, the security market line comes out too flat (Fama–MacBeth beta premium 1.9% a year against an 8.6% market premium), and the GRS test rejects the market's efficiency over the full history but not since 1963. Out of sample, estimation error turns the unconstrained mean-variance portfolio into the worst strategy (Sharpe 0.19), while long-only, resampled and shrunk minimum-variance portfolios only match the naive 1/N rule (about 0.55).

## How to run

1. `conda activate quant-risk`. `.env` needs no keys: the Kenneth French data are public.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 1 minute).

## Data sources

| Data | Source |
|---|---|
| Kenneth French Data Library: 10 and 30 industry portfolios, Fama–French factors (market and T-bill) | https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html |

## Outputs (`outputs/`)

- `01_frontier_cml_sml.png`
- `02_diversification_fmb_oos.png`
- `capm_time_series_10_industries.csv`
- `dashboard.html`
- `dashboard.png`
- `diversification_curve.csv`
- `efficient_frontiers.csv`
- `fama_macbeth.csv`
- `grs_tests.csv`
- `out_of_sample_performance.csv`
- `out_of_sample_sharpe_by_period.csv`
- `tangency_and_gmv_weights.csv`
- `tangency_gmv_market_stats.csv`

## Key assumptions

- Monthly value-weighted industry returns; sample means and covariances annualised by 12; risk-free rate = average one-month T-bill return of the same months.
- In-sample frontier, tangency and CAPM tests from July 1963; GRS also over the full history since July 1926; Fama–MacBeth with betas from the previous 60 months on 30 industries and Newey–West errors with 6 lags.
- Kinked CML with borrowing at the T-bill rate plus 2 points a year.
- Out of sample: 120-month estimation window, monthly rebalancing from July 1936, no trading costs; unconstrained mean-variance scaled to the estimated volatility of 1/N with the rest in T-bills; Michaud with 20 draws re-estimated every 3 months.

## Suggested commit plan

1. `markowitz-to-capm: add Kenneth French industry and factor data`
2. `markowitz-to-capm: build the two-asset curves and the analytic and long-only frontiers`
3. `markowitz-to-capm: add the tangency portfolio, CML and kinked CML`
4. `markowitz-to-capm: add CAPM regressions, GRS, Fama-MacBeth and the Roll comparison`
5. `markowitz-to-capm: add diversification curve, out-of-sample backtest, charts and narrative`

## References

- Markowitz, H. (1952). "Portfolio Selection." *Journal of Finance*, 7(1), 77–91.
- Tobin, J. (1958). "Liquidity Preference as Behavior Towards Risk." *Review of Economic Studies*, 25(2), 65–86.
- Sharpe, W. F. (1964). "Capital Asset Prices: A Theory of Market Equilibrium under Conditions of Risk." *Journal of Finance*, 19(3), 425–442.
- Lintner, J. (1965). "The Valuation of Risk Assets and the Selection of Risky Investments in Stock Portfolios and Capital Budgets." *Review of Economics and Statistics*, 47(1), 13–37.
- Mossin, J. (1966). "Equilibrium in a Capital Asset Market." *Econometrica*, 34(4), 768–783.
- Merton, R. C. (1972). "An Analytic Derivation of the Efficient Portfolio Frontier." *Journal of Financial and Quantitative Analysis*, 7(4), 1851–1872.
- Black, F., Jensen, M. C., and Scholes, M. (1972). "The Capital Asset Pricing Model: Some Empirical Tests." In M. C. Jensen (ed.), *Studies in the Theory of Capital Markets*. Praeger.
- Fama, E. F., and MacBeth, J. D. (1973). "Risk, Return, and Equilibrium: Empirical Tests." *Journal of Political Economy*, 81(3), 607–636.
- Roll, R. (1977). "A Critique of the Asset Pricing Theory's Tests. Part I: On Past and Potential Testability of the Theory." *Journal of Financial Economics*, 4(2), 129–176.
- Jobson, J. D., and Korkie, B. M. (1981). "Performance Hypothesis Testing with the Sharpe and Treynor Measures." *Journal of Finance*, 36(4), 889–908.
- Gibbons, M. R., Ross, S. A., and Shanken, J. (1989). "A Test of the Efficiency of a Given Portfolio." *Econometrica*, 57(5), 1121–1152.
- Michaud, R. O. (1998). *Efficient Asset Management: A Practical Guide to Stock Portfolio Optimization and Asset Allocation*. Harvard Business School Press.
- Memmel, C. (2003). "Performance Hypothesis Testing with the Sharpe Ratio." *Finance Letters*, 1, 21–23.
- Ledoit, O., and Wolf, M. (2004). "A Well-Conditioned Estimator for Large-Dimensional Covariance Matrices." *Journal of Multivariate Analysis*, 88(2), 365–411.
- Fama, E. F., and French, K. R. (2004). "The Capital Asset Pricing Model: Theory and Evidence." *Journal of Economic Perspectives*, 18(3), 25–46.
- DeMiguel, V., Garlappi, L., and Uppal, R. (2009). "Optimal Versus Naive Diversification: How Inefficient Is the 1/N Portfolio Strategy?" *Review of Financial Studies*, 22(5), 1915–1953.
- Kenneth R. French Data Library: industry portfolios and Fama–French factors. https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
