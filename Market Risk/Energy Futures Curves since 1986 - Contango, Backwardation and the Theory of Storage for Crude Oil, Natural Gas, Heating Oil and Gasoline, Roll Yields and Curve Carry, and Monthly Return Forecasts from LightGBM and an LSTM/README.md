# Energy Futures Curves since 1986: Contango, Backwardation and the Theory of Storage for Crude Oil, Natural Gas, Heating Oil and Gasoline, Roll Yields and Curve Carry, and Monthly Return Forecasts from LightGBM and an LSTM

A commodity futures curve lists the prices agreed today for delivery in successive months. When later deliveries cost more than earlier ones the market is in **contango**; when they cost less, in **backwardation**. The shape is not a forecast of prices: it reflects the cost of storing the commodity and the **convenience yield** of having it on hand. The **theory of storage** (Kaldor, Working, Brennan) predicts that when inventories are scarce the convenience yield is high and the curve backwardates; when inventories are ample the curve sits in contango, close to full carry.

The shape also drives investors' returns. An investor who holds futures and rolls them each month earns the **roll yield**: positive in backwardation (the contract bought rises towards the spot as it nears expiry) and negative in contango. The history of commodity indices is largely a history of roll yields.

This notebook uses the U.S. Energy Information Administration's daily futures prices for the first four contracts of four energy markets, and the agency's weekly and monthly inventories, to:

1. Describe **contango and backwardation** since 1986: how often, how deep, and the seasonality of the natural-gas curve.
2. Test the **theory of storage**: does the slope of each curve move with inventories relative to their seasonal norm?
3. Measure monthly **excess returns** split into spot change and roll yield, and compare long-only, **curve-carry** and momentum strategies.
4. Forecast each market's next-month excess return with **LightGBM** and an **LSTM**, walk-forward from 2005, using the curve, inventories, CFTC positioning and momentum.
5. Show **today's curves** across energy, metals and agriculture from the contracts listed now.

**Data.** EIA (daily futures contracts 1–4 for WTI crude, Henry Hub natural gas, New York Harbor heating oil and RBOB gasoline; spot prices; weekly and monthly inventories); CFTC Commitments of Traders (legacy futures-only report); Yahoo Finance (listed futures contracts for today's curves); FRED (broad dollar index).

**Methods.** Annualised basis and roll yield, seasonal inventory deviations, binned and regression tests of the theory of storage, time-series carry and momentum strategies, LightGBM with SHAP, LSTM (PyTorch), walk-forward evaluation, out-of-sample R², Diebold–Mariano tests.

**Key output.** Basis histories and seasonality; the inventory–basis relationship; strategy performance; forecast accuracy; today's term structures.

---

## Why it matters

EIA daily futures for the first four contracts of WTI crude, natural gas, heating oil and RBOB gasoline (1985–2024) show how often each curve sits in contango or backwardation and why. The theory of storage holds in all four: the basis falls as inventories rise above their seasonal norm, two to five times more steeply when stocks are scarce. Natural-gas futures lost 28% a year to roll yield in seasonal contango. Curve carry and momentum beat holding the futures; walk-forward LightGBM forecasts have negative out-of-sample R², yet their sign gave the best Sharpe ratio (0.29) since 2005. The notebook ends with today's curves for 16 commodities from listed contracts.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 10 minutes).

## Data sources

| Data | Source |
|---|---|
| U.S. Energy Information Administration: futures and spot prices, inventories | https://www.eia.gov/ |
| CFTC Commitments of Traders (legacy futures-only) | https://publicreporting.cftc.gov/ |
| Yahoo Finance: listed futures contracts | https://finance.yahoo.com/ |
| FRED: broad dollar index | https://fred.stlouisfed.org/ |

## Outputs (`outputs/`)

- `01_energy_curves.png`
- `basis_seasonality.csv`
- `curve_summary.csv`
- `dashboard.html`
- `dashboard.png`
- `excess_return_decomposition.csv`
- `forecast_accuracy.csv`
- `theory_of_storage.csv`
- `todays_curves.csv`
- `walk_forward_strategies.csv`

## Key assumptions

- Annualised basis 12·ln(F1/F2); monthly sampling at mid-month, when no contract is expiring; excess return of buying contract 2 and holding it until it becomes contract 1, split into nearby price change and roll yield.
- Inventory deviation: log stocks minus their average in the same calendar month over the previous five years; natural-gas storage monthly, the rest weekly.
- Walk-forward from 2005: LightGBM refitted every January and the LSTM every three years; portfolios equally weighted, fully collateralised, simple returns, no costs.

## Suggested commit plan

1. `energy-futures-curves-storage: add EIA futures, inventories and CFTC positioning`
2. `energy-futures-curves-storage: add contango, backwardation and seasonality`
3. `energy-futures-curves-storage: add theory-of-storage tests and return decomposition`
4. `energy-futures-curves-storage: add carry, momentum, LightGBM and LSTM strategies and today's curves`
5. `energy-futures-curves-storage: add charts, dashboard and narrative`

## References

- U.S. Energy Information Administration. *Petroleum and natural gas spot and futures prices; weekly petroleum stocks; natural gas underground storage.* eia.gov.
- U.S. Commodity Futures Trading Commission. *Commitments of Traders, legacy futures-only report.* publicreporting.cftc.gov.
- Yahoo Finance. Listed futures contracts (current curves).
- Kaldor, N. (1939). "Speculation and Economic Stability." *Review of Economic Studies*, 7(1), 1–27.
- Working, H. (1949). "The Theory of Price of Storage." *American Economic Review*, 39(6), 1254–1262.
- Brennan, M. J. (1958). "The Supply of Storage." *American Economic Review*, 48(1), 50–72.
- Gorton, G. B., Hayashi, F., and Rouwenhorst, K. G. (2013). "The Fundamentals of Commodity Futures Returns." *Review of Finance*, 17(1), 35–105.
- Erb, C. B., and Harvey, C. R. (2006). "The Strategic and Tactical Value of Commodity Futures." *Financial Analysts Journal*, 62(2), 69–97.
- Koijen, R. S. J., Moskowitz, T. J., Pedersen, L. H., and Vrugt, E. B. (2018). "Carry." *Journal of Financial Economics*, 127(2), 197–225.
- Moskowitz, T. J., Ooi, Y. H., and Pedersen, L. H. (2012). "Time Series Momentum." *Journal of Financial Economics*, 104(2), 228–250.
- Szymanowska, M., de Roon, F., Nijman, T., and van den Goorbergh, R. (2014). "An Anatomy of Commodity Futures Risk Premia." *Journal of Finance*, 69(1), 453–482.
- Ke, G., et al. (2017). "LightGBM: A Highly Efficient Gradient Boosting Decision Tree." *NeurIPS 30*.
- Hochreiter, S., and Schmidhuber, J. (1997). "Long Short-Term Memory." *Neural Computation*, 9(8), 1735–1780.
- Lundberg, S. M., and Lee, S.-I. (2017). "A Unified Approach to Interpreting Model Predictions." *NeurIPS 30*.
