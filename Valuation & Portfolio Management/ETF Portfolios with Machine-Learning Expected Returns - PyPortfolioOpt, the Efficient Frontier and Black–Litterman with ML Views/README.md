# ETF Portfolios with Machine-Learning Expected Returns: PyPortfolioOpt, the Efficient Frontier and Black–Litterman with ML Views

Mean–variance optimisation has a reputation as an "error maximiser": it piles into the assets whose expected returns are most overestimated. Expected returns are the weak link. This notebook asks whether machine-learning forecasts of those returns make optimised portfolios better, and whether feeding them as Black–Litterman views makes them safer.

**What it does.** It builds monthly portfolios of 14 multi-asset ETFs (equities, real estate, Treasuries, credit, inflation-linked bonds, gold and commodities) and tests whether **machine-learning forecasts of expected returns** improve on historical means in mean–variance optimisation.

- Expected returns come from four sources: the historical mean, ridge regression, LightGBM and a Keras MLP, trained on momentum, volatility and macro features with walk-forward retraining.
- Each forecast is fed into **PyPortfolioOpt**, with a Ledoit–Wolf covariance, weight limits and L2 regularisation.
- A **Black–Litterman** version blends the ML forecasts as views on an equilibrium prior, with the confidence in each set by the model's past forecast error.

Everything is compared with equal weight and minimum variance, after trading costs, from 2012 to today.

**Data.** Yahoo Finance (daily ETF prices since 2007) and FRED (3-month T-bill, term and credit spreads, VIX, 2-year yield, CPI).

**Methods.** Panel forecasting of next-month excess returns with ridge, LightGBM and a Keras 3 MLP, Ledoit–Wolf shrinkage, PyPortfolioOpt `EfficientFrontier` (quadratic utility, bounds, L2) and `BlackLittermanModel`, in a walk-forward backtest with 10 bp costs.

**Key output.** Forecast ICs, the efficient frontier today, current optimal weights, and backtested Sharpe ratios, drawdowns and turnover by strategy.

---

## Why it matters

Mean–variance optimisation is only as good as its expected returns, and the question for any multi-asset allocator is whether ML forecasts are good enough to use. Fourteen ETFs are optimised monthly from 2012 with PyPortfolioOpt (Ledoit–Wolf covariance, weight caps, L2 penalty) using historical means, ridge, LightGBM and Keras forecasts, and Black–Litterman with ML views. The historical mean wins (net Sharpe 0.77 vs 0.59 for 1/N, not significant); ML forecasts have negative out-of-sample R² and quadruple turnover, cutting the Sharpe ratio to 0.24–0.40. Black–Litterman contains the damage by weighting views by their past errors.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 4 minutes).

## Data sources

| Data | Source |
|---|---|
| ETF prices (Yahoo Finance via yfinance) | https://finance.yahoo.com |
| T-bill, term and credit spreads, VIX, 2-year yield, CPI (FRED) | https://fred.stlouisfed.org |

## Outputs (`outputs/`)

- `01_etf_ml_portfolios.png`
- `dashboard.html`
- `dashboard.png`
- `expected_returns_today.csv`
- `forecast_skill.csv`
- `monthly_net_excess_returns.csv`
- `sharpe_by_period.csv`
- `sharpe_test_vs_equal_weight.csv`
- `strategy_performance.csv`
- `weights_today.csv`

## Key assumptions

- Monthly rebalancing, long-only, at most 30% per ETF, L2 penalty γ = 0.05, risk aversion 4, 10 bp per unit of turnover.
- ML models retrained every January on all prior months; forecasts shrunk halfway to the cross-sectional mean.
- Black–Litterman prior implied by equal weights (δ = 2.5, τ = 0.05); view uncertainty = trailing squared forecast error.

## Suggested commit plan

1. `etf-ml-portfolios: add ETF panel and walk-forward ML return forecasts`
2. `etf-ml-portfolios: add PyPortfolioOpt strategies and Black–Litterman with ML views`
3. `etf-ml-portfolios: add backtest, Sharpe tests and efficient frontier`

## References

### Finance and regulation

- Markowitz, H. (1952). Portfolio selection. *The Journal of Finance, 7*(1), 77–91. https://doi.org/10.1111/j.1540-6261.1952.tb01525.x
- Black, F., & Litterman, R. (1992). Global portfolio optimization. *Financial Analysts Journal, 48*(5), 28–43. https://doi.org/10.2469/faj.v48.n5.28
- Michaud, R. O. (1989). The Markowitz optimization enigma: Is 'optimized' optimal? *Financial Analysts Journal, 45*(1), 31–42. https://doi.org/10.2469/faj.v45.n1.31
- DeMiguel, V., Garlappi, L., & Uppal, R. (2009). Optimal versus naive diversification: How inefficient is the 1/N portfolio strategy? *The Review of Financial Studies, 22*(5), 1915–1953. https://doi.org/10.1093/rfs/hhm075
- Ledoit, O., & Wolf, M. (2004). Honey, I shrunk the sample covariance matrix. *The Journal of Portfolio Management, 30*(4), 110–119. https://doi.org/10.3905/jpm.2004.110
- Idzorek, T. (2005). *A step-by-step guide to the Black–Litterman model*. In S. Satchell (Ed.), *Forecasting expected returns in the financial markets* (pp. 17–38). Academic Press. https://doi.org/10.1016/B978-075068321-0.50003-0

### Machine learning and deep learning

- Martin, R. A. (2021). PyPortfolioOpt: Portfolio optimization in Python. *Journal of Open Source Software, 6*(61), 3066. https://doi.org/10.21105/joss.03066
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html
- Hoerl, A. E., & Kennard, R. W. (1970). Ridge regression: Biased estimation for nonorthogonal problems. *Technometrics, 12*(1), 55–67. https://doi.org/10.1080/00401706.1970.10488634
