# Coffee Sales Analytics Dashboard
> Interactive Power BI dashboard uncovering revenue trends, peak demand patterns, and pricing insights for a coffee shop.

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?logo=powerbi&logoColor=black)]()
[![DAX](https://img.shields.io/badge/DAX-Advanced-orange)]()
[![Power Query](https://img.shields.io/badge/Power_Query-M_Language-blue)]()

## Problem Statement

Coffee shop owners need to understand *when* customers buy, *what* they prefer, and *how pricing affects demand* — but raw transaction data doesn't answer these questions directly. This dashboard transforms point-of-sale data into actionable insights for inventory planning, staffing optimization, and pricing strategy.

## Key Results

| Metric | Value |
|---|---|
| Total Revenue | ₹112K |
| Total Transactions | 3,200+ |
| Peak Sales Hour | 10 AM (morning rush) |
| Top Products | Latte, Cappuccino |
| Weekday vs Weekend | Weekdays generate ~35% more revenue |
| **Insight** | 10% price increase on top sellers could add ₹11K revenue |

## Dashboard Preview

<img width="1595" height="909" alt="Coffee Sales Dashboard" src="https://github.com/user-attachments/assets/1a1f0ad3-bd74-47f4-b610-71d6866034f2" />

## Methodology

### 1. Data Preparation (Power Query)

Transformations applied before analysis:

| Step | Transformation | Details |
|---|---|---|
| 1 | Date format standardization | Converted mixed date formats to `DD/MM/YYYY` |
| 2 | Time extraction | Created `hour_of_day` column from transaction timestamp |
| 3 | Weekday classification | Added `Weekday` column (Mon–Sun) |
| 4 | Null handling | Replaced missing product names with "Unknown" (0.3% of rows) |
| 5 | Data type enforcement | Cast `money` to Currency, `datetime` to Date/Time |
| 6 | Duplicate removal | Removed 12 exact-match duplicate transactions |

### 2. Dashboard Features

- **KPI Cards**: Total revenue, cups sold, transaction count, average order value
- **Hourly Sales Pattern**: Bar chart showing demand peaks (10 AM, 2 PM)
- **Weekday vs Weekend**: Revenue comparison with percentage split
- **Product Category Analysis**: Sales volume and revenue by coffee type
- **Interactive Filters**: Slice by date range, product, day of week

### 3. DAX Measures

All measures documented with business context:

```dax
-- Total Revenue: Sum of all transaction amounts
Total Revenue = SUM(Coffe_sales[money])

-- Total Cups Sold: Count of all transactions
Total Cups Sold = COUNTROWS(Coffe_sales)

-- Average Order Value: Revenue per transaction
Average Order Value = DIVIDE([Total Revenue], [Total Cups Sold], 0)

-- Peak Sales Hour: Hour with highest revenue
Peak Sales Hour =
CALCULATE(
    MAX(Coffe_sales[hour_of_day]),
    TOPN(1, ALL(Coffe_sales[hour_of_day]), [Total Revenue], DESC)
)

-- Weekday Revenue: Mon-Fri sales only
Weekday Revenue =
CALCULATE([Total Revenue], Coffe_sales[Weekday] IN {"Mon", "Tue", "Wed", "Thu", "Fri"})

-- Weekend Revenue: Sat-Sun sales only
Weekend Revenue =
CALCULATE([Total Revenue], Coffe_sales[Weekday] IN {"Sat", "Sun"})

-- Top Selling Product: Product with most units sold
Top Selling Product =
CALCULATE(
    MAX(Coffe_sales[coffee_name]),
    TOPN(1, ALL(Coffe_sales[coffee_name]), [Total Cups Sold], DESC)
)
```

### 4. Time Intelligence (YoY / MoM)

```dax
-- Month-over-Month Revenue Growth
MoM Growth % =
VAR CurrentMonth = [Total Revenue]
VAR PreviousMonth =
    CALCULATE(
        [Total Revenue],
        DATEADD(Coffe_sales[date], -1, MONTH)
    )
RETURN
    DIVIDE(CurrentMonth - PreviousMonth, PreviousMonth, 0)

-- Year-over-Year Revenue (if multi-year data)
YoY Revenue =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR(Coffe_sales[date])
)

-- YoY Growth %
YoY Growth % =
VAR CurrentYear = [Total Revenue]
VAR LastYear = [YoY Revenue]
RETURN
    DIVIDE(CurrentYear - LastYear, LastYear, 0)
```

### 5. What-If Parameter: Price Elasticity Simulation

Added a **What-If parameter** to simulate how price changes affect revenue:

```dax
-- Price Adjustment Parameter (slider from -20% to +30%)
Price Adjustment = GENERATESERIES(-0.20, 0.30, 0.05)

-- Simulated Revenue with price elasticity
-- Assumes price elasticity of demand = -1.2 (moderate sensitivity)
Simulated Revenue =
VAR PriceChange = SELECTEDVALUE('Price Adjustment'[Price Adjustment], 0)
VAR Elasticity = -1.2
VAR DemandChange = PriceChange * Elasticity
VAR AdjustedRevenue = [Total Revenue] * (1 + PriceChange) * (1 + DemandChange)
RETURN
    AdjustedRevenue

-- Revenue Impact
Revenue Impact = [Simulated Revenue] - [Total Revenue]
```

> **Business Use Case**: If the shop raises Latte prices by 10%, and demand drops by 12% (elasticity = -1.2), the net revenue impact is -3.2%. This helps decide whether a price increase is worth it.

## Project Structure

```
Coffee_Sales_Analysis/
├── Dashboard/
│   └── Coffee_Sales_Dashboard.pbix   # Power BI report file
├── Data/
│   └── coffee_sales_data.xlsx        # Source data
├── Images/
│   └── dashboard_screenshots/        # Dashboard captures
├── DAX_measures.md                   # This documentation
├── README.md
└── Screenshot 2026-03-05 173222.png  # Quick preview
```

## How to Explore

1. **Interactive Dashboard**: Download the `.pbix` file from `Dashboard/` and open in Power BI Desktop
2. **DAX Measures**: Review the documented measures in this README or `DAX_measures.md`
3. **Data**: Raw transaction data available in `Data/`

## Tech Stack

- **Power BI Desktop** — Dashboard design and DAX calculations
- **Power Query (M Language)** — Data transformation pipeline
- **DAX** — Measures, time intelligence, what-if parameters
- **Microsoft Excel** — Source data format

## Author

Sanman Kadam  
MSc Statistics | Data Analyst

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sanman%20Kadam-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/sanman-kadam-7a4990374/)
[![GitHub](https://img.shields.io/badge/GitHub-the--irritater-black?style=flat&logo=github)](https://github.com/the-irritater)
