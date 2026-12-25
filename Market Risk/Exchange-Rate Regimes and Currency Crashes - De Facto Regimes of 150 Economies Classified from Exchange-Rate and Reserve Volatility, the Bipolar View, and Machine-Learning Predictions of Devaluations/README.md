# Exchange-Rate Regimes and Currency Crashes: De Facto Regimes of 150 Economies Classified from Exchange-Rate and Reserve Volatility, the Bipolar View, and Machine-Learning Predictions of Devaluations

The CFA curriculum lists the exchange-rate regimes a country can choose, from the most to the least rigid:
- **No separate currency:** dollarisation or a monetary union.
- **Hard pegs:** currency boards and conventional pegs.
- **Intermediate regimes:** bands, crawling pegs and managed floats.
- **Free floating.**

What countries **say** they do (de jure) often differs from what they **do** (de facto): many "floats" never let the currency move, and many "pegs" are devalued every few years. Classifications from data, such as Levy-Yeyati and Sturzenegger (2005), look at outcomes instead:
- **Fixed regime:** little exchange-rate volatility, but large reserve movements to defend it.
- **Float:** volatile exchange rates and quiet reserves.
- **Intermediate regime:** in between.

The "bipolar view" (Fischer, 2001) holds that intermediate regimes are the most crisis-prone, because they invite speculative attacks without the full commitment of a hard peg.

This notebook:

1. **Classifies de facto regimes** for about 150 economies, 1995–2024, from World Bank data: the volatility of exchange-rate changes and of their level, and the volatility of reserves relative to broad money, clustered with k-means. Dollarised economies and monetary unions are identified directly.
2. **Describes regimes and transitions:** how common each is and how often countries switch.
3. **Dates currency crashes** (Frankel and Rose, 1996): a depreciation of at least 25% in a year that is also 10 points larger than the year before.
4. **Tests the bipolar view:** crash frequency by regime.
5. **Predicts crashes** a year ahead with the regime and macro vulnerabilities, using logistic regression and LightGBM trained on 1997–2010 and tested on 2011–2024.

**Data.** World Bank World Development Indicators (official exchange rates, reserves, broad money, current account, inflation, growth, external debt, GDP).

**Methods.** De facto regime classification (k-means on volatility measures), transition matrices, Frankel–Rose crash dating, crash frequencies by regime, logistic regression, LightGBM, out-of-time evaluation.

**Key output.** The distribution of de facto regimes and its evolution, crash frequencies by regime, and how predictable currency crashes are.

---

## Why it matters

De facto exchange-rate regimes for 165 economies (World Bank, 1995–2024) are classified from the volatility of the exchange rate against the dollar or the euro and of reserves, Levy-Yeyati–Sturzenegger style. Hong Kong, Saudi Arabia, Denmark and Bulgaria come out fixed and the U.K., Japan, Mexico, Chile and Colombia floating. High-inflation crawls fell from 36% to 7% of economies, but intermediate regimes did not disappear. Among 143 currency crashes, intermediate regimes crash 2.9% of years against 2.0% for floats and 0.6% for pegs, in line with the bipolar view. Out of time (2011–2024), LightGBM ranks crashes with an AUC of 0.77, led by falling reserves, though most warnings remain false alarms.

## How to run

1. `conda activate quant-risk`. Put `FRED_API_KEY` in `.env` (required by the shared setup cell; the World Bank API needs no key).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 10 minutes (World Bank indicators for all countries on the first run; the API is slow at times and the notebook retries)).

## Data sources

| Data | Source |
|---|---|
| World Bank: World Development Indicators API and country classification | https://datahelpdesk.worldbank.org/knowledgebase/articles/889392 |

## Outputs (`outputs/`)

- `01_fx_regimes.png`
- `crash_prediction_test.csv`
- `crash_rate_by_regime.csv`
- `dashboard.html`
- `dashboard.png`
- `latest_crash_probabilities.csv`
- `regime_shares_by_year.csv`
- `regime_transitions.csv`
- `regimes_and_crashes_panel.csv`

## Key assumptions

- Annual averages; five-year windows for the volatility of exchange-rate changes (against the less volatile of dollar and euro) and of reserves scaled by broad money; euro-area members and dollarised economies classed as no separate currency.
- K-means with four clusters on the logs of the three volatility measures; the two middle clusters are labelled by reserve volatility (intervention): low = float, high = intermediate.
- Crash (Frankel–Rose): depreciation against the dollar of at least 25% that is 10 points above the previous year's, with three calm years between crashes; models trained on 1997–2010 and tested on 2011–2024.

## Suggested commit plan

1. `fx-regimes-currency-crashes: add World Bank exchange rates, reserves and macro data`
2. `fx-regimes-currency-crashes: add de facto regime classification with k-means`
3. `fx-regimes-currency-crashes: add regime shares and transitions`
4. `fx-regimes-currency-crashes: add crash dating, bipolar test and crash prediction`
5. `fx-regimes-currency-crashes: add charts, dashboard and narrative`

## References

- World Bank. World Development Indicators API (official exchange rate, reserves, broad money, current account, inflation, growth, external debt) and country classification. https://datahelpdesk.worldbank.org/knowledgebase/articles/889392
- CFA Institute. CFA Program Level I curriculum, Economics: Currency Exchange Rates (exchange-rate regimes).
- Levy-Yeyati, E., & Sturzenegger, F. (2005). Classifying exchange rate regimes: Deeds vs. words. *European Economic Review*, 49(6), 1603–1635.
- Reinhart, C. M., & Rogoff, K. S. (2004). The modern history of exchange rate arrangements: A reinterpretation. *Quarterly Journal of Economics*, 119(1), 1–48.
- Ilzetzki, E., Reinhart, C. M., & Rogoff, K. S. (2019). Exchange arrangements entering the twenty-first century: Which anchor will hold? *Quarterly Journal of Economics*, 134(2), 599–646.
- Fischer, S. (2001). Exchange rate regimes: Is the bipolar view correct? *Journal of Economic Perspectives*, 15(2), 3–24.
- Calvo, G. A., & Reinhart, C. M. (2002). Fear of floating. *Quarterly Journal of Economics*, 117(2), 379–408.
- Frankel, J. A., & Rose, A. K. (1996). Currency crashes in emerging markets: An empirical treatment. *Journal of International Economics*, 41(3–4), 351–366.
- Ke, G., et al. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
