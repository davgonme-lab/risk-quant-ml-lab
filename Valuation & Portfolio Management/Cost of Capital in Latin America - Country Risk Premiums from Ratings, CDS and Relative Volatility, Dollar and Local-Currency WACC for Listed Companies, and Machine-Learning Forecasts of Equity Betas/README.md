# Cost of Capital in Latin America: Country Risk Premiums from Ratings, CDS and Relative Volatility, Dollar and Local-Currency WACC for Listed Companies, and Machine-Learning Forecasts of Equity Betas

The cost of capital is the hurdle every investment has to clear, and in Latin America it is where valuations most often go wrong. The textbook CAPM was built for a single, deep market. A project in Brazil or Colombia adds risks that a U.S. Treasury yield and a U.S. beta do not capture: sovereign default, capital controls, currency collapse and political shocks. Practitioners add a **country risk premium** (CRP), but there is no agreement on how to measure it or how to apply it, and the choices move a company's WACC by several percentage points.

This notebook makes those choices explicit and tests them with data:

- **Four ways to measure the CRP** for Argentina, Brazil, Chile, Colombia, Mexico and Peru: the sovereign rating's default spread scaled by relative equity volatility (Damodaran's method), the sovereign CDS spread scaled the same way, the relative volatility of each country's equity market, and the beta of the country's equity market to the S&P 500.
- **Three ways to apply it** to a company: added in full, scaled by the company's beta, or scaled by its sensitivity to its home market (a "lambda").
- **WACC in dollars and in local currency** for Latin American companies listed in New York, built from their own SEC filings (20-F in IFRS, or 10-K): synthetic ratings from interest coverage, market-value weights and marginal tax rates, converted to local currency with expected inflation differentials.
- **Which beta?** Betas estimated from two years of weekly returns are noisy. Raw, Blume-adjusted and Vasicek-shrunk betas are compared with ridge, k-nearest-neighbour and LightGBM forecasts of the beta realised over the *next* two years, out of time.

**Data.** Damodaran Online (country risk premiums, implied equity risk premium, ratings and default spreads, marginal tax rates); SEC EDGAR XBRL company facts (IFRS and U.S. GAAP financial statements); Yahoo Finance (ADR, ETF and exchange-rate prices, market capitalisations); IMF World Economic Outlook DataMapper (inflation forecasts); FRED (10-year Treasury yield).

**Methods.** CAPM with country risk premiums, relative-volatility and regression approaches, synthetic ratings, WACC with market weights, the Fisher parity for currency conversion, rolling weekly betas, Blume and Vasicek adjustment, ridge regression, k-nearest neighbours and LightGBM, out-of-time mean squared error.

**Key output.** Country risk premiums by method; each company's WACC in dollars and local currency under three conventions; and the best predictor of future betas.

---

## Why it matters

Four measures of the country risk premium disagree by more than 5 points for Argentina and by nearly a factor of three for Chile, and the market-beta approach gives none at all, because Latin American markets have betas below one against the S&P 500. Across 12 combinations of measure and convention, the dollar WACC of 31 New York-listed Latin American companies moves by a median of 2.9 points (median 9.7%, from 7.3% in Colombia to 15.6% in Argentina). For forecasting the next two years' beta, the simple Blume adjustment beats Vasicek shrinkage, ridge, k-nearest neighbours and LightGBM out of time.

## How to run

1. `conda activate quant-risk`. `.env` needs `SEC_USER_AGENT` and `FRED_API_KEY` in `.env`; Damodaran Online, IMF and Yahoo Finance need no key.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 1 minute with cached data; the first SEC download takes about 2 minutes).

## Data sources

| Data | Source |
|---|---|
| Damodaran Online: country risk premiums, ratings and default spreads, tax rates | https://pages.stern.nyu.edu/~adamodar/ |
| SEC EDGAR XBRL company facts API (20-F IFRS and 10-K statements) | https://www.sec.gov/edgar/sec-api-documentation |
| Yahoo Finance prices and market capitalisations (yfinance) | https://finance.yahoo.com/ |
| IMF World Economic Outlook DataMapper (inflation forecasts) | https://www.imf.org/external/datamapper/ |
| FRED 10-year Treasury yield (DGS10) | https://fred.stlouisfed.org/series/DGS10 |

## Outputs (`outputs/`)

- `01_latam_cost_of_capital_overview.png`
- `beta_forecast_accuracy.csv`
- `company_wacc.csv`
- `company_wacc_by_method_and_convention.csv`
- `country_median_wacc_by_choice.csv`
- `country_risk_premiums.csv`
- `dashboard.html`
- `dashboard.png`

## Key assumptions

- Risk-free = 10-year Treasury; mature-market ERP = Damodaran's implied ERP; relative-volatility and market-beta CRPs from five years of weekly country-ETF returns against the S&P 500; lambda = the company's beta on its country ETF, bounded to 0–2.
- Betas from 104 weeks of dollar returns of the New York listing, Blume-adjusted for the WACC; cost of debt = Treasury + synthetic-rating spread (Damodaran large-firm table) + sovereign default spread, after the country's marginal tax rate; weights from today's market value and the latest book borrowings.
- Local-currency WACC via the Fisher relation with average IMF inflation forecasts for the next five years; beta forecasts trained on quarter-ends 2010–2016 and tested from 2019 on 42 listings including banks.

## Suggested commit plan

1. `latam-cost-of-capital: add Damodaran, IMF, Yahoo and FRED inputs`
2. `latam-cost-of-capital: add country risk premiums by four methods`
3. `latam-cost-of-capital: add company financials from SEC filings and WACC`
4. `latam-cost-of-capital: add beta forecasting models`
5. `latam-cost-of-capital: add charts, dashboard and narrative`

## References

- Damodaran, A. (2025). *Country Risk: Determinants, Measures and Implications – The 2025 Edition*. SSRN Working Paper. Data: https://pages.stern.nyu.edu/~adamodar/
- Damodaran, A. (2012). *Investment Valuation* (3rd ed.). Wiley.
- Blume, M. E. (1971). On the assessment of risk. *Journal of Finance*, 26(1), 1–10.
- Vasicek, O. A. (1973). A note on using cross-sectional information in Bayesian estimation of security betas. *Journal of Finance*, 28(5), 1233–1239.
- Harvey, C. R. (1995). Predictable risk and returns in emerging markets. *Review of Financial Studies*, 8(3), 773–816.
- Fernández, P. (2024). *Survey: Market Risk Premium and Risk-Free Rate used for 96 countries*. IESE Business School working paper.
- Godfrey, S., & Espinosa, R. (1996). A practical approach to calculating costs of equity for investments in emerging markets. *Journal of Applied Corporate Finance*, 9(3), 80–90.
- International Monetary Fund. *World Economic Outlook DataMapper* (PCPIPCH). https://www.imf.org/external/datamapper/
- U.S. Securities and Exchange Commission. *EDGAR XBRL company facts API*. https://www.sec.gov/edgar/sec-api-documentation
