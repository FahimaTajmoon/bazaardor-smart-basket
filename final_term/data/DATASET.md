# Dataset: BazaarDor final-term project

## Source

- **Name:** Bangladesh - Food Prices
- **Publisher:** World Food Programme (WFP), on the Humanitarian Data Exchange (HDX)
- **Link:** https://data.humdata.org/dataset/wfp-food-prices-for-bangladesh
- **Licence:** CC BY-IGO (open data)
- **Type:** public, open-source secondary data (not created by the group)

## Files

| File | Rows | What it is |
|------|------|------------|
| `raw/wfp_food_prices_bgd.csv` | 34,489 | Original WFP file, downloaded and not edited. 1998–2026, 124 markets, 73 items, 16 columns |
| `processed/bazaardor_clean_prices.csv` | 20,820 | Cleaned data made by `bazaardor_price_analysis.ipynb`. Retail prices 2020–2026, 116 markets, 12 basket items |

## Columns in the processed file

| Column | Meaning |
|--------|---------|
| `date` | Month of the price (YYYY-MM-DD) |
| `year`, `month_num` | Year and month number, taken from `date` |
| `division`, `district`, `market` | Where the price was recorded |
| `latitude`, `longitude` | Market location |
| `category` | WFP food category |
| `item` | Basket item, e.g. Rice (coarse), Soybean oil, Egg (brown) |
| `unit` | kg, litre or dozen |
| `price` | Retail price in BDT per unit |

## Cleaning steps (raw → processed)

| Step | Rows after |
|------|-----------:|
| Raw data | 34,489 |
| Retail prices only | 33,623 |
| 2020 onwards | 29,253 |
| Drop division-level aggregates ("Dhaka Division" etc.) | 29,098 |
| Keep 12 basket items | 20,863 |
| One price per market, item and month (merge actual and aggregate) | 20,841 |
| Remove extreme outliers (3 × IQR) | 20,820 |

Units were also converted (100 KG and 500 G to per kg, eggs per piece to per dozen),
and inconsistent market names were fixed.
