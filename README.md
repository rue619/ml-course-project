# RealEstateIQ — Property Price Prediction & Market Segmentation

Machine Learning course project (team of 6). Using Property Finder Egypt listings we answer two questions:

1. **Regression:** can we predict a property's sale price from its features?
2. **Clustering:** can we discover groups (segments) of similar properties?

## Final deliverables

| Notebook | Goal | Models | Metrics |
|---|---|---|---|
| `notebooks/final/NB1_Clustering.ipynb` | Market segmentation | K-Means, Agglomerative Clustering (Ward) | Silhouette Score, Davies–Bouldin Index |
| `notebooks/final/NB2_Regression.ipynb` | Sale-price prediction | Linear Regression, Random Forest Regressor (default and tuned) | MAE, MSE, RMSE, R² |

Both notebooks follow the same nine sections (objective, dataset, EDA, preprocessing, Model 1, Model 2, comparison,
conclusion/limitations, individual contribution notes) and run from the first cell to the last.

## Dataset

* **Source:** Property Finder Egypt listings (`propertyfinder_egypt.csv`), from the public repository
  `Waddah0-0/real-estate-price-prediction` on GitHub (https://github.com/Waddah0-0/real-estate-price-prediction).
* **Shared cleaned dataset** (`data/processed/buy_clean_shared.csv`, 17,865 listings): Buy listings only, missing price/area
  and repeated listings removed, areas under 20 m² and the extreme 0.5% of price per m² on each side removed.
* **Train/test split** for regression: `data/processed/train_ids.csv` (14,292 listings) and `test_ids.csv` (3,573 listings),
  shared by every regression model.
* **Clustering dataset** (`data/processed/buy_area_extended_736.csv`): the cleaned dataset with the placeholder area of
  20 m² corrected from the listing text for 736 listings (435 remain flagged as unresolved).
* The raw file is **not** stored in the repository (it is too large for GitHub). Download it into `data/raw/` only if you
  want to re-run Member 1's cleaning or Member 2's area audit; the final notebooks do not need it.

## Results

**Clustering (K = 4, same 3,000-listing sample for both models)**

| Model | Silhouette (higher is better) | Davies–Bouldin (lower is better) |
|---|---:|---:|
| K-Means | 0.245 | 1.372 |
| Agglomerative (Ward) | 0.223 | 1.420 |

K-Means on all 17,865 listings: Silhouette 0.244, Davies–Bouldin 1.385. The four segments are Cairo apartments, Cairo
villas, North Coast chalets and Red Sea (Hurghada) apartments. Separation is modest (Silhouette about 0.2), so the
segments overlap and are exploratory.

**Regression (shared test set, 3,573 listings)**

| Model | MAE (M EGP) | RMSE (M EGP) | R² (EGP) | R² (log price) |
|---|---:|---:|---:|---:|
| Baseline (mean) | 10.04 | 24.88 | -0.054 | 0.000 |
| Linear Regression | 5.96 | 15.77 | 0.577 | 0.611 |
| Random Forest (default) | 3.77 | 9.72 | 0.839 | 0.867 |
| Random Forest (tuned) | 3.74 | 10.73 | 0.804 | 0.873 |

The Random Forest clearly beats Linear Regression; tuning changes the result only slightly. Models are trained on
`log1p(price)`, so metrics are reported on both the log scale and the EGP scale. Exact numbers can differ in the last
decimals between package versions.

## Project structure

```
data/
  raw/                  original dataset (not in git; download it here if needed)
  processed/            shared cleaned data, split IDs and clustering outputs
notebooks/
  Member_1_Data_Understanding_EDA.ipynb
  individual/           notebooks of Members 2-5 (and Member 6's validation notebook)
  final/                NB1_Clustering.ipynb, NB2_Regression.ipynb  <-- final submission
reports/
  figures/final/        plots saved by the notebooks (nb1_*, nb2_*, and the members' plots)
  figures/tables/       result tables (CSV)
requirements.txt
```

## How to run

1. Install Python 3.12 and the packages (on Windows use `py -3.12 -m pip install -r requirements.txt`).
2. Open the project folder in VS Code or Jupyter.
3. Open `notebooks/final/NB1_Clustering.ipynb` (about 30 seconds) and `NB2_Regression.ipynb` (a few minutes, mostly the
   grid search) and choose **Restart & Run All**. The project folder is found automatically.

Random seed: `42` everywhere. Tested with Python 3.12, pandas 3.x, numpy 2.x, scikit-learn 1.9–1.10, seaborn 0.13.

## Team

| Member | Role |
|---|---|
| Member 1 — Basmala | Dataset & Data Lead |
| Member 2 — Raheel | Clustering preprocessing & K-Means |
| Member 3 — Mohamed | Agglomerative Clustering & interpretation |
| Member 4 — Habiba | Regression preprocessing & Linear Regression |
| Member 5 — Peter | Random Forest Regressor |
| Member 6 — Dema | Integration, evaluation & quality lead |

## References

* Property Finder Egypt dataset: https://github.com/Waddah0-0/real-estate-price-prediction
* scikit-learn documentation: https://scikit-learn.org/stable/
