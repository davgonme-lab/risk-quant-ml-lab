# Budget versus Actual: Price, Volume and Mix Variances for U.S. Manufacturing, and Anomaly Detection on Quarterly Line Items with Isolation Forests and Autoencoders against Fixed Thresholds

Every finance team closes the month by comparing actuals with the budget and explaining the gap. Two questions dominate:

1. **Why did revenue miss?** The standard answer is a **price–volume–mix** decomposition: how much of the gap comes from selling at different prices, from selling more or fewer units, and from selling a different mix of products.
2. **Which variances deserve attention?** Controllers usually flag any line that misses budget by more than a fixed percentage. That rule ignores how volatile each line normally is and how lines move together (revenue up with receivables up is normal; revenue up with receivables up *and* margins up sharply is not).

This notebook treats both with public data:

- **Part A, price–volume–mix.** U.S. manufacturing is treated as one company with 20 product lines (three-digit NAICS industries). Revenue is the Census value of shipments; volume is the Federal Reserve industrial production index of each industry; price is revenue per unit of volume. Each autumn a driver-based budget for the next year is set from data available then, by two methods (last year plus trailing growth, and exponential smoothing), and the following year's actuals are explained by price, volume and mix.
- **Part B, anomaly detection.** Quarterly income-statement and balance-sheet lines of U.S. listed companies (SEC XBRL) are compared with a driver budget; five detectors rank company-quarters by how unusual their variances are: fixed thresholds, robust z-scores, an **isolation forest**, an **autoencoder** (a neural network that learns what normal variance patterns look like) and **gradient boosting trained on synthetic misstatements**. Real misstatements are rare and unlabelled, so the detectors are tested on **injected** misstatements of three classic kinds: inflated sales with matching receivables, capitalised costs parked in inventory, and deferred overhead.

**Data.** FRED (Census M3 manufacturers' shipments by industry; Federal Reserve industrial production by industry; 1992–2026); SEC XBRL frames API (quarterly revenue, cost of revenue, SG&A, operating income, receivables and inventory of every filer, 2013–2025).

**Methods.** Driver-based budgeting, Holt–Winters exponential smoothing, price, volume and mix variances, robust z-scores, isolation forest, autoencoder in PyTorch, LightGBM on synthetic labels, synthetic misstatement injection, ROC AUC and precision at a fixed review budget.

**Key output.** How much of each year's revenue gap came from price, volume and mix; how accurate each budgeting method was; and which anomaly detector finds injected misstatements best at a realistic review budget.

---

## Why it matters

Treating U.S. manufacturing as one company with 20 product lines, an exponential-smoothing budget missed revenue by 5.2% a year (9.7% for last year plus trailing growth); about 60% of the miss came from price, 35% from volume and 2–3% from mix, with price driving the 2015 and 2021–2022 gaps and volume the 2020 one. On quarterly SEC line items of about 1,700 companies, fixed 10% thresholds find injected misstatements no better than chance; company-scaled z-scores find 9%, an autoencoder 17% and gradient boosting trained on synthetic misstatements 34% within a review budget of 5% of quarters (ROC AUC 0.78), catching over 40% of inflated sales and half of capitalised costs, but almost none of the deferred overhead.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` and `SEC_USER_AGENT` in `.env`.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 8 minutes on the first run (SEC downloads), 2 minutes afterwards).

## Data sources

| Data | Source |
|---|---|
| FRED: Census M3 manufacturers' shipments and Federal Reserve industrial production, by industry | https://fred.stlouisfed.org/ |
| SEC XBRL frames API (quarterly line items of all filers) | https://www.sec.gov/edgar/sec-api-documentation |

## Outputs (`outputs/`)

- `01_budget_variance_anomalies.png`
- `anomaly_detection_evaluation.csv`
- `budget_accuracy.csv`
- `dashboard.html`
- `dashboard.png`
- `detection_by_size.csv`
- `most_unusual_quarters_latest_year.csv`
- `price_volume_mix_by_year.csv`

## Key assumptions

- Manufacturing as one company: 20 three-digit NAICS lines; revenue = value of shipments; volume = industrial production rescaled to 2017 dollars; price = revenue per unit of volume.
- Budgets for each year set with data to the third quarter of the year before, by trailing growth and by damped-trend ETS; exact price, volume and mix split on annual totals.
- Company budgets = last year's quarter × the previous quarter's revenue growth; quarters 1–3 only; 3% of 2022–2025 quarters altered by 5–20% (fictitious sales, capitalised costs, deferred overhead); review budget 5% of quarters.

## Suggested commit plan

1. `budget-vs-actual-pvm-anomalies: add manufacturing shipments, production and price-volume-mix budgets`
2. `budget-vs-actual-pvm-anomalies: add quarterly SEC line items and variance features`
3. `budget-vs-actual-pvm-anomalies: add injected misstatements and five detectors`
4. `budget-vs-actual-pvm-anomalies: add evaluation by type and size and latest real flags`
5. `budget-vs-actual-pvm-anomalies: add charts, dashboard and narrative`

## References

- U.S. Census Bureau. Manufacturers' Shipments, Inventories, and Orders (M3), value of shipments by industry, via FRED. https://fred.stlouisfed.org/
- Board of Governors of the Federal Reserve System. Industrial Production and Capacity Utilization (G.17), by industry, via FRED. https://fred.stlouisfed.org/
- U.S. Securities and Exchange Commission. XBRL frames API. https://www.sec.gov/edgar/sec-api-documentation
- Horngren, C. T., Datar, S. M., & Rajan, M. V. (2015). *Cost Accounting: A Managerial Emphasis* (15th ed.). Pearson. (Sales-mix and sales-quantity variances.)
- Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation forest. *Proceedings of the IEEE International Conference on Data Mining*, 413–422.
- Hinton, G. E., & Salakhutdinov, R. R. (2006). Reducing the dimensionality of data with neural networks. *Science*, 313(5786), 504–507.
- Dechow, P. M., Ge, W., Larson, C. R., & Sloan, R. G. (2011). Predicting material accounting misstatements. *Contemporary Accounting Research*, 28(1), 17–82.
- Schreyer, M., Sattarov, T., Borth, D., Dengel, A., & Reimer, B. (2017). Detection of anomalies in large-scale accounting data using deep autoencoder networks. arXiv:1709.05254.
