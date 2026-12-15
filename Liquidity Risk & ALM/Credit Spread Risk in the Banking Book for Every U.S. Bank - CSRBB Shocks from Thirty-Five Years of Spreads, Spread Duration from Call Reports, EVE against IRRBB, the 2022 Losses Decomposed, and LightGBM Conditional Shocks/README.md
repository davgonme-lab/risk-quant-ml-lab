# Credit Spread Risk in the Banking Book for Every U.S. Bank: CSRBB Shocks from Thirty-Five Years of Spreads, Spread Duration from Call Reports, EVE against IRRBB, the 2022 Losses Decomposed, and LightGBM Conditional Shocks

A bank's securities portfolio loses value for two different reasons. When risk-free rates rise, every fixed-rate bond falls: that is **interest rate risk in the banking book** (IRRBB), which supervisors have measured for years. When credit or liquidity premia widen, a corporate bond, a municipal bond or a mortgage-backed security falls even if Treasury yields do not move: that is **credit spread risk in the banking book** (CSRBB). European guidelines (EBA, 2022) now require banks to identify, measure and limit CSRBB separately; U.S. supervisors expect it within interest-rate risk management but set no standard shock. The two risks often arrive together, as in 2008 and 2020, and the bonds hit hardest are the long ones, which is where the 2022 losses of U.S. banks were concentrated.

**What it does.**
1. Reads the securities holdings of every FDIC-insured bank by asset class (Treasuries, agency debentures, mortgage-backed securities, municipal bonds, and corporate, asset-backed and other debt) and by remaining maturity, and turns the maturity buckets into a **spread duration** for each bank.
2. Calibrates a **CSRBB shock** for each asset class from 35 years of monthly spreads (Baa and Aaa corporate, mortgage, municipal) as the 99th percentile of 12-month widenings, and replays the worst historical years.
3. Computes, bank by bank, the loss in **economic value** from the spread shock, compares it with the IRRBB loss from a +200 bp parallel shock, and ranks banks by CSRBB loss as a share of Tier 1 capital.
4. Checks the arithmetic on real data: the change in banks' unrealised gains on available-for-sale securities from end-2021 to end-2022 is regressed on the predicted rate effect and spread effect.
5. Asks whether the size of the shock should depend on current conditions: a **LightGBM** 99% quantile model of the next 12-month widening, given today's spread level, its recent change, the VIX and the yield curve, is compared with the unconditional historical percentile out of sample.

**Data.** FDIC BankFind API (call-report securities by type, by maturity, amortised cost and fair value, Tier 1 capital) for September 2026, December 2021 and December 2022; FRED (Moody's Aaa and Baa yields over the 10-year Treasury, 30-year mortgage rate, Bond Buyer 20-bond municipal index, Treasury yields, VIX, 10-year minus 2-year slope).

**Methods.** Bucket-based spread duration, historical-simulation shock calibration, full-portfolio sensitivity, cross-sectional regression, LightGBM quantile regression with walk-forward evaluation.

**Key output.** Shock sizes by asset class; CSRBB and IRRBB losses for every U.S. bank; the 2022 decomposition; coverage of conditional versus unconditional shocks.

---

## Why it matters

Supervisors now ask banks to measure credit spread risk in the banking book separately from interest-rate risk. Applied to every U.S. bank's call-report securities, 99% spread shocks calibrated on 35 years of spreads cost USD 234 billion of economic value, half the loss from a +200 bp rate shock and two-thirds of it in mortgage-backed securities; the median bank would lose 7–10% of Tier 1. The 2022 unrealised losses confirm both effects but at about half the bucket-duration estimate, and a LightGBM conditional shock saves capital in calm years but under-covers when spreads break their history.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env`; the FDIC API needs no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| FDIC BankFind API: call-report securities and capital | https://api.fdic.gov/banks |
| FRED: Moody's Aaa and Baa spreads, mortgage rate, Bond Buyer 20, Treasury yields, VIX | https://fred.stlouisfed.org/ |

## Outputs (`outputs/`)

- `01_csrbb.png`
- `bank_level_losses.csv`
- `check_2022_regression.csv`
- `conditional_shock_coverage.csv`
- `csrbb_shocks.csv`
- `dashboard.html`
- `dashboard.png`
- `losses_by_bank_size.csv`
- `securities_mix.csv`
- `top10_csrbb_banks.csv`

## Key assumptions

- Asset classes from call-report fields: agency debentures = agency total minus mortgage-backed securities; other debt = total securities minus Treasuries, agencies, MBS and munis.
- Spread duration = 0.85 × midpoint of maturity or repricing buckets; mortgage securities capped at six years; book values used as market values.
- Shocks: 99th percentile of overlapping 12-month spread changes since 1990 (munis to 2016); Baa for other debt, Aaa for agency debentures, mortgage rate minus 10-year Treasury for MBS.
- IRRBB comparison: +200 bp parallel on all securities; 2022 check regresses the change in AFS unrealised gains on predicted rate and spread effects (HC1 errors).

## Suggested commit plan

1. `csrbb-us-banks: add call-report securities and spread histories`
2. `csrbb-us-banks: add bucket durations and CSRBB shocks`
3. `csrbb-us-banks: add bank-level CSRBB and IRRBB losses`
4. `csrbb-us-banks: check the sensitivities against 2022 unrealised losses`
5. `csrbb-us-banks: add LightGBM conditional shocks, charts and narrative`

## References

**Finance and regulation**

- Basel Committee on Banking Supervision. (2016). *Interest rate risk in the banking book* (Standards). Bank for International Settlements. https://www.bis.org/bcbs/publ/d368.htm
- Collin-Dufresne, P., Goldstein, R. S., & Martin, J. S. (2001). The determinants of credit spread changes. *The Journal of Finance, 56*(6), 2177–2207. https://doi.org/10.1111/0022-1082.00402
- European Banking Authority. (2022). *Guidelines specifying aspects related to the identification, evaluation, management and mitigation of the risks arising from potential changes of interest rates and of the assessment and monitoring of credit spread risk, of institutions' non-trading book activities* (EBA/GL/2022/14). https://www.eba.europa.eu/
- Jiang, E. X., Matvos, G., Piskorski, T., & Seru, A. (2024). Monetary tightening and U.S. bank fragility in 2023: Mark-to-market losses and uninsured depositor runs? *Journal of Financial Economics, 159*, 103899. https://doi.org/10.1016/j.jfineco.2024.103899
- Longstaff, F. A., Mithal, S., & Neis, E. (2005). Corporate yield spreads: Default risk or liquidity? New evidence from the credit default swap market. *The Journal of Finance, 60*(5), 2213–2253. https://doi.org/10.1111/j.1540-6261.2005.00797.x

**Machine learning and deep learning**

- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*, 3146–3154.
- Koenker, R., & Bassett, G. (1978). Regression quantiles. *Econometrica, 46*(1), 33–50. https://doi.org/10.2307/1913643
