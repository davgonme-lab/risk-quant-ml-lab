# Pension Risk Transfer in Form 5500 Filings, 2009–2024: Annuity Buyouts, Lump-Sum Windows, the Cost of Termination and Machine-Learning Models of Which Plans De-Risk

A company with a traditional pension plan carries a long, bond-like liability on its balance sheet, and pays every year to insure it with the PBGC and to administer it. Since 2012 many sponsors have handed part or all of that liability to someone else. They buy annuities from an insurer, which then pays the pensions (a **buyout**), or they offer former employees a lump sum instead of a pension (a **lump-sum window**). Insurers report record volumes, but every transaction also leaves a trace in the plan's own Form 5500. This notebook follows sixteen years of those filings to measure how much risk was transferred, what it cost compared with the liability on the books, and which plans do it.

**What it does.**

1. It joins Schedule SB (actuarial data), Schedule H (the plan's financial statement) and the main Form 5500 for all large single-employer defined-benefit plans, plan years 2009–2024.
2. It identifies annuity purchases from payments to insurance carriers and lump-sum windows from unusually large direct distributions, and separates full terminations from partial retiree lift-outs.
3. It measures how many retirees a partial buyout removes and what a full termination costs relative to the funding target, on the plans' basis and at market rates.
4. It relates yearly transfer volumes to funded status and corporate bond rates.
5. It trains logistic regression, LightGBM and a Keras network to predict which plans will buy annuities in the following year, tested out of time, and explains the predictions with SHAP.

**Data.** Form 5500, Schedule SB and Schedule H public datasets (U.S. Department of Labor, EBSA), plan years 2009–2024; High Quality Market corporate bond spot rates (FRED).

**Methods.** Plan-year panel construction, event identification from cash flows, plan-level change analysis, duration-based remeasurement at market rates, out-of-time classification with logistic regression, LightGBM and a Keras network, average precision and lift, and SHAP attribution.

**Key output.** Yearly buyout and lump-sum volumes and counts; the share of retirees removed by partial buyouts; the cost of full termination relative to the liability; the link between volumes, funding and rates; and the accuracy and drivers of one-year buyout forecasts.

---

## Why it matters

Since 2012 U.S. companies have handed tens of billions of dollars of pension liabilities to insurers each year and offered lump sums to former employees. The plans' own Form 5500 filings record every one of these transfers. Sixteen years of filings show the waves of deals around the jumbo buyouts of 2012 and 2022, show that retiree lift-outs move the smallest pensions first (44% of retirees, 18% of the liability), and show that ending a plan now costs about what its liability is worth at market rates (101% in 2021–2024, against 112% in 2009–2012). Which plan will buy annuities next year can be ranked (Keras AUC 0.67; the top 5% buy at three times the average rate), but not predicted precisely.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (12-year HQM corporate spot rate). The Form 5500 datasets need no key; the first run downloads about 800 MB and keeps only a parquet subset.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 12 minutes on CPU the first time (downloads), 3 minutes afterwards).

## Data sources

| Data | Source |
|---|---|
| Form 5500, Schedule SB and Schedule H public datasets, plan years 2009–2024 (U.S. Department of Labor, EBSA) | https://www.dol.gov/agencies/ebsa/about-ebsa/our-activities/public-disclosure/foia/form-5500-datasets |
| 12-year High Quality Market corporate bond spot rate (HQMCB12YR) | https://fred.stlouisfed.org/ |

## Outputs (`outputs/`)

- `01_pension_risk_transfer.png`
- `buyout_drivers.csv`
- `buyout_model_scores.csv`
- `dashboard.html`
- `dashboard.png`
- `liftout_profile.csv`
- `termination_cost.csv`
- `transfer_volumes.csv`
- `volumes_funding_rates.csv`

## Key assumptions

- Large single-employer plans that file Schedule SB and Schedule H, with opening net assets and funding target above \$1 million; one filing per plan and year.
- Annuity purchase: payments to insurance carriers ≥ 5% of opening net assets; full buyout when all assets are distributed or the return is final; partial buyout otherwise.
- Lump-sum window: direct payouts ≥ 12% of opening assets and ≥ 2.5 times the plan's median ratio, in a non-final year.
- Termination cost: final-year payments to insurers and participants over the opening funding target, as filed and restated at the 12-year spot rate with an 11-year duration.
- Buyout model: next-year annuity purchase, trained on plan-years up to 2018 and tested on 2020–2023, without market-wide variables.

## Suggested commit plan

1. `pension-risk-transfer: add Form 5500, Schedule SB and Schedule H download and large-plan panel`
2. `pension-risk-transfer: add buyout, lift-out and lump-sum window identification`
3. `pension-risk-transfer: add lift-out profile and termination cost`
4. `pension-risk-transfer: add volumes against funding and rates`
5. `pension-risk-transfer: add next-year buyout models with SHAP`
6. `pension-risk-transfer: add charts, dashboard and narrative`

## References

### Finance and regulation

- Lin, Y., MacMinn, R. D., & Tian, R. (2015). De-risking defined benefit plans. *Insurance: Mathematics and Economics, 63*, 52–65. https://doi.org/10.1016/j.insmatheco.2015.03.028
- Rauh, J. D., Stefanescu, I., & Zeldes, S. P. (2020). Cost saving and the freezing of corporate pension plans. *Journal of Public Economics, 188*, 104211. https://doi.org/10.1016/j.jpubeco.2020.104211
- Blake, D., Cairns, A. J. G., & Dowd, K. (2006). Living with mortality: Longevity bonds and other mortality-linked securities. *British Actuarial Journal, 12*(1), 153–197. https://doi.org/10.1017/S1357321700004736
- Brown, J. R. (2008). Guaranteed trouble: The economic effects of the Pension Benefit Guaranty Corporation. *Journal of Economic Perspectives, 22*(1), 177–198. https://doi.org/10.1257/jep.22.1.177
- U.S. Department of Labor, Employee Benefits Security Administration. (2026). *Form 5500 datasets* [Data set]. https://www.dol.gov/agencies/ebsa/about-ebsa/our-activities/public-disclosure/foia/form-5500-datasets

### Machine learning and deep learning

- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/8a20a8621978632d76c43dfd28b67767-Abstract.html
- Kingma, D. P., & Ba, J. (2015). Adam: A method for stochastic optimization. *3rd International Conference on Learning Representations*. https://arxiv.org/abs/1412.6980
