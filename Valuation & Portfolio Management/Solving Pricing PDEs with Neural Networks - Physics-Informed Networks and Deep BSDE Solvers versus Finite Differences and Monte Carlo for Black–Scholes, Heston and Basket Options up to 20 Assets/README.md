# Solving Pricing PDEs with Neural Networks: Physics-Informed Networks and Deep BSDE Solvers versus Finite Differences and Monte Carlo for Black–Scholes, Heston and Basket Options up to 20 Assets

Every no-arbitrage price is the solution of a partial differential equation. By the Feynman–Kac theorem, the price of a European claim is an expectation under the risk-neutral measure and also solves a backward parabolic PDE with the payoff as terminal condition. Finite differences solve that PDE on a grid, which works well in one or two dimensions and becomes impossible beyond three or four: the grid grows exponentially with the number of underlying assets. Monte Carlo escapes the curse but gives one price at a time, with no surface and noisy Greeks. Two families of neural solvers promise both: **physics-informed neural networks** (PINNs; Raissi, Perdikaris & Karniadakis, 2019) learn the whole price function by penalising the PDE residual, and the **deep BSDE** method (Han, Jentzen & E, 2018) learns the price and its gradient along simulated paths of the underlying, through the backward stochastic differential equation that the price satisfies. This notebook puts both against the classical methods on three problems of increasing difficulty, with market parameters taken from today's S&P 500, VIX and Treasury bills.

**What it does.**

1. It sets market inputs from public data: S&P 500 level, at-the-money volatility from the VIX, the 3-month Treasury bill rate, and Heston parameters estimated from the history of the VIX and S&P 500 returns since 1990.
2. **Black–Scholes put (one dimension):** it compares the closed form, Crank–Nicolson finite differences, a PINN and a deep BSDE solver for price, delta and the whole price curve.
3. **Heston call (two dimensions):** it compares the semi-closed-form characteristic-function price with Monte Carlo, a PINN on (*t*, log *S*, *v*) and a deep BSDE solver.
4. **Basket call on 2, 5, 10 and 20 correlated assets:** it compares Monte Carlo (reference), explicit finite differences (two assets only), a PINN (up to five assets) and deep BSDE (all dimensions), and reports accuracy and computing time as the dimension grows.

**Data.** S&P 500 index (Yahoo Finance); VIX and 3-month Treasury bill rate (FRED).

**Methods.** Feynman–Kac, Black–Scholes and Heston PDEs, Crank–Nicolson and explicit finite differences, the Heston characteristic function, Monte Carlo with control variates, physics-informed neural networks with automatic differentiation, and deep BSDE solvers in PyTorch.

**Key output.** Price and delta errors of each method against the reference, error profiles across the underlying, and accuracy and run time against the number of assets.

---

## Why it matters

Neural networks promise to solve pricing PDEs where grids cannot reach. On real S&P 500 inputs, Crank–Nicolson prices a Black–Scholes put essentially exactly in a hundredth of a second, while a PINN and a deep BSDE solver get within 0.1–0.2% after about a minute. On a Heston call the deep BSDE stays within 1% but the PINN misses by 9%. On basket calls the deep BSDE's error falls to 0.1% or less from 5 to 20 assets with run time growing only from 54 to 98 seconds, where finite differences are impossible and the PINN is off by 10% at five assets; yet Monte Carlo with a control variate remains the fastest and most accurate for these linear payoffs.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (VIX, 3-month bill); S&P 500 from Yahoo Finance (no key).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 15 minutes on CPU (neural solvers dominate)).

## Data sources

| Data | Source |
|---|---|
| VIX and 3-month Treasury bill rate (FRED) | https://fred.stlouisfed.org/ |
| S&P 500 index (Yahoo Finance via yfinance) | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_neural_pde_solvers.png`
- `basket_by_dimension.csv`
- `black_scholes_curve.csv`
- `black_scholes_put.csv`
- `dashboard.html`
- `dashboard.png`
- `heston_call.csv`
- `heston_parameters.csv`

## Key assumptions

- Six-month at-the-money options on today's S&P 500 level, VIX volatility, 3-month bill rate and a 1.3% dividend yield; Heston parameters from monthly VIX² AR(1) and the S&P 500–VIX² correlation since 1990.
- PINNs: tanh MLPs, 4,000 Adam steps on random collocation points with terminal and boundary penalties; deep BSDE: 20–25 time steps, batches of 2,048 paths, 3,000 steps.
- Basket: equally weighted, correlation 0.5, strike 100; reference Monte Carlo with 2 million paths and a geometric-basket control variate; explicit finite differences for two assets only.

## Suggested commit plan

1. `neural-pde-solvers-pinn-deep-bsde: add market inputs and Heston parameters from VIX history`
2. `neural-pde-solvers-pinn-deep-bsde: add Black–Scholes put: Crank–Nicolson, PINN and deep BSDE`
3. `neural-pde-solvers-pinn-deep-bsde: add Heston call: characteristic function, Monte Carlo, PINN and deep BSDE`
4. `neural-pde-solvers-pinn-deep-bsde: add basket options up to 20 assets, charts, dashboard and narrative`

## References

### Neural PDE solvers

- Han, J., Jentzen, A., & E, W. (2018). Solving high-dimensional partial differential equations using deep learning. *Proceedings of the National Academy of Sciences, 115*(34), 8505–8510. https://doi.org/10.1073/pnas.1718942115
- Raissi, M., Perdikaris, P., & Karniadakis, G. E. (2019). Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. *Journal of Computational Physics, 378*, 686–707. https://doi.org/10.1016/j.jcp.2018.10.045
- Sirignano, J., & Spiliopoulos, K. (2018). DGM: A deep learning algorithm for solving partial differential equations. *Journal of Computational Physics, 375*, 1339–1364. https://doi.org/10.1016/j.jcp.2018.08.029

### Option pricing

- Black, F., & Scholes, M. (1973). The pricing of options and corporate liabilities. *Journal of Political Economy, 81*(3), 637–654. https://doi.org/10.1086/260062
- Heston, S. L. (1993). A closed-form solution for options with stochastic volatility with applications to bond and currency options. *The Review of Financial Studies, 6*(2), 327–343. https://doi.org/10.1093/rfs/6.2.327
- Crank, J., & Nicolson, P. (1947). A practical method for numerical evaluation of solutions of partial differential equations of the heat-conduction type. *Mathematical Proceedings of the Cambridge Philosophical Society, 43*(1), 50–67. https://doi.org/10.1017/S0305004100023197

### Data

- Chicago Board Options Exchange and Board of Governors of the Federal Reserve System. (2026). *CBOE Volatility Index (VIX) and 3-month Treasury bill secondary market rate* [Data sets]. Federal Reserve Bank of St. Louis (FRED). https://fred.stlouisfed.org/
- Yahoo Finance. (2026). *S&P 500 index (^GSPC)* [Data set], accessed with the `yfinance` package. https://finance.yahoo.com/
