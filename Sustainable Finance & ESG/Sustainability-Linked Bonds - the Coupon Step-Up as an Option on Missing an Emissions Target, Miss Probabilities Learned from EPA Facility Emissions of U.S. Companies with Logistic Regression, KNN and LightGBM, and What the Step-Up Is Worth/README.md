# Sustainability-Linked Bonds: the Coupon Step-Up as an Option on Missing an Emissions Target, Miss Probabilities Learned from EPA Facility Emissions of U.S. Companies with Logistic Regression, KNN and LightGBM, and What the Step-Up Is Worth

A **sustainability-linked bond** (SLB) does not restrict how the money is spent. Instead, the issuer commits to a sustainability performance target (SPT) on a key performance indicator (KPI), typically a cut in its greenhouse-gas emissions by a given year, and promises to pay a higher coupon, usually 25 basis points more, for the remaining life of the bond if it misses. For the investor, an SLB is a conventional bond plus a **digital option on the issuer missing its own target**. Its value depends on one number: the probability of a miss.

Critics argue that issuers choose targets they would meet anyway and step-ups too small to matter, so that the option is close to worthless and the label costs the issuer nothing. This notebook puts numbers on that argument with real emissions data:

- it explains how SLBs work and how to value the step-up;
- it builds the emissions history of U.S. parent companies from the EPA's Greenhouse Gas Reporting Program (every large facility since 2010, allocated by ownership share);
- it creates every target an SLB issuer could have set (a base year, a horizon of three to five years and an annual cut of 1.5% to 6%) and records whether it was met;
- it learns the probability of a miss from what the issuer knew at the base year, with logistic regression, k-nearest neighbours and LightGBM, tested on later targets;
- it values the step-up for each company and shows how it depends on the ambition of the target relative to the company's own trend.

**Data.** U.S. EPA Greenhouse Gas Reporting Program (GHGRP), facility emissions by sector and gas and facility ownership by parent company, 2010–2023 (Envirofacts API); 5-year Treasury yield (FRED).

**Methods.** Ownership-weighted aggregation of facility emissions, construction of target–outcome panels, logistic regression, k-nearest-neighbour classification, LightGBM, out-of-time validation with AUC, Brier score and calibration, digital-option valuation of the coupon step-up.

**Key output.** Emissions histories of U.S. companies; miss rates by ambition and horizon; out-of-time accuracy and calibration of the three models; the value of a 25 bp step-up per company and its relation to target ambition.

---

## Why it matters

A sustainability-linked bond pays a higher coupon if the issuer misses its own target, so the step-up is a digital option on that miss. Building every emissions target 691 U.S. companies could have set from EPA facility data shows that targets are close to a coin flip for an outside investor (a 1.5% annual cut is missed four times in ten), that LightGBM ranks the risk best (out-of-time AUC 0.68) but no model foresaw the faster cuts of 2020–2023, and that a 25 bp step-up is worth only 8–12 cents per 100.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` in `.env` (5-year Treasury yield); the EPA data need no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes on first run (GHGRP tables from Envirofacts), under a minute from the cache).

## Data sources

| Data | Source |
|---|---|
| U.S. EPA Greenhouse Gas Reporting Program: facility emissions and parent companies (Envirofacts API) | https://www.epa.gov/ghgreporting/data-sets |
| 5-year Treasury constant-maturity yield (FRED) | https://fred.stlouisfed.org/series/DGS5 |

## Outputs (`outputs/`)

- `01_slb_overview.png`
- `calibration_lightgbm.csv`
- `company_emissions.csv.gz`
- `dashboard.html`
- `dashboard.png`
- `miss_drivers_shap.csv`
- `miss_rates_by_cut_and_horizon.csv`
- `model_evaluation_out_of_time.csv`
- `step_up_value_by_company.csv`
- `step_up_value_summary.csv`
- `targets_and_outcomes.csv.gz`

## Key assumptions

- Company emissions = ownership-weighted sum of facility emissions; suppliers of fuels and industrial gases excluded; companies with at least 3 facilities and 100 kt CO2e at the base year.
- Targets: base years 2013–2020, horizons of 3–5 years, annual cuts of 1.5%, 3%, 4.5% and 6%; miss if target-year emissions exceed the target; features use only information up to the base year.
- Reference SLB: five years, annual coupons, 25 bp step-up on the last coupon (observation at year 4), discounting at the current 5-year Treasury yield, miss independent of rates and default.

## Suggested commit plan

1. `sustainability-linked-bonds-step-up: add GHGRP download and ownership-weighted company emissions`
2. `sustainability-linked-bonds-step-up: add target–outcome panel and miss rates`
3. `sustainability-linked-bonds-step-up: add logistic, KNN and LightGBM miss models with out-of-time evaluation`
4. `sustainability-linked-bonds-step-up: add step-up valuation by company`
5. `sustainability-linked-bonds-step-up: add charts, dashboard and narrative`

## References

- Berrada, T., Engelhardt, L., Gibson, R., & Krueger, P. (2022). *The economics of sustainability linked bonds*. Swiss Finance Institute Research Paper No. 22-26.
- International Capital Market Association. (2024). *Sustainability-Linked Bond Principles: Voluntary Process Guidelines*. https://www.icmagroup.org/sustainable-finance/the-principles-guidelines-and-handbooks/sustainability-linked-bond-principles-slbp/
- Kölbel, J. F., & Lambillon, A.-P. (2022). *Who pays for sustainability? An analysis of sustainability-linked bonds*. SSRN Working Paper 4007629.
- Liberadzki, M., Jaworski, P., & Liberadzki, K. (2021). Spread analysis of the sustainability-linked bonds tied to an issuer's greenhouse gases emissions reduction target. *Energies*, 14(23), 7918.
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. In *Advances in Neural Information Processing Systems 30* (pp. 3146–3154).
- U.S. Environmental Protection Agency. *Greenhouse Gas Reporting Program (GHGRP): data sets and Envirofacts API*. https://www.epa.gov/ghgreporting/data-sets
- Brier, G. W. (1950). Verification of forecasts expressed in terms of probability. *Monthly Weather Review*, 78(1), 1–3.
