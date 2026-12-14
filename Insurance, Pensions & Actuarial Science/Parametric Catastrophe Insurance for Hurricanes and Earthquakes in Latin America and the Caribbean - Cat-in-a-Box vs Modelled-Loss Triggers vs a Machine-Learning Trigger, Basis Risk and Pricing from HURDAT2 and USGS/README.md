# Parametric Catastrophe Insurance for Hurricanes and Earthquakes in Latin America and the Caribbean: Cat-in-a-Box vs Modelled-Loss Triggers vs a Machine-Learning Trigger, Basis Risk and Pricing from HURDAT2 and USGS

After a hurricane or an earthquake, a government needs cash within days, not the months it takes to adjust an indemnity claim. Parametric insurance pays quickly because it pays on a measured index, such as how strong a storm was and where it passed, not on the loss itself. The price of that speed is **basis risk**: the policy can pay when little was lost, or pay nothing after a disaster. This notebook builds three kinds of trigger from public hazard data and measures how often each one gets it wrong and how much each one costs.

**What it does.**

1. It reconstructs the wind and the ground shaking at 673 cities in 25 countries for every Atlantic and eastern Pacific storm since 1950 (HURDAT2) and every earthquake of magnitude 5.5 or more since 1900 (USGS).
2. It matches those events to the losses reported in EM-DAT since 1990.
3. It builds three triggers: a cat-in-a-box (storm category or earthquake magnitude inside zones around the main cities), a modelled-loss index (hazard × vulnerability curve × exposure) and a machine-learning index (LightGBM and a Keras network that predict the loss from hazard features).
4. It measures basis risk on the same insurance layer for all three, fitted on 1990–2007 and tested on 2008–2025.
5. It generates a stochastic catalogue of 100,000 years (perturbed historical tracks and a Gutenberg–Richter earthquake model), checks it against history, and prices each trigger for each country.

**Data.** HURDAT2 best tracks (NOAA National Hurricane Center), the USGS earthquake catalogue (ComCat), Natural Earth populated places, World Bank GDP and population, and EM-DAT disaster losses (CRED, UCLouvain; free registration, not redistributed).

**Methods.** A Holland parametric wind profile with radius of maximum wind and translation-speed asymmetry, an intensity prediction equation for earthquake shaking with a rupture-length correction, the Emanuel wind damage function and lognormal shaking fragility, isotonic calibration of box payouts, monotone-constrained gradient boosting and a neural network with grouped cross-validation and an out-of-time test, track-perturbation and Gutenberg–Richter catalogues, and expected-loss pricing with a risk load.

**Key output.** For each trigger, the share of qualifying losses it pays, its false alarms and missed events, and the basis risk in and out of time; the expected loss, attachment probability and premium of the same layer in each country; and how basis risk and price move with the attachment point.

---

## Why it matters

