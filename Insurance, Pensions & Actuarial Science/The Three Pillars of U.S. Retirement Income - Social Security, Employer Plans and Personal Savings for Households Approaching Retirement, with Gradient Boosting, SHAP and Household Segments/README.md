# The Three Pillars of U.S. Retirement Income: Social Security, Employer Plans and Personal Savings for Households Approaching Retirement, with Gradient Boosting, SHAP and Household Segments

Americans retire on three sources of income: Social Security, pensions and savings plans from employers, and whatever they have saved on their own. How much each one contributes, and who falls short, decides whether a household can keep its standard of living. This notebook builds those three pillars household by household for people approaching retirement and asks which households are on track.

**What it does.** For households in the 2022 Survey of Consumer Finances whose head is 50–61 and working, it projects income at 67:

1. **Pillar 1, Social Security:** the benefit formula applied to the household's earnings, with the 2026 bend points;
2. **Pillar 2, employer plans:** defined-contribution balances grown to 67 with continued contributions, plus a stylised pension for households covered by a defined-benefit plan;
3. **Pillar 3, personal savings:** IRAs and other financial assets.

Balances are turned into lifetime income with an inflation-indexed annuity priced on the Social Security life table and TIPS yields. The notebook then measures the **replacement rate**: retirement income as a share of current pay.

On top of the projections:

- **LightGBM with SHAP** explains which household characteristics go with low replacement rates;
- **k-means** groups households into readiness profiles.

**Data.** Federal Reserve Survey of Consumer Finances 2022 (summary extract); Social Security wage index, bend points, taxable maximum and 2023 period life table; FRED 10-year TIPS yield.

**Methods.** Social Security PIA formula, accumulation and annuitisation, weighted statistics across the SCF's five implicates, gradient boosting with grouped cross-validation, SHAP values and k-means clustering.

**Key output.** The share of income each pillar replaces, the share of households below common targets, the characteristics most associated with shortfalls, and four readiness segments.

---

## Why it matters

For 20.5 million U.S. households with a working head aged 50–61 (SCF 2022), Social Security, employer plans and personal savings are projected to 67 and converted into income with a real annuity at the TIPS yield. Half fall below a 70% replacement rate and a quarter below 50%. Social Security replaces 57% of pay in the lowest wage quintile but 12% in the highest, and the second and third quintiles are most exposed. LightGBM with SHAP shows that net worth, wages and coverage by a DB or DC plan drive shortfalls, and k-means finds that the 71% of households without a DB pension have median replacement below 60%.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (under a minute on CPU).

## Data sources

| Data | Source |
|---|---|
| Survey of Consumer Finances 2022, summary extract (Federal Reserve Board) | https://www.federalreserve.gov/econres/scfindex.htm |
| Wage index, bend points, taxable maximum and 2023 period life table (Social Security Administration) | https://www.ssa.gov/oact/ |
| 10-year TIPS yield, DFII10 (FRED) | https://fred.stlouisfed.org |

## Outputs (`outputs/`)

- `01_three_pillars.png`
- `dashboard.html`
- `dashboard.png`
- `overview.csv`
- `readiness_segments.csv`
- `replacement_by_quintile.csv`
- `shap_importance.csv`

## Key assumptions

- Career earnings follow the wage index, so AIME is current wages (capped at the 2026 taxable maximum) over 12; one earner per household, no spousal benefits.
- DC plans: current balance plus 10% of pay a year to 67; balances grow at 3% real; stylised DB pension of 1.5% × service from 30 to 67.
- Balances annuitised at 67 with a unisex real annuity on the SSA 2023 table at the latest TIPS yield; target replacement 70%.

## Suggested commit plan

1. `three-pillars-retirement: add SCF households and Social Security parameters`
2. `three-pillars-retirement: add three-pillar projections and replacement rates`
3. `three-pillars-retirement: add LightGBM with grouped cross-validation and SHAP`
4. `three-pillars-retirement: add readiness segments and dashboard`

## References

### Finance and regulation

- Holzmann, R., & Hinz, R. (2005). *Old-age income support in the 21st century: An international perspective on pension systems and reform*. World Bank. https://doi.org/10.1596/0-8213-6040-X
- Scholz, J. K., Seshadri, A., & Khitatrakun, S. (2006). Are Americans saving "optimally" for retirement? *Journal of Political Economy, 114*(4), 607–643. https://doi.org/10.1086/506335
- Biggs, A. G., & Springstead, G. R. (2008). Alternate measures of replacement rates for Social Security benefits and retirement income. *Social Security Bulletin, 68*(2), 1–19. https://www.ssa.gov/policy/docs/ssb/v68n2/v68n2p1.html
- Aladangady, A., Bricker, J., Chang, A. C., Goodman, S., Krimmel, J., Moore, K. B., Reber, S., Volz, A. H., & Windle, R. A. (2023). *Changes in U.S. family finances from 2019 to 2022: Evidence from the Survey of Consumer Finances*. Board of Governors of the Federal Reserve System. https://www.federalreserve.gov/publications/files/scf23.pdf
- Social Security Administration, Office of the Chief Actuary. (2026). *Benefit formula bend points*. https://www.ssa.gov/oact/COLA/bendpoints.html

### Machine learning and deep learning

- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html
- Lundberg, S. M., Erion, G., Chen, H., DeGrave, A., Prutkin, J. M., Nair, B., Katz, R., Himmelfarb, J., Bansal, N., & Lee, S.-I. (2020). From local explanations to global understanding with explainable AI for trees. *Nature Machine Intelligence, 2*(1), 56–67. https://doi.org/10.1038/s42256-019-0138-9
- Lloyd, S. (1982). Least squares quantization in PCM. *IEEE Transactions on Information Theory, 28*(2), 129–137. https://doi.org/10.1109/TIT.1982.1056489
