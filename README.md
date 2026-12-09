# RealEstateIQ — Team Notebook Templates

This repository contains **empty, guided notebook templates**. Each member is expected to write and explain their own code.

## Dataset
Source: https://github.com/Waddah0-0/real-estate-price-prediction

Download `propertyfinder_egypt.csv` and place it at:
`data/raw/propertyfinder_egypt.csv`

The source README describes 39,713 listings and 53 columns, with both Buy and Rent records. Verify the actual CSV schema before writing code. The recommended main regression task is sale-price prediction on Buy listings; the team must agree and document the clustering population and features.

## Individual workbooks
- Member 1: dataset understanding and EDA
- Member 2: clustering preprocessing and K-Means
- Member 3: Agglomerative clustering and interpretation
- Member 4: regression preprocessing and Linear Regression
- Member 5: Random Forest regression and comparison
- Member 6: integration, reproducibility and final documentation

## Final course notebooks
The two notebooks under `notebooks/final/` are merge targets:
1. Clustering
2. Regression

The individual notebooks are workspaces. Once each member finishes, merge the relevant work into the two final notebooks. The course brief requires two notebooks, at least two ML models per notebook, preprocessing, suitable evaluation metrics, and individual discussion.

## Important collaboration rules
1. Keep the downloaded raw CSV unchanged.
2. Agree on column names, target definition, feature list and train/test split before model implementation.
3. Fit preprocessing only on training data for regression; never leak test information.
4. Use the same observations and feature representation when comparing clustering algorithms.
5. Document decisions, not just code and metric values.
6. Do not commit large datasets or model artifacts unless the team agrees; check dataset licensing and repository size first.
7. The notebooks contain TODO placeholders, not completed code.
