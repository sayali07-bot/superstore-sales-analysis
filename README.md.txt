# Superstore Sales Performance Analysis

![Dashboard](dashboard/dashboard_main.png)

## Problem Statement
Where is the company making and losing money, and why? This project analyzes
9,994 order lines from 2014-2017 to find the drivers of profit and loss.

## Dataset
Sample Superstore dataset from Kaggle (9,994 rows, 21 columns).
Link: (paste the Kaggle URL)

## Tools Used
- **Python** (Pandas, NumPy, Seaborn, Matplotlib) for cleaning, feature engineering, and EDA
- **Excel** (Power Query, Pivot Tables, Slicers, SUMIFS, XLOOKUP) for analysis and dashboard

## Process
1. **Cleaning (Python):** fixed data types and column names, checked duplicates and nulls, created new columns (Year_Month, Discount_Band, Profit_Margin_%, Shipping_Days)
2. **Analysis (Excel):** built pivot tables for region, category, sub-category, discount band, customers, and segments
3. **Dashboard (Excel):** KPI cards, charts, and slicers for Region and Category

## Key Insights
1. Orders discounted above 20% lose about 135K combined, while undiscounted orders earn about 321K profit.
2. Tables (-17.7K), Bookcases (-3.5K), and Supplies (-1.2K) are loss-making sub-categories.
3. West has the best margin (14.9%), while Central is the weakest (7.9%).
4. (add one from your monthly trend)
5. (add one about customers or segments)

## Recommendations
- Cap discounts at 20% to protect margin.
- Review pricing and discount policy for Tables and Bookcases.
- Investigate why Central discounts and margins lag other regions.

## Repository Structure
```text
superstore-sales-analysis/
├── data/raw, data/cleaned
├── notebooks/
├── excel/
├── dashboard/
├── images/
└── README.md
```

## How to Use
Download `excel/Superstore_Analysis.xlsx` and open it in Excel to explore the slicers.

## Open this link to see web dashboard 
file:///C:/Users/SAYALI/Documents/superstore-sales-analysis/docs/index.html

## Author
Sayali Dabade | [LinkedIn]https://www.linkedin.com/in/sayali-dabade-138680231/ 
