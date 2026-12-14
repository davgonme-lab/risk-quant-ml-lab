# Commodity Futures Beyond Oil and Gold: Roll Yield, Contango and Backwardation in Agricultural, Livestock, Metal and Natural Gas Curves, Seasonality and Storage, a Carry Portfolio, and Forecasts of the Curve State

A futures price is tied to the spot price by the cost of carry: $F_{t,T} = S_t\, e^{(r + u - y)(T - t)}$, with $r$ the interest rate, $u$ the cost of storage and $y$ the **convenience yield**, the benefit of holding the physical commodity when it is scarce. When inventories are ample, futures for later delivery trade above nearby ones (**contango**); when they are tight, the curve slopes down (**backwardation**). A long futures investor earns the **roll yield** from selling an expiring contract and buying the next one: positive in backwardation, negative in contango. These are the CFA curriculum's sources of commodity futures returns: spot price change, roll yield and collateral yield.

This notebook measures them beyond oil and gold:

1. **Curves from every listed contract** for 18 commodities (grains, oilseeds, softs, livestock, base and precious metals, natural gas). Expired contracts are not on Yahoo, but listed contracts trade for years before delivery, so each date's curve can be rebuilt from the contracts still listed today.
2. **Roll yield, contango and backwardation**: the annualised slope between the two nearest contracts on each date, and how often each market is in each state.
3. **Seasonality and storage**: curve shapes by delivery month (new and old crop, winter gas), and the net convenience yield $y - u = r - \text{slope}$.
4. **Front-month returns since 2000**: average return, volatility and seasonality from the continuous front contracts.
5. **Carry across commodities**: a monthly long–short portfolio of the most backwardated against the most contango'd markets.
6. **Forecasting the curve a month ahead**: will a market be in backwardation in 21 trading days? Persistence, logistic regression and LightGBM, trained on the earlier dates and tested on the later ones.

**Data.** Yahoo Finance (listed futures contracts and continuous front contracts); FRED (3-month Treasury bill).

**Methods.** Cost-of-carry model, term-structure slope and roll yield, net convenience yield, seasonality by delivery and calendar month, carry portfolios, logistic regression, LightGBM, out-of-time evaluation (AUC, accuracy, Brier score).

**Key output.** Roll yields and the share of time in backwardation by commodity, seasonal curve shapes, the carry portfolio's returns, and how predictable the curve's state is a month ahead.

---

## Why it matters

From 247 listed contracts for 18 commodities, curves are rebuilt for 2021–2026 and the storage theory is checked: precious metals sit in contango equal to the interest rate (zero convenience yield), grains in steeper contango that pays for storage of ample stocks, and sugar, coffee and feeder cattle in near-permanent backwardation from tight supply. Seasonal shapes are large: corn's old-crop July trades above new-crop September, natural gas's October-to-November spread is +174% annualised. A cross-commodity carry portfolio earned no spread over the 28 months available, and the curve's state a month ahead is 96% persistence, which LightGBM essentially rediscovers.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` in `.env`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 15 minutes (several hundred futures contracts from Yahoo on the first run)).

## Data sources

| Data | Source |
|---|---|
| Yahoo Finance: futures contracts and continuous front-month series | https://finance.yahoo.com/ |
| FRED: 3-month Treasury bill (DTB3) | https://fred.stlouisfed.org/series/DTB3 |

## Outputs (`outputs/`)

- `01_commodity_curves_carry.png`
- `carry_portfolio_monthly.csv`
- `curve_slopes_daily.csv`
- `curve_state_forecast_test.csv`
- `dashboard.html`
- `dashboard.png`
- `front_returns_since_2000.csv`
- `roll_yield_by_commodity.csv`
- `slope_by_delivery_month.csv`

## Key assumptions

- Curves from contracts still listed today (expired contracts are not available), so past curves use deferred contracts; slopes only where two contracts are at most six months apart.
- Roll yield = −annualised log slope between the two nearest available contracts; net convenience yield = 3-month bill rate − slope.
- Investable returns from holding the nearest available contract and rolling 30 days before delivery; curve-state forecasts trained before May 2025 and tested from July 2025.

## Suggested commit plan

1. `commodity-futures-curves-carry: add listed futures contracts and continuous front-month prices`
2. `commodity-futures-curves-carry: add curve slopes, roll yield and net convenience yield`
3. `commodity-futures-curves-carry: add seasonal curve shapes and nearby price history since 2000`
4. `commodity-futures-curves-carry: add carry portfolio and curve-state forecasts`
5. `commodity-futures-curves-carry: add charts, dashboard and narrative`

## References

- Yahoo Finance. Futures contract and continuous front-month prices (CBOT, CME, COMEX, NYMEX, ICE US). https://finance.yahoo.com/
- Federal Reserve Bank of St. Louis. FRED: 3-Month Treasury Bill Secondary Market Rate (DTB3). https://fred.stlouisfed.org/series/DTB3
- CFA Institute. CFA Program Level I curriculum, Alternative Investments: Natural Resources; Level II, Commodities and Commodity Derivatives.
- Working, H. (1949). The theory of price of storage. *American Economic Review*, 39(6), 1254–1262.
- Kaldor, N. (1939). Speculation and economic stability. *Review of Economic Studies*, 7(1), 1–27.
- Gorton, G., & Rouwenhorst, K. G. (2006). Facts and fantasies about commodity futures. *Financial Analysts Journal*, 62(2), 47–68.
- Erb, C. B., & Harvey, C. R. (2006). The strategic and tactical value of commodity futures. *Financial Analysts Journal*, 62(2), 69–97.
- Gorton, G. B., Hayashi, F., & Rouwenhorst, K. G. (2013). The fundamentals of commodity futures returns. *Review of Finance*, 17(1), 35–105.
- Koijen, R. S. J., Moskowitz, T. J., Pedersen, L. H., & Vrugt, E. B. (2018). Carry. *Journal of Financial Economics*, 127(2), 197–225.
- Ke, G., et al. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
