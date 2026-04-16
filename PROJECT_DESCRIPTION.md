# Company Financials Dataset Analysis

## Project Overview
Comprehensive end-to-end data analysis of company financials dataset using Python. Applied a structured 10-step workflow to uncover sales trends, profitability drivers, and actionable business insights.

## Key Components
- **Data Processing**: Loaded & cleaned Financials.csv (handled missing values, date parsing, currency formatting).
- **EDA & Visualization**: Summary stats, correlations, distributions, bar plots, heatmaps using pandas, matplotlib, seaborn.
- **Feature Engineering**: Profit margin, discount %, COGS %, quarterly segmentation.
- **Analysis**: Groupby insights by segment (Government top performer), country (France/Germany lead), product (Carretera highest margin), time trends (Q4 peak).
- **Modeling**:
  - Linear Regression: Predicted profit from sales/discounts (R² = 0.69).
  - Prophet: 6-month sales forecasting.
  - KMeans: Product clustering by sales/margin.
  - Outlier detection via IQR.
- **Insights & Recommendations**:
  - Prioritize Government segment & top countries/products.
  - Optimize discounts, leverage seasonal Q4 peaks.
  - Monitor outliers, implement dashboards.

## Tech Stack
Python | pandas | numpy | matplotlib | seaborn | scikit-learn | Prophet

## Results
Identified high-impact opportunities boosting profitability. Full notebook: [Financial_Analysis.ipynb](Financial_Analysis.ipynb)

*Portfolio showcase of data wrangling, visualization, ML, and business analytics skills.*
