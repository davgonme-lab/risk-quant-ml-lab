# Quarterly Earnings Forecasting and the Words of Management: Seasonal Random Walk, Foster and Brown-Rozeff Models versus Gradient Boosting on XBRL Quarters, and Whether the Tone and Guidance of 8-K Earnings Releases Help

Forecasting earnings is the first step of most equity valuations, and analysts' consensus is the usual input. Without analysts, the CFA curriculum's equity readings fall back on **time-series models** of reported earnings. Quarterly earnings are seasonal, so the classic models work on **seasonal differences** (this quarter against the same quarter a year earlier):

- **Seasonal random walk:** next quarter's EPS equals EPS of the same quarter last year.
- **Foster (1977):** the seasonal random walk plus a drift and an AR(1) term in seasonal differences.
- **Brown and Rozeff (1979):** an ARIMA(1,0,0)×(0,1,1)$_4$ model, with a seasonal moving-average term that lets part of last year's surprise fade.

Firms also tell investors what they expect. The **earnings release**, furnished on Form 8-K under Item 2.02 (usually as Exhibit 99.1), comes with management's commentary, and often **guidance** that is raised, maintained or lowered.

This notebook asks two questions on real companies:

1. **Do the classic models still compete with machine learning?** The three time-series models are compared with a pooled LightGBM trained on the EPS histories, revenue growth, past stock returns and size of all firms.
2. **Do management's words help?** Each earnings release is scored for **tone**, with a financial sentiment model applied to its forward-looking sentences, and for **guidance direction**, with rule-based detection of raised, maintained or lowered outlooks. Adding them to LightGBM shows whether the text carries information that the numbers do not.

**Data.** iShares Core S&P 500 (IVV) holdings; SEC EDGAR (XBRL frames for quarterly diluted EPS and revenue; submissions API and filing archives for 8-K earnings releases); Yahoo Finance (prices and splits); Hugging Face (financial sentiment model).

**Methods.** Seasonal random walk, Foster's model, Brown–Rozeff ARIMA, pooled LightGBM, transformer sentiment scoring, rule-based guidance extraction, out-of-time evaluation (scaled absolute errors, win rates, direction accuracy).

**Key output.** Which model forecasts next quarter's EPS best, how much the release text adds, and how often guidance raises and cuts are followed by matching surprises.

---

## Why it matters

Quarterly EPS for 150 randomly drawn S&P 500 companies (SEC XBRL, 2010–2026) is forecast one quarter ahead with the seasonal random walk, Foster's model, Brown–Rozeff ARIMA and pooled LightGBM, and 7,128 8-K earnings releases are scored for tone and guidance. Out of time (2020–2026), the classic models barely match the naive forecast, while LightGBM cuts errors by 8–10% and gets the direction right 69% of the time. The release text does not improve the point forecast, but it sorts outcomes: 70% of the most positive releases are followed by a quarter above the naive forecast against 52% of the most negative, and guidance raises by 67% against 57% for cuts.

## How to run

1. `conda activate quant-risk`. Put `SEC_USER_AGENT` and `FRED_API_KEY` in `.env` (FRED is required by the shared setup cell).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 3 hours on the first run (about an hour to download some 7,000 earnings releases from the SEC and two to score their tone on a CPU; both steps save progress and resume if interrupted); a few minutes afterwards).

## Data sources

| Data | Source |
|---|---|
| SEC EDGAR: XBRL frames, submissions API and filing archives | https://www.sec.gov/search-filings/edgar-application-programming-interfaces |
| iShares Core S&P 500 ETF (IVV) holdings | https://www.ishares.com/us/products/239726/ishares-core-sp-500-etf |
| Yahoo Finance via yfinance (prices and splits) | https://github.com/ranaroussi/yfinance |
| Hugging Face: financial news sentiment model (DistilRoBERTa) | https://huggingface.co/mrm8488/distilroberta-finetuned-financial-news-sentiment-analysis |

## Outputs (`outputs/`)

- `01_earnings_forecasts.png`
- `dashboard.html`
- `dashboard.png`
- `forecast_evaluation.csv`
- `guidance_and_surprises.csv`
- `release_text_measures.csv`
- `tone_quintiles_and_surprises.csv`

## Key assumptions

- Quarterly diluted EPS from XBRL frames, with the fourth quarter as annual minus the first three; seasonal comparisons spanning a stock split are dropped; errors scaled by the quarter-end share price.
- Models trained on forecasts made up to 2019 and tested on 2020Q1–2026Q3; Brown–Rozeff ARIMA(1,0,0)×(0,1,1)4 re-estimated each year per firm; LightGBM pooled across firms with a Huber loss.
- Release text: first EX-99 exhibit of each 8-K with Item 2.02; tone averaged over the first ten sentences and up to twenty forward-looking ones; guidance direction from counts of raise, cut and reaffirm keywords in sentences that mention guidance or outlook.

## Suggested commit plan

1. `earnings-forecasting-release-text: add S&P 500 sample, XBRL quarterly EPS and prices`
2. `earnings-forecasting-release-text: add 8-K earnings release download and text extraction`
3. `earnings-forecasting-release-text: add tone scoring and guidance detection`
4. `earnings-forecasting-release-text: add time-series models and LightGBM forecasts`
5. `earnings-forecasting-release-text: add guidance and tone analysis, dashboard and narrative`

## References

- U.S. Securities and Exchange Commission. EDGAR XBRL frames API, submissions API and filing archives (Form 8-K, Item 2.02). https://www.sec.gov/search-filings/edgar-application-programming-interfaces
- BlackRock iShares. iShares Core S&P 500 ETF (IVV), fund holdings. https://www.ishares.com/us/products/239726/
- Yahoo Finance. Historical prices and stock splits. https://finance.yahoo.com/
- Hugging Face. mrm8488/distilroberta-finetuned-financial-news-sentiment-analysis. https://huggingface.co/mrm8488/distilroberta-finetuned-financial-news-sentiment-analysis
- CFA Institute. CFA Program Level II curriculum, Equity Valuation: Industry and Company Analysis (forecasting earnings).
- Foster, G. (1977). Quarterly accounting data: Time-series properties and predictive-ability results. *The Accounting Review*, 52(1), 1–21.
- Brown, L. D., & Rozeff, M. S. (1979). Univariate time-series models of quarterly accounting earnings per share: A proposed model. *Journal of Accounting Research*, 17(1), 179–189.
- Bernard, V. L., & Thomas, J. K. (1989). Post-earnings-announcement drift: Delayed price response or risk premium? *Journal of Accounting Research*, 27, 1–36.
- Davis, A. K., Piger, J. M., & Sedor, L. M. (2012). Beyond the numbers: Measuring the information content of earnings press release language. *Contemporary Accounting Research*, 29(3), 845–868.
- Anilowski, C., Feng, M., & Skinner, D. J. (2007). Does earnings guidance affect market returns? The nature and information content of aggregate earnings guidance. *Journal of Accounting and Economics*, 44(1–2), 36–63.
- Ke, G., et al. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
