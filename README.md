# Coffee Sales Analytics Dashboard

Developing an interactive Power BI dashboard to evaluate retail coffee sales performance, peak purchasing hours, product mix, and price elasticity simulation.

## Business Problem

Retail operations require visibility into temporal demand shifts and product revenue contributions:
- Identifying peak sales windows for operational staffing.
- Evaluating product mix demand across coffee variations.
- Simulating price elasticity impacts on overall revenue.

## Key Performance Indicators

| Metric | Measured Value |
|---|---|
| Total Revenue | 112,000 |
| Total Transactions | 3,200+ |
| Peak Demand Window | 10:00 AM |
| Primary Revenue Categories | Latte, Cappuccino |
| Weekday vs. Weekend Split | Weekday sales contribute 68% of total revenue |

## Data Pipeline & Modeling Architecture

1. **Power Query Preprocessing**: Data cleaning, date/time type enforcement, and temporal feature extraction documented in `PowerQuery_M_Log.md`.
2. **DAX Formulation**: Standard KPI measures, time intelligence (YoY/MoM), and price elasticity scenario modeling documented in `DAX_measures.md`.
3. **What-If Scenario Modeling**: Formulated parameters evaluating price adjustment elasticity assuming a baseline demand elasticity factor of -1.2.

## Project Structure

```
Coffee_Sales_Analysis/
├── Dashboard/
│   └── Coffee_Sales_Dashboard.pbix
├── Data/
│   └── coffee_sales_data.xlsx
├── Images/
│   └── dashboard_screenshots/
├── DAX_measures.md
├── PowerQuery_M_Log.md
└── README.md
```

## How to Explore

1. Download `Dashboard/Coffee_Sales_Dashboard.pbix` and open using Power BI Desktop.
2. Review DAX formulas in `DAX_measures.md`.
3. Inspect Power Query ETL steps in `PowerQuery_M_Log.md`.

## Author

Sanman Kadam  
MSc Statistics | Data Analyst
