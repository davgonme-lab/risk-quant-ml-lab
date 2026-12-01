# EU Carbon Allowance Price Risk since 2010: Auction and Daily Prices, Policy Events and Drivers, GARCH, Filtered Historical Simulation and EVT Value at Risk, LightGBM Volatility Forecasts, and Budget Risk for a Compliance Buyer

The **EU Emissions Trading System (EU ETS)** caps the emissions of about 10,000 power plants, factories and airlines and lets them trade **EU Allowances (EUAs)**, each the right to emit one tonne of CO₂. Every installation must surrender allowances for its verified emissions each year, so the EUA price is a cost of production for utilities and heavy industry and a source of market risk for the banks and traders that hedge them. The price has moved from below 5 euros in 2013 to about 100 euros in 2023, through policy reforms, an energy crisis and recessions.

This notebook treats the EUA as a risk factor, using the daily price of a physically backed EUA product that has traded liquidly since October 2021 (older exchange-traded carbon products in the same data source have stale prices on most days and are shown only to document why they are excluded):

1. **data quality and policy events**: which price series can be trusted, and how the price reacted to the energy crisis and the Fit for 55 reform;
2. **drivers**: how EUA returns move with natural gas, oil and European equities;
3. **tail risk**: one-day 99% Value at Risk (VaR) and Expected Shortfall (ES) from historical simulation, EWMA, GARCH with Student-$t$ errors, filtered historical simulation and extreme value theory, backtested since 2012;
4. **volatility forecasting**: LightGBM against the HAR model and GARCH, judged by QLIKE and Diebold–Mariano tests;
5. **a compliance buyer's problem**: the budget risk of buying the year's allowances at the start, evenly through the year or at the deadline, simulated with filtered historical simulation;
6. **the long history**: EU auction clearing prices since 2010 extend the analysis through the surplus years, the Market Stability Reserve repricing and the 2020 crash, with tail risk by regime and the realised cost of each purchase strategy in every compliance year since 2010.

**Data.** ICAP Allowance Price Explorer: EU ETS primary-market (auction clearing) prices from the EEX Group since 2010, and weekly average secondary-market prices (ICE, nearest December futures) since 2019. Yahoo Finance: SparkChange Physical Carbon EUA ETC (London, euros, from October 2021), WisdomTree Carbon ETC (EUA futures; Milan listing in euros from September 2021 as a cross-check, London listing from 2010 for the data-quality test), Dutch TTF natural gas futures, Brent crude futures, EURO STOXX 50.

**Methods.** Event windows, rolling regressions, historical simulation, EWMA, GARCH(1,1)-$t$, filtered historical simulation, peaks-over-threshold with a generalised Pareto distribution, Kupiec and Christoffersen tests, HAR-RV, LightGBM, QLIKE loss, Diebold–Mariano tests, Monte Carlo purchase-strategy simulation, historical purchase-strategy backtest.

**Key output.** Stale-price diagnostics; weekly risk by regime since 2010 from auction prices; realised compliance-year costs since 2010; event returns; betas to gas, oil and equities; VaR exceptions and test results by model; volatility forecast losses; cost and cost dispersion of purchase strategies.

---

## Why it matters