Parametric insurance lets a government get cash days after a hurricane or an earthquake, but it pays on an index, not on the loss. This notebook measures how far that gap goes. It rebuilds wind and shaking at 673 cities in 25 countries from HURDAT2 and USGS, matches the events to EM-DAT losses and compares three triggers on the same layer out of time (2008–2025). Modelled-loss and machine-learning indices cover about half of the losses an ideal indemnity cover would pay; a cat-in-a-box covers just over a third and does poorly on earthquakes. Machine learning does not beat the physical index out of time but helps at higher attachments. A 100,000-year catalogue that matches the historical rate of large events prices the cover at 0.05% of GDP a year in the Andean countries and 0.2–1.3% in the Caribbean islands.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` (only checked by the shared setup cell). The EM-DAT file is downloaded by hand after free registration (see section 6).
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 7 minutes on CPU).

## Data sources

| Data | Source |
|---|---|
| Atlantic and eastern Pacific best tracks, 1950–2025 (HURDAT2, NOAA National Hurricane Center) | https://www.nhc.noaa.gov/data/#hurdat |
| Earthquakes M5.5+ since 1900 (USGS ComCat) | https://earthquake.usgs.gov/fdsnws/event/1/ |
| Populated places and land polygons (Natural Earth) | https://github.com/nvkelso/natural-earth-vector |
| GDP, GDP per capita and population (World Bank API) | https://data.worldbank.org |
| Tropical cyclone and earthquake losses 1990–2025 (EM-DAT, CRED / UCLouvain; free registration, not redistributable) | https://public.emdat.be |

## Outputs (`outputs/`)

- `01_parametric_triggers.png`
- `attachment_sensitivity.csv`
- `basis_risk.csv`
- `basis_risk_by_peril.csv`
- `box_payout_tiers.csv`
- `catalogue_check.csv`
- `dashboard.html`
- `dashboard.png`
- `emdat_matching_summary.csv`
- `loss_by_hazard_intensity.csv`
- `ml_index_scores.csv`
- `pricing_by_country.csv`
- `vulnerability_calibration.csv`

## Key assumptions

- Exposure follows urban population (Natural Earth); losses are EM-DAT damage as a share of the GDP of the event year; an event with no EM-DAT record is a zero loss and a record without damage is left out.
- Holland wind profile with Willoughby radius of maximum wind and Vickery–Wadhera shape parameter, half the forward speed added on the right of the track; Allen–Wald–Worden intensity equation with a Wells–Coppersmith rupture-length correction.
- Emanuel wind damage curve and lognormal shaking fragility, fitted on 1990–2007; box tiers paid at the average layer payout of the training events (isotonic); loss indices paid through the layer; no payout below 2% of the limit.
- Layer from 0.25% to 2.5% of GDP; premium 2.5 times expected loss plus 0.15% of the limit, Wang transform (lambda 0.45) as a check; limits at 2025 GDP.
- Catalogue: 20 shifted and rescaled copies of every storm since 1950, Poisson storm counts; earthquakes resampled from the 1973–2025 catalogue with a truncated Gutenberg–Richter law (Mmax 9.5); 100,000 years.

## Suggested commit plan

1. `parametric-cat-insurance: add exposure, HURDAT2 wind footprints and USGS shaking`
2. `parametric-cat-insurance: add EM-DAT matching and hazard features by country`
3. `parametric-cat-insurance: add box, modelled-loss and machine-learning triggers with basis-risk tests`
4. `parametric-cat-insurance: add stochastic catalogue, pricing, attachment sensitivity and dashboard`

## References

### Finance and regulation

- Figueiredo, R., Martina, M. L. V., Stephenson, D. B., & Youngman, B. D. (2018). A probabilistic paradigm for the parametric insurance of natural hazards. *Risk Analysis, 38*(11), 2400–2414. https://doi.org/10.1111/risa.13122
- Lane, M., & Mahul, O. (2008). *Catastrophe risk pricing: An empirical analysis* (Policy Research Working Paper No. 4765). World Bank. https://openknowledge.worldbank.org/handle/10986/6900
- Wang, S. S. (2000). A class of distortion operators for pricing financial and insurance risks. *The Journal of Risk and Insurance, 67*(1), 15–36. https://doi.org/10.2307/253675
- Landsea, C. W., & Franklin, J. L. (2013). Atlantic hurricane database uncertainty and presentation of a new database format. *Monthly Weather Review, 141*(10), 3576–3592. https://doi.org/10.1175/MWR-D-12-00254.1
- Holland, G. J. (1980). An analytic model of the wind and pressure profiles in hurricanes. *Monthly Weather Review, 108*(8), 1212–1218. https://doi.org/10.1175/1520-0493(1980)108<1212:AAMOTW>2.0.CO;2
- Emanuel, K. (2011). Global warming effects on U.S. hurricane damage. *Weather, Climate, and Society, 3*(4), 261–268. https://doi.org/10.1175/WCAS-D-11-00007.1
- Allen, T. I., Wald, D. J., & Worden, C. B. (2012). Intensity attenuation for active crustal regions. *Journal of Seismology, 16*(3), 409–433. https://doi.org/10.1007/s10950-012-9278-7
- Jaiswal, K. S., & Wald, D. J. (2013). Estimating economic losses from earthquakes using an empirical approach. *Earthquake Spectra, 29*(1), 309–324. https://doi.org/10.1193/1.4000104

### Machine learning and deep learning

- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems, 30*. https://proceedings.neurips.cc/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html
- Duan, N. (1983). Smearing estimate: A nonparametric retransformation method. *Journal of the American Statistical Association, 78*(383), 605–610. https://doi.org/10.1080/01621459.1983.10478017
