# Hedge Effectiveness Testing (Dollar-Offset & Regression)

A treasury that swaps its fixed-rate bonds to floating is hedged economically, but its reported income can still swing if the accounting does not recognise the hedge. Hedge accounting fixes that, but only if the treasury can prove, quarter after quarter, that the swap really offsets the bond. This notebook runs those tests on ten real hedges over three years and shows why some of them fail.

**What it does.** It designates ten fair-value hedges, each a fixed-rate bond from an MDB-style treasury portfolio hedged with a pay-fixed SOFR swap. Both legs are revalued every month for three years, and the effectiveness tests that hedge accounting requires are run on them.

**Data.** Live bond-level holdings of four iShares ETFs (bonds and their terms), three years of month-end Treasury yields (FRED `DGS*`) to rebuild the curve at every date, and ICE BofA OAS indices (FRED) to move each bond's credit spread.

**Methods.** Curve bootstrapping, swap and bond revaluation on clean prices, the cumulative dollar-offset test (80–125%), regression testing (slope, R², significance) and a prospective test on bootstrapped scenarios.

Two designations are compared: the benchmark-rate risk only, and the full fair value.

**Key output.** An effectiveness scorecard for each hedge relationship, the quarterly pass/fail map, the ineffectiveness booked to P&L, and the reasons hedges fail.

---

## Why it matters

An MDB swaps its bond portfolio to floating. Without hedge accounting, swaps through P&L and bonds at amortised cost or in OCI create artificial earnings volatility. Fair value hedge accounting (IFRS 9 §6.5.8, ASC 815) removes it, but only if the treasury documents the relationship and proves it is highly effective. This notebook builds that evidence and shows the two design choices that decide the outcome: what is designated, and how closely the swap matches the bond.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (under a minute).

## Data sources

| Data | Link |
|---|---|
| iShares holdings (GOVT 239468, AGZ 239457, MUB 239766, IGIB 239463) | `https://www.ishares.com/us/products/<id>/fund/latest-holdings.csv` |
| Treasury CMT yields (`DGS3MO` … `DGS30`) | https://fred.stlouisfed.org |
| ICE BofA OAS (`BAMLC0A1CAAA`, `BAMLC0A2CAA`, `BAMLC0A3CA`, `BAMLC0A4CBBB`) | https://fred.stlouisfed.org/series/BAMLC0A0CM |

## Outputs (`outputs/`)

| File | Content |
|---|---|
| `01_dollar_offset_map.png` | Quarterly cumulative dollar-offset, pass/fail, both designations |
| `02_paths_and_regressions.png` | Cumulative value changes and regressions for two relationships |
| `03_ineffectiveness_and_regression.png` | Ineffectiveness booked to P&L; regression slope vs R² |
| `hedge_effectiveness_scorecard.csv`, `dollar_offset_quarterly.csv`, `hedge_valuations_monthly.csv` | Scorecard and detail |

## Key assumptions

- SOFR curve = Treasury zero + constant swap-spread term structure, so SOFR–Treasury basis moves are absent.
- Each bond's spread history follows its rating index; bonds are treated as held since designation.
- Floating fixings use month-end curves.
- Both legs measured with the hypothetical-curve method (same date, current vs designation curve), so pull-to-par and swap carry do not distort the ratio.

## Suggested commit plan

1. `add README and hedge accounting test definitions`
2. `holdings ETL, rates and OAS history, curve bootstrap`
3. `hedge relationships, bond and swap valuation`
4. `dollar-offset and regression tests`
5. `prospective test, scorecard and executed outputs`

## References

### Finance and regulation

- International Accounting Standards Board. (2014). *IFRS 9 Financial instruments* (Chapter 6: Hedge accounting). IFRS Foundation. https://www.ifrs.org/issued-standards/list-of-standards/ifrs-9-financial-instruments/
- Finnerty, J. D., & Grant, D. (2002). Alternative approaches to testing hedge effectiveness under SFAS No. 133. *Accounting Horizons, 16*(2), 95–108. https://doi.org/10.2308/acch.2002.16.2.95
- Charnes, J. M., Koch, P., & Berkman, H. (2003). Measuring hedge effectiveness for FAS 133 compliance. *Journal of Applied Corporate Finance, 15*(4), 95–103. https://doi.org/10.1111/j.1745-6622.2003.tb00530.x
- Ederington, L. H. (1979). The hedging performance of the new futures markets. *The Journal of Finance, 34*(1), 157–170. https://doi.org/10.1111/j.1540-6261.1979.tb02077.x

### Machine learning and deep learning

- Efron, B., & Tibshirani, R. J. (1993). *An introduction to the bootstrap*. Chapman & Hall. https://doi.org/10.1201/9780429246593
- Seabold, S., & Perktold, J. (2010). Statsmodels: Econometric and statistical modeling with Python. In *Proceedings of the 9th Python in Science Conference* (pp. 92–96). https://doi.org/10.25080/Majora-92bf1922-011
