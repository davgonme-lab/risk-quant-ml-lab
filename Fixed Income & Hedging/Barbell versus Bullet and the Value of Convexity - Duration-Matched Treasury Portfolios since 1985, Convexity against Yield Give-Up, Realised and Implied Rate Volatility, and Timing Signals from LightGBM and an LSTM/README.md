# Barbell versus Bullet and the Value of Convexity: Duration-Matched Treasury Portfolios since 1985, Convexity against Yield Give-Up, Realised and Implied Rate Volatility, and Timing Signals from LightGBM and an LSTM

For an option-free bond, a 100 bp fall in yields lifts the price by more than a 100 bp rise lowers it, because the price–yield curve is convex. **Convexity** is the second-order term that duration misses.

A portfolio manager can buy the same duration in two ways:

- a **bullet**, concentrated at one maturity (a 10-year bond), or
- a **barbell**, split between a short and a long maturity (2-year and 30-year bonds) with the same duration.

The barbell has more convexity, so it gains relative to the bullet when yields move a lot. But the market charges for convexity: the barbell usually yields less. Whether convexity pays depends on whether rates move more than the yield give-up implies. This is the classic trade-off taught in treasury and ALM courses, and the question behind "would you give up 30 bp of yield for more convexity?".

The notebook:

1. Builds duration-matched **bullet and barbell portfolios** of zero-coupon Treasuries every month since 1985 from the Federal Reserve's fitted yield curve.
2. Measures the **excess return of the barbell** and splits it into **yield give-up (carry and roll-down), convexity and curve reshaping**.
3. Computes the **break-even volatility** that the give-up implies and compares it with **realised volatility** and the **MOVE index** of implied volatility.
4. Tests whether **OLS, LightGBM and an LSTM** can time the trade month by month, walk-forward.

**Data.** Federal Reserve Board, Gürkaynak–Sack–Wright zero-coupon Treasury yields (daily, 1 to 30 years); Yahoo Finance (ICE BofA MOVE index).

**Methods.** Zero-coupon pricing, duration and convexity, return attribution, break-even volatility, OLS, LightGBM and LSTM with expanding-window walk-forward, Diebold–Mariano tests.

**Key output.** How often and when the barbell beats the bullet; how much of its return comes from convexity; whether implied volatility prices convexity fairly; whether the trade can be timed.

---

## Why it matters

Treasury desks and ALM teams often face the choice between a bullet and a duration-matched barbell: more convexity, but less yield. Forty years of Federal Reserve zero-coupon curves show that convexity has not paid on average: the 2s–10s–30s barbell lagged the 10-year bullet by 72 bp a year, because it gave up about 140 bp of carry for 73 bp of convexity gains. It wins when rates move more than the yield give-up implies, and convexity was cheap in 2020–24 and expensive in 2010–14. OLS, LightGBM and an LSTM cannot forecast the monthly excess return better than its historical mean.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (the setup cell checks for it; the Federal Reserve yield file needs no key).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 5 minutes).

## Data sources

| Data | Source |
|---|---|
| Federal Reserve Board: Gürkaynak–Sack–Wright Treasury zero-coupon yield curve | https://www.federalreserve.gov/data/yield-curve-tables/feds200628_1.html |
| Yahoo Finance: ICE BofA MOVE index | https://finance.yahoo.com/ |

## Outputs (`outputs/`)

- `01_barbell_bullet.png`
- `attribution.csv`
- `dashboard.html`
- `dashboard.png`
- `monthly_returns.csv`
- `timing_forecasts.csv`
- `volatility_regimes.csv`

## Key assumptions

- Monthly constant-maturity portfolios of zero-coupon Treasuries since December 1985: 10-year bullet against a 2-year/30-year barbell (weights 5/7 and 2/7), and 5-year bullet against a 2-year/10-year barbell, both matched in value and duration; yields at fractional maturities interpolated linearly.
- Excess return split into carry (unchanged curve), convexity (one half of the convexity difference times the squared change in the bullet yield) and a residual for curve reshaping; break-even volatility from the yield give-up; realised volatility from daily changes in the 10-year zero yield.
- Next-month excess return forecast walk-forward from 2000 with expanding windows re-estimated each January; benchmarks zero and the historical mean; OLS, LightGBM (with the MOVE index) and an LSTM over 12 months; Diebold–Mariano tests.

## Suggested commit plan

1. `barbell-bullet-convexity: add Federal Reserve zero-coupon curves and MOVE index`
2. `barbell-bullet-convexity: add bullet and barbell portfolios with return attribution`
3. `barbell-bullet-convexity: add break-even volatility against realised and implied volatility`
4. `barbell-bullet-convexity: add walk-forward timing models`
5. `barbell-bullet-convexity: add charts, dashboard and narrative`

## References

- Gürkaynak, R. S., Sack, B., and Wright, J. H. (2007). "The U.S. Treasury Yield Curve: 1961 to the Present." *Journal of Monetary Economics*, 54(8), 2291–2304. Data: Federal Reserve Board, federalreserve.gov/data/yield-curve-tables.
- ICE BofA MOVE Index, via Yahoo Finance.
- Fabozzi, F. J. (2012). *Bond Markets, Analysis, and Strategies*, 8th ed. Pearson. Chapters on duration, convexity and yield-curve strategies.
- CFA Institute (2025). *CFA Program Curriculum Level III: Fixed Income Portfolio Management* (yield curve strategies: bullets, barbells and convexity).
- Ilmanen, A. (1995). "Convexity Bias and the Yield Curve." In *Understanding the Yield Curve*, Part 5. Salomon Brothers.
- Litterman, R., Scheinkman, J., and Weiss, L. (1991). "Volatility and the Yield Curve." *Journal of Fixed Income*, 1(1), 49–53.
- Tuckman, B., and Serrat, A. (2022). *Fixed Income Securities: Tools for Today's Markets*, 4th ed. Wiley.
- Diebold, F. X., and Mariano, R. S. (1995). "Comparing Predictive Accuracy." *Journal of Business & Economic Statistics*, 13(3), 253–263.
- Ke, G., et al. (2017). "LightGBM: A Highly Efficient Gradient Boosting Decision Tree." *NeurIPS 30*.
- Hochreiter, S., and Schmidhuber, J. (1997). "Long Short-Term Memory." *Neural Computation*, 9(8), 1735–1780.
