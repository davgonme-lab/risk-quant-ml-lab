# From PD to Risk-Weighted Assets, Step by Step: the Basel IRB Formula Taken Apart, then Applied to 300,000 Consumer Loans with Logistic, LightGBM, KNN and Neural-Network PD Models, a Master Scale and the Capital Cost of Model Choice

A bank on the internal-ratings-based (IRB) approach turns each borrower's probability of default (PD) into a capital requirement through one formula. It is short to write and easy to treat as a black box. A widely shared worked example follows a single corporate loan of USD 1 million with a 1% PD and 45% LGD:
1. the PD sets an asset correlation of 19.3%;
2. the correlation and a 1-in-1,000-year economic shock turn the 1% PD into a *stressed* PD of about 14%;
3. after subtracting the expected loss and adjusting for maturity, that gives a capital requirement of 7.4% of exposure;
4. multiplied by 12.5, the requirement becomes USD 925,000 of risk-weighted assets.

This notebook takes that chain apart and then puts it to work:

- **Step by step.** Every intermediate quantity of the example, computed and checked: correlation, maturity factor, stressed PD, capital *K*, risk weight, RWA, expected loss.
- **The shape of the functions.** Correlation, capital and risk weight against PD for corporates, SMEs, residential mortgages, qualifying revolving retail and other retail. The section shows why the capital curve is concave, and how sensitive RWA is to a change in PD.
- **A real portfolio.** The 307,511 consumer loans of the Home Credit dataset (cash loans and revolving loans), with four PD models competing on the same data: a logistic regression, LightGBM, a k-nearest-neighbour classifier and a multilayer perceptron. Their scores are mapped to a master scale of rating grades, each grade calibrated to its observed default rate, and RWA is computed grade by grade with the retail formulas.
- **The capital cost of model choice.** The same loans and the same average PD give different capital depending on how well the PD model separates good from bad borrowers. The section measures this effect (Jensen's inequality on a concave function), the effect of the number of grades, of calibration and LGD, and compares IRB with the standardised approach and the 72.5% output floor.

**Data.** Home Credit Default Risk application data (Kaggle; downloaded by hand into `data/home_credit/` at the repository root).

**Methods.** Basel IRB risk-weight functions (corporate, SME, residential mortgage, QRRE, other retail), Vasicek conditional PD, maturity adjustment, logistic regression, LightGBM, k-nearest neighbours, multilayer perceptron, AUC and Brier score, master-scale grading and calibration, binomial grade tests, standardised approach and output floor.

**Key output.** The worked example reproduced to the dollar; risk-weight curves by asset class; four PD models and their discrimination; grade-by-grade RWA of a 300,000-loan portfolio; how much capital a better PD model saves or costs.

---

## Why it matters

The Basel IRB formula taken apart on a USD 1 million corporate loan with a 1% PD: 19.3% correlation, 14.0% stressed PD, 7.39% capital and USD 923,168 of RWA. The chain is then applied to 307,511 consumer loans with four PD models. A more discriminating model lowers RWA on the same loans by 1.6–2.8%, because the capital function is concave, but calibration and LGD matter far more. Calibrating grades on an over-fitted model's own fitting scores would cut RWA by a false 17%. For this near-prime portfolio, IRB capital exceeds the standardised approach.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` in `.env` (required by the shared setup cell); the Home Credit file `application_train.csv.zip`, downloaded by hand from Kaggle into `data/home_credit/` at the repository root.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| Home Credit Default Risk application data (Kaggle) | https://www.kaggle.com/competitions/home-credit-default-risk |
| Basel Framework CRE31: IRB risk-weight functions | https://www.bis.org/basel_framework/chapter/CRE/31.htm |

## Outputs (`outputs/`)

- `01_pd_to_rwa_overview.png`
- `capital_by_approach.csv`
- `dashboard.html`
- `dashboard.png`
- `lightgbm_grade_rwa.csv`
- `pd_model_performance.csv`
- `portfolio_rwa_sensitivity.csv`
- `risk_weights_by_asset_class.csv`
- `worked_example_sensitivity.csv`
- `worked_example_steps.csv`

## Key assumptions

- Worked example: PD 1%, LGD 45%, EAD USD 1 million, maturity 2.5 years, corporate formula, 99.9% confidence.
- Portfolio: cash loans as other retail and revolving loans as QRRE; EAD = credit amount; downturn LGD 65%; PD floors 0.05% (0.10% for QRRE); sex and family status excluded from the features.
- Split 49% fitting / 21% calibration / 30% test, stratified by default; 12-grade master scale with log-spaced boundaries, grade PD = observed default rate on the calibration loans; standardised retail risk weight 75%, output floor 72.5%.

## Suggested commit plan

1. `pd-to-rwa-step-by-step: add the IRB formula step by step on the worked example`
2. `pd-to-rwa-step-by-step: add risk-weight curves by asset class`
3. `pd-to-rwa-step-by-step: add Home Credit data and four PD models`
4. `pd-to-rwa-step-by-step: add the master scale, calibration tests and grade-by-grade RWA`
5. `pd-to-rwa-step-by-step: add the capital effect of model choice, sensitivities and the output floor`
6. `pd-to-rwa-step-by-step: add charts, dashboard and narrative`

## References

- Basel Committee on Banking Supervision. (2005). *An explanatory note on the Basel II IRB risk weight functions*. Bank for International Settlements. https://www.bis.org/bcbs/irbriskweight.htm
- Basel Committee on Banking Supervision. (2017). *Basel III: Finalising post-crisis reforms*. Bank for International Settlements. https://www.bis.org/bcbs/publ/d424.htm
- Basel Committee on Banking Supervision. *The Basel Framework, CRE31: IRB approach – risk weight functions*. Bank for International Settlements. https://www.bis.org/basel_framework/chapter/CRE/31.htm
- Cover, T., & Hart, P. (1967). Nearest neighbor pattern classification. *IEEE Transactions on Information Theory*, 13(1), 21–27. https://doi.org/10.1109/TIT.1967.1053964
- Gordy, M. B. (2003). A risk-factor model foundation for ratings-based bank capital rules. *Journal of Financial Intermediation*, 12(3), 199–232. https://doi.org/10.1016/S1042-9573(03)00040-8
- Home Credit Group. (2018). *Home Credit Default Risk* [Data set]. Kaggle. https://www.kaggle.com/competitions/home-credit-default-risk
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. In *Advances in Neural Information Processing Systems 30* (pp. 3146–3154).
- Siddiqi, N. (2017). *Intelligent credit scoring: Building and implementing better credit risk scorecards* (2nd ed.). Wiley.
- Vasicek, O. (2002). The distribution of loan portfolio value. *Risk*, 15(12), 160–162.