EU carbon allowances are a production cost for European utilities and industry and a market risk for the banks that hedge them. The only free daily series going back to 2010 has unchanged closes on most days, so the daily risk models use a physically backed EUA product traded since 2021, and EU auction clearing prices extend the record to 2010. Daily volatility is about 38% a year, carbon behaves like a cyclical risk asset with gas back as a driver, all VaR models pass at 95%, and HAR beats LightGBM. The long history shows that Phase IV is the calm regime: weekly 99% VaR was 28–42% higher in 2010–2020, weekly 99% VaR models fail through regime shifts, and a compliance buyer who waited for the deadline paid on average 35% above the start-of-year price in 2010–2025.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (the shared setup cell checks it; Yahoo data need no key).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| ICAP Allowance Price Explorer: EU ETS auction clearing prices (EEX Group) since 2010 and ICE weekly average futures prices since 2019 (non-commercial use with attribution) | https://allowancepriceexplorer.icapcarbonaction.com |
| Yahoo Finance: SparkChange Physical Carbon EUA ETC (CO2.L) and WisdomTree Carbon ETC (CARB.MI, CARB.L) | https://finance.yahoo.com/ |
| Yahoo Finance: Dutch TTF gas futures, Brent crude futures and EURO STOXX 50 | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_eu_carbon_price_risk.png`
- `02_eua_auction_history.png`
- `auction_prices_by_year.csv`
- `dashboard.html`
- `dashboard.png`
- `driver_regressions.csv`
- `eua_by_year.csv`
- `long_history_events.csv`
- `policy_events.csv`
- `purchase_strategy_history.csv`
- `purchase_strategy_history_since_2010.csv`
- `purchase_strategy_simulation.csv`
- `stale_price_diagnostics.csv`
- `var_backtest_summary.csv`
- `var_es_backtest_daily.csv`
- `volatility_forecast_losses.csv`
- `weekly_tail_risk_by_regime.csv`
- `weekly_var_backtest.csv`

## Key assumptions

- Series chosen by the share of unchanged daily closes; daily log returns of the physical EUA ETC from October 2021, checked against the futures ETC in euros; policy events dated by the first trading day; daily and weekly driver regressions with Newey–West errors.
- One-day VaR and ES at 99% and 95% for a long position after a 500-day burn-in: historical simulation (250 days), EWMA (λ = 0.94, normal), GARCH(1,1)-t refitted every 21 days on 500 days, filtered historical simulation and GPD peaks over the 90th percentile of standardised residuals; Kupiec and Christoffersen tests.
- Five-day realised volatility forecasts from HAR (log OLS), GARCH and LightGBM retrained monthly from mid-2023; QLIKE and Diebold–Mariano; purchase strategies simulated over 336 trading days with 5,000 filtered-historical-simulation paths (GARCH(1,1), demeaned bootstrap residuals, no drift), cost measured against the start-of-year price.
- Long history: EU auction clearing prices since 2010, weekly series from the last auction of each week (returns over gaps longer than two weeks dropped); weekly 99% and 95% VaR and ES by historical simulation within four regimes; weekly HS (104 weeks) and EWMA VaR backtested from 2012; purchase strategies replayed at auction prices for every compliance year 2010–2025.

## Suggested commit plan

1. `eu-carbon-price-risk: add carbon, energy and equity price data with stale-price diagnostics`
2. `eu-carbon-price-risk: add policy events and driver regressions`
3. `eu-carbon-price-risk: add VaR and ES backtests with GARCH, FHS and EVT`
4. `eu-carbon-price-risk: add volatility forecasts and purchase-strategy simulation`
5. `eu-carbon-price-risk: add auction-price history since 2010, regime tail risk and strategy backtest`
6. `eu-carbon-price-risk: add charts, dashboard and narrative`

## References

- Yahoo Finance: WisdomTree Carbon ETC (CARB.L), SparkChange Physical Carbon EUA ETC (CO2.L), Dutch TTF natural gas futures (TTF=F), Brent crude futures (BZ=F), EURO STOXX 50 (^STOXX50E), EUR/USD (EURUSD=X).
- ICAP (2026). *Allowance Price Explorer*: EU ETS primary-market (auction) prices from the EEX Group and weekly average secondary-market prices from ICE. International Carbon Action Partnership, Berlin. Data used for non-commercial purposes with attribution; ICE data © ICE Data LLP.
- European Union (2003). Directive 2003/87/EC establishing a scheme for greenhouse gas emission allowance trading within the Community. *Official Journal of the European Union*, L 275.
- European Union (2015). Decision (EU) 2015/1814 concerning the establishment and operation of a market stability reserve for the Union greenhouse gas emission trading scheme. *Official Journal of the European Union*, L 264.
- European Union (2023). Directive (EU) 2023/959 amending Directive 2003/87/EC and Decision (EU) 2015/1814. *Official Journal of the European Union*, L 130.
- Hintermann, B. (2010). Allowance price drivers in the first phase of the EU ETS. *Journal of Environmental Economics and Management*, 59(1), 43–56.
- Koch, N., S. Fuss, G. Grosjean and O. Edenhofer (2014). Causes of the EU ETS price drop: recession, CDM, renewable policies or a bit of everything? New evidence. *Energy Policy*, 73, 676–685.
- Benz, E., and S. Trück (2009). Modeling the price dynamics of CO2 emission allowances. *Energy Economics*, 31(1), 4–15.
- Bollerslev, T. (1986). Generalized autoregressive conditional heteroskedasticity. *Journal of Econometrics*, 31(3), 307–327.
- Barone-Adesi, G., K. Giannopoulos and L. Vosper (1999). VaR without correlations for portfolios of derivative securities. *Journal of Futures Markets*, 19(5), 583–602.
- McNeil, A. J., and R. Frey (2000). Estimation of tail-related risk measures for heteroscedastic financial time series: an extreme value approach. *Journal of Empirical Finance*, 7(3–4), 271–300.
- Kupiec, P. H. (1995). Techniques for verifying the accuracy of risk measurement models. *Journal of Derivatives*, 3(2), 73–84.
- Christoffersen, P. F. (1998). Evaluating interval forecasts. *International Economic Review*, 39(4), 841–862.
- Corsi, F. (2009). A simple approximate long-memory model of realized volatility. *Journal of Financial Econometrics*, 7(2), 174–196.
- Patton, A. J. (2011). Volatility forecast comparison using imperfect volatility proxies. *Journal of Econometrics*, 160(1), 246–256.
- Diebold, F. X., and R. S. Mariano (1995). Comparing predictive accuracy. *Journal of Business & Economic Statistics*, 13(3), 253–263.
- Ke, G., et al. (2017). LightGBM: a highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
