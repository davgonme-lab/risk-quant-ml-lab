# Risk Profiling for Robo-Advice: Willingness and Ability to Take Risk in the Survey of Consumer Finances, a Suitability Questionnaire versus Machine-Learning Risk Scores, Stated versus Revealed Risk, and Suitable Allocations

An adviser has to know the client before recommending anything. The CFA curriculum's investment policy statement separates the client's **willingness** to take risk (attitudes and stated preferences) from the **ability** to bear it (time horizon, income stability, liquidity needs, wealth relative to goals), and when the two disagree it tells the adviser to follow the **lower** of the two and to educate the client. Standard III(C), suitability, requires that recommendations match both. Robo-advisers turn this into a short questionnaire and a score.

This notebook builds and tests such a process on real households:

1. **Data:** the Federal Reserve's **Survey of Consumer Finances** for 2019 and 2022, with each household's stated willingness to take financial risk, finances, demographics and portfolio.
2. **A risk-capacity questionnaire:** a points score from horizon, income stability, emergency savings, debt burden and wealth, as a typical robo-adviser would ask.
3. **A machine-learning risk score:** LightGBM predicting stated willingness from the same information plus financial knowledge and experience, trained on 2019 and tested on 2022, compared with the questionnaire and a logistic model.
4. **Revealed risk:** the share of financial assets households actually hold in stocks, compared with what they say and with both scores.
5. **Suitable allocations:** an equity share from willingness and from ability, the lower of the two as the recommendation, and how many households hold portfolios far from it.

**Data.** Federal Reserve Board, Survey of Consumer Finances 2019 and 2022 (summary extract public data).

**Methods.** Points-based suitability questionnaire, survey weights and multiple implicates, ordinal risk classes, logistic regression, LightGBM, out-of-time validation, weighted AUC and rank correlations, willingness-versus-ability allocation rules.

**Key output.** How well a questionnaire and an ML model recover stated risk tolerance; the gap between stated and revealed risk taking; and the share of households whose portfolios do not match a suitable allocation.

---

## Why it matters

On the Survey of Consumer Finances 2019 and 2022, 38–39% of U.S. households say they will take no financial risk and only 4% high risk. A five-item capacity questionnaire ranks unwilling households with an AUC of 0.68. Logistic regression and LightGBM, trained on 2019 and tested on 2022, reach 0.82. They correlate three times better with the equity share households actually hold (0.36 vs 0.10). Half of households are more able than willing and 15% more willing than able. Against the curriculum's lower-of-the-two allocation, only 47% of investors hold an equity share within 20 points.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env` (required by the shared setup cell; the data themselves need no key).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 2 minutes (two survey files from the Federal Reserve on the first run)).

## Data sources

| Data | Source |
|---|---|
| Federal Reserve: Survey of Consumer Finances 2019 and 2022, summary extract | https://www.federalreserve.gov/econres/scfindex.htm |

## Outputs (`outputs/`)

- `01_risk_profiling.png`
- `capacity_bands.csv`
- `dashboard.html`
- `dashboard.png`
- `portfolio_suitability_2022.csv`
- `risk_score_test_2022.csv`
- `stated_vs_revealed_risk.csv`

## Key assumptions

- Willingness in three classes from the survey's flags: no risk, some, high; all five implicates used with weights divided by five.
- Capacity questionnaire scored 0–10 from age, occupation, months of liquid assets, debt burden and net worth relative to income; sex, race and marital status excluded by design.
- Equity share = stocks held directly, in funds and in retirement accounts ÷ financial assets, for households with at least USD 10,000 of financial assets; recommended equity share = lower of willingness- and ability-based shares.

## Suggested commit plan

1. `robo-advice-risk-profiling: add Survey of Consumer Finances 2019 and 2022`
2. `robo-advice-risk-profiling: add risk-capacity questionnaire and capacity bands`
3. `robo-advice-risk-profiling: add out-of-year risk scores with logistic regression and LightGBM`
4. `robo-advice-risk-profiling: add stated vs revealed risk and suitable allocations`
5. `robo-advice-risk-profiling: add charts, dashboard and narrative`

## References

- Board of Governors of the Federal Reserve System. Survey of Consumer Finances, 2019 and 2022, summary extract public data. https://www.federalreserve.gov/econres/scfindex.htm
- CFA Institute. CFA Program Level I curriculum, Portfolio Management: The Portfolio Planning and Construction Process (investment policy statement, willingness and ability to bear risk).
- CFA Institute. Standards of Practice Handbook, Standard III(C): Suitability.
- Grable, J. E., & Lytton, R. H. (1999). Financial risk tolerance revisited: The development of a risk assessment instrument. *Financial Services Review*, 8(3), 163–181.
- Hanna, S. D., & Lindamood, S. (2004). An improved measure of risk aversion. *Financial Services Review*, 13(1), 27–45.
- Klement, J. (2015). Investor risk profiling: An overview. CFA Institute Research Foundation Briefs.
- Bhatia, A., Chandani, A., & Chhateja, J. (2020). Robo-advisory and its potential in addressing the behavioral biases of investors. *Journal of Behavioral and Experimental Finance*, 25, 100281.
- Bucher-Koenen, T., Hackethal, A., Koenen, J., & Laudenbach, C. (2021). Gender differences in financial advice. ECB Working Paper.
- Ke, G., et al. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
