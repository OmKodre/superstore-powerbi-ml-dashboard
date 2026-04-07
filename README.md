# Retail Intelligence & Customer Segmentation
## Superstore Sales Capstone — Python EDA + ML Pipeline → Power BI Dashboard

![Python](https://img.shields.io/badge/Python-3.9+-blue) ![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-yellow) ![ML](https://img.shields.io/badge/ML-KMeans%20%7C%20LinearRegression-green) ![Dataset](https://img.shields.io/badge/Dataset-Superstore%209994%20rows-orange)

---

## Project Overview

An end-to-end retail analytics pipeline built on the Kaggle Superstore Sales dataset (2014–2017). Raw transaction data is cleaned, analysed, and fed through multiple machine learning models in Python. The outputs are exported as CSVs and visualised in a 5-page interactive Power BI dashboard.

**Business questions answered:**
- Where is the business losing money despite generating revenue? (Profit Leakage)
- Who are our best customers — and who is about to leave? (RFM + K-Means)
- Which customers are at highest risk of churning? (Churn Scoring)
- What will revenue look like over the next 6 months? (Forecasting)

---

## Key Results

| Metric | Value |
|---|---|
| Dataset size | 9,994 rows × 21 columns |
| Clean dataset after preprocessing | 4,907 rows |
| Total Revenue (clean set) | $889,565 |
| Profit Margin | 10.1% |
| Unique Customers | 793 |
| Champion Customers | 103 |
| At-Risk Customers | 104 |
| High Churn Risk | 42 customers |
| Forecast RMSE | $8,990 |
| Forecast R² | 0.12 (trend direction model) |

---

## Tech Stack

| Layer | Tools |
|---|---|
| Data manipulation | pandas, numpy |
| Visualisation | matplotlib, seaborn |
| Machine Learning | scikit-learn (KMeans, LinearRegression, StandardScaler) |
| Model evaluation | silhouette_score, mean_squared_error, r2_score |
| Dashboard | Microsoft Power BI Desktop |
| Data bridge | CSV exports (3 files) |

---

## Repository Structure

```
retail-intelligence-capstone/
│
├── README.md                          ← This file
│
├── notebook/
│   └── superstore_capstone.ipynb      ← Main Python pipeline (all 10 sections)
│
├── data/
│   ├── raw/
│   │   └── Sample - Superstore.csv    ← Original dataset (source: Kaggle)
│   └── processed/
│       ├── 01_transactions_clean.csv  ← Cleaned fact table (Power BI input)
│       ├── 02_customer_rfm_segments.csv ← RFM scores + K-Means clusters + Churn
│       ├── 03_monthly_revenue_forecast.csv ← Actual + 6-month forecast
│       └── 04_test_set_actual_vs_predicted.csv ← Model evaluation data
│
├── outputs/
│   └── charts/
│       ├── 01_sales_region_category.png
│       ├── 02_monthly_revenue_trend.png
│       ├── 03_profit_vs_discount.png
│       ├── 04_heatmap_category_region.png
│       ├── 05_top_subcategories.png
│       ├── 06_rfm_segments.png
│       ├── 07_kmeans_elbow_silhouette.png
│       ├── 08_kmeans_clusters.png
│       └── 09_revenue_forecast.png
│
├── powerbi/
│   └── Retail_Intelligence_Dashboard.pbix  ← Power BI report file
│
└── docs/
    └── PowerBI_Dashboard_Guide.docx   ← Step-by-step build guide for all 5 pages
```

---

## How to Run the Python Notebook

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Steps
1. Clone this repository
2. Place `Sample - Superstore.csv` in the root folder (or update the path in Section 2)
3. Open `notebook/superstore_capstone.ipynb` in Jupyter or VS Code
4. Run all cells top to bottom
5. Outputs will be saved to `data/processed/` and `outputs/charts/`

---

## How to Open the Power BI Dashboard

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Open `powerbi/Retail_Intelligence_Dashboard.pbix`
3. If prompted about data source paths, go to **Home → Transform Data → Data Source Settings** and update the file paths to your local `data/processed/` folder
4. Click **Refresh** to reload all data

---

## Python Pipeline — Section Summary

| Section | What it does |
|---|---|
| 0 — Imports | pandas, numpy, matplotlib, seaborn, sklearn |
| 1 — Configuration | Chart styling, output folder creation |
| 2 — Data Loading | Read CSV with latin-1 encoding |
| 3 — Column Standardisation | Rename map for multiple CSV variants |
| 4 — Data Cleaning | Date parsing, outlier removal (IQR), deduplication |
| 5 — EDA | 5 charts: region, category, trend, discount, heatmap |
| 6 — Feature Engineering | 6 derived columns: margin, discount flag, weekend flag |
| 7 — RFM Analysis | Recency/Frequency/Monetary scoring, 7 customer segments |
| 8 — K-Means Clustering | Elbow + silhouette, K=4 final model, cluster labelling |
| 9 — Churn Risk Scoring | Weighted composite score, 3-tier classification |
| 10 — Sales Forecasting | Linear regression, 80/20 split, 6-month forecast |
| 11 — Export | 3 CSVs for Power BI, 9 charts saved |

---

## Power BI Dashboard — Page Summary

| Page | Title | Key Visual |
|---|---|---|
| 1 | Executive Overview | Monthly trend + Region bar + Category donut |
| 2 | Profit Leakage & Discount Analysis | Scatter: Discount vs Profit with zero-line |
| 3 | Customer Segmentation (RFM + K-Means) | Bubble scatter: Recency vs Monetary by cluster |
| 4 | Churn Risk Dashboard | Traffic-light table: top at-risk customers |
| 5 | Sales Forecast | Actual vs Forecast line chart + model metrics |

---

## Key Findings

**Profit Leakage:** Tables, Bookcases, and Supplies generate negative profit margins at discounts above 30%. The West region drives highest revenue but Furniture in the South shows the worst margin.

**Customer Segmentation:** 103 Champion customers (13%) drive a disproportionate share of revenue. 104 At-Risk customers have historically high spend but declining engagement.

**Churn Risk:** 42 customers (5.3%) are classified High Risk — Recency > 300 days with past Monetary > $500. Immediate re-engagement recommended.

**Forecast:** Linear regression captures the upward trend (R²=0.12) but not seasonal variance. Suitable for directional planning. A SARIMA or Prophet model would improve seasonal accuracy.

---

## Author

**Om Vinayak Kodre**
B.E. Computer Engineering — PCCOE Pune (2025) | CGPA 8.17
Published Research: ML Optimisation · Conversational AI / LLM

---

## Dataset Source

Kaggle Superstore Sales Dataset — [https://www.kaggle.com/datasets/vivek468/superstore-dataset-final](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

Licence: Public domain / Kaggle community dataset
