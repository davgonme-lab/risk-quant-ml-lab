# Deforestation from Space with Convolutional Networks: Land-Cover Classification on EuroSAT and Forest-Loss Detection on Landsat Composites from the Global Forest Change Map, with an EU Deforestation Regulation Screening of the Amazon Frontier

Banks and investors are now expected to know whether the farms, ranches and plantations they finance are clearing forest. The **EU Deforestation Regulation** (EUDR) bars cattle, soy, palm oil, cocoa, coffee, rubber and wood from the EU market if they were produced on land deforested after **31 December 2020**, and lenders to agribusiness are building the same screen into credit decisions. The evidence comes from satellites: free imagery covers every hectare of the planet, and convolutional neural networks (CNNs) can read it.

This notebook builds that capability in two steps:

- **Recognising land cover.** A CNN learns to tell forest from pasture, crops, rivers, roads and towns on **EuroSAT**: 27,000 labelled Sentinel-2 image patches from 34 European countries. It is compared with LightGBM and k-nearest neighbours on colour statistics.
- **Detecting forest loss on the Amazon frontier.** The **Global Forest Change** map (Hansen et al., University of Maryland) records, for every 30-metre pixel on Earth, the tree cover in 2000 and the year it was lost. It is published together with cloud-free Landsat composites of 2000 and of the latest year. A 30-kilometre strip across northern Mato Grosso, Brazil, is cut into one-kilometre patches. A CNN reads the two composites and predicts the share of each patch that lost its forest. It is compared with the classic vegetation-index change and with LightGBM on band statistics, on a part of the strip it never saw.
- **An EUDR screen.** Using the map's loss years, each patch is classified as forest-free since 2000, stable forest, cleared before the cut-off, or cleared after it. A lender would block the last group.

**Data.** EuroSAT RGB (Helber et al., via Zenodo); Global Forest Change 2000–2023 v1.11 (Hansen et al., University of Maryland, hosted on Google Cloud Storage): tree cover 2000, loss year, and Landsat first- and last-year composites.

**Methods.** Convolutional neural networks (PyTorch) with data augmentation, LightGBM and k-nearest neighbours on image statistics, the normalised difference vegetation index (NDVI), windowed reading of cloud-hosted GeoTIFFs, spatial train/test splits, ROC AUC, R² and confusion matrices.

**Key output.** Land-cover accuracy by class; forest-loss detection accuracy from imagery alone, by method; a map of predicted and actual loss; and the EUDR status of every square kilometre of the strip.

---

## Why it matters

A small CNN classifies EuroSAT land cover with 94% accuracy, against 87% for LightGBM on image statistics, with its edge in shape-defined classes such as highways and rivers. On a 1,100-km strip of the Amazon arc of deforestation, a CNN reading only the 2000 and 2023 Landsat composites explains 81% of the variation in forest loss across 1-km patches east of the training area (ROC AUC 0.93), against 36% for the NDVI drop. An EUDR screen finds 17% of the strip in patches with some clearing after the end-2020 cut-off; the CNN detects clearing but cannot date it.

## How to run

1. `conda activate quant-risk`. `.env` needs `FRED_API_KEY` in `.env` (required by the shared setup cell); EuroSAT (Zenodo) and the Global Forest Change tiles (Google Cloud Storage) need no key; `rasterio` reads the tiles.
2. Open the notebook, choose the **Python (quant-risk)** kernel, **Run All** (about 45 minutes on a laptop CPU (two CNNs); about 5 minutes once the trained results are stored).

## Data sources

| Data | Source |
|---|---|
| EuroSAT RGB (Helber et al., Zenodo) | https://zenodo.org/records/7711810 |
| Global Forest Change 2000–2023 v1.11 (Hansen et al., University of Maryland) | https://glad.earthengine.app/view/global-forest-change |

## Outputs (`outputs/`)

- `01_forest_loss_strip.png`
- `02_model_comparison.png`
- `dashboard.html`
- `dashboard.png`
- `eudr_screen.csv`
- `eurosat_accuracy.csv`
- `eurosat_cnn_confusion.csv`
- `forest_loss_by_year.csv`
- `forest_loss_detection.csv`
- `patches.csv`

## Key assumptions

- EuroSAT: random 80/20 split, a small CNN trained with flips and rotations; LightGBM and k-NN on per-channel means, deviations, percentiles and edge measures.
- Global Forest Change tile 10S_060W: a 1,024-row strip read with windowed GeoTIFF access; 32 × 32-pixel patches (about 1 km); forest in 2000 = tree cover ≥ 30%; models see the 2000 and 2023 composites (8 bands); trained west of 54°W, tested east of it.
- EUDR screen by patch: no forest in 2000 (< 10% forest), stable (< 5% lost), cleared before the cut-off (≥ 5% lost, all by 2020), some clearing after the cut-off (≥ 0.5% of the patch lost in 2021–2023).

## Suggested commit plan

1. `deforestation-cnn-eudr: add EuroSAT images and land-cover models`
2. `deforestation-cnn-eudr: add Global Forest Change strip and patches`
3. `deforestation-cnn-eudr: add forest-loss detection models`
4. `deforestation-cnn-eudr: add EUDR screen`
5. `deforestation-cnn-eudr: add charts, dashboard and narrative`

## References

- Hansen, M. C., Potapov, P. V., Moore, R., Hancher, M., Turubanova, S. A., Tyukavina, A., … Townshend, J. R. G. (2013). High-resolution global maps of 21st-century forest cover change. *Science*, 342(6160), 850–853. Data: Global Forest Change 2000–2023 v1.11, https://glad.earthengine.app/view/global-forest-change
- Helber, P., Bischke, B., Dengel, A., & Borth, D. (2019). EuroSAT: A novel dataset and deep learning benchmark for land use and land cover classification. *IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing*, 12(7), 2217–2226. Data: https://zenodo.org/records/7711810
- European Union. (2023). Regulation (EU) 2023/1115 on the making available on the Union market and the export from the Union of certain commodities and products associated with deforestation and forest degradation. *Official Journal of the European Union*, L 150.
- Tucker, C. J. (1979). Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127–150.
- LeCun, Y., Bengio, Y., & Hinton, G. (2015). Deep learning. *Nature*, 521(7553), 436–444.
- Ploton, P., Mortier, F., Réjou-Méchain, M., et al. (2020). Spatial validation reveals poor predictive performance of large-scale ecological mapping models. *Nature Communications*, 11, 4540.
- Ke, G., Meng, Q., Finley, T., Wang, T., Chen, W., Ma, W., Ye, Q., & Liu, T.-Y. (2017). LightGBM: A highly efficient gradient boosting decision tree. In *Advances in Neural Information Processing Systems 30*.
- Gillies, S., et al. *Rasterio: geospatial raster I/O for Python programmers*. https://rasterio.readthedocs.io/
