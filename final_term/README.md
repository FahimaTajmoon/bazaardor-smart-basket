# BazarDor Smart Basket: final-term work

| File | What it is |
|------|------------|
| `lab07_pandas.ipynb` | Lab 07: Pandas inspection, filtering, sorting, aggregation and the final challenge |
| `lab08_matplotlib.ipynb` | Lab 08: line, scatter, bar, histogram, pie and subplot charts |
| `lab09_preprocessing.ipynb` | Lab 09: preprocessing for Checkpoint 2, from the original WFP file to model-ready data |
| `data/bazaardor_clean_prices.csv` | Cleaned dataset used by the Lab 07 and Lab 08 notebooks (20,820 rows, 12 columns) |
| `data/bazaardor_preprocessed.csv` | **Use this for the Checkpoint 2 models.** Made by Lab 09: 20,839 rows, item and division one-hot encoded, new features, target `price` (and `log_price`), not scaled |
| `data/train_scaled.csv`, `data/test_scaled.csv` | The same data split 80:20 (random_state=42), numerical features standardized with the scaler fitted on the training set only |
| `data/wfp_food_prices_bgd.csv` | Original WFP file, not edited |
| `data/DATASET.md` | Source, licence, columns and cleaning steps |
| `model_knn.ipynb` | Checkpoint 2, Minhazul: K-Nearest Neighbours from the original WFP file (Lab 9 preprocessing, scaling and K experiments; test MAE about Tk 5, R² 0.96) |
| `model_linear_regression.ipynb` | Checkpoint 2, Arif: Linear Regression with six preprocessing experiments (test MAE about Tk 6.4, R² 0.96) |
| `model_multiple_regression.ipynb` | Checkpoint 2, Suheli: Multiple Regression with item-year and item-month features (test MAE about Tk 6.7, R² 0.955) |
| `model_gradient_boosting.ipynb` | Checkpoint 2, Fahima: Gradient Boosting with lag features, tested on 2026 (MAE about Tk 10, R² 0.84) |
| `figures/` | Output figures of the models, used in the report |
| `report/` | Final-term project report (PDF, 5 pages) |
| `requirements.txt` | Python packages: `pip install -r requirements.txt` |

Dataset: *Bangladesh - Food Prices*, World Food Programme, from the Humanitarian Data Exchange
(https://data.humdata.org/dataset/wfp-food-prices-for-bangladesh), licence CC BY-IGO.

## How to run

- **Jupyter or VS Code:** open a notebook from this folder; it reads `data/bazaardor_clean_prices.csv`.
- **Google Colab:** File > Open notebook > GitHub, paste this repository's link and pick the notebook.
  It then reads the dataset from this repository on GitHub.

## Checkpoint 2 data

`lab09_preprocessing.ipynb` fixes two problems in `bazaardor_clean_prices.csv`:

- It merged **Amtali** (Barguna) and **Amtoli** (Brahmanbaria), two different markets about 200 km apart.
- It kept 4 impossible prices: atta at Tk 8.38, green chili at Tk 9.08 and garlic at Tk 34.23 in
  Patuakhali in March 2025, and potato at Tk 140 in Teknaf (7 times the national price).

The features are `latitude`, `longitude`, `month_num`, `time_index` (months since Jan 2020),
`dist_dhaka_km` and the `item_*` / `division_*` columns. The target is `price`. `date` and
`market` only identify the row, and `year` is already counted in `time_index`.
