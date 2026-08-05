# DAX Measures Documentation — Coffee Sales Dashboard

This document catalogs all DAX measures used in the Coffee Sales Analysis Power BI dashboard, organized by category.

---

## 📊 Core KPI Measures

### Total Revenue
```dax
Total Revenue = SUM(Coffe_sales[money])
```
**Purpose**: Primary revenue metric. Sum of all transaction amounts.  
**Used in**: KPI card, all revenue-based visuals.

### Total Cups Sold
```dax
Total Cups Sold = COUNTROWS(Coffe_sales)
```
**Purpose**: Total number of transactions (proxy for units sold).

### Average Order Value (AOV)
```dax
Average Order Value = DIVIDE([Total Revenue], [Total Cups Sold], 0)
```
**Purpose**: Revenue per transaction. Key indicator of pricing effectiveness.

---

## 🕐 Time-Based Measures

### Peak Sales Hour
```dax
Peak Sales Hour =
CALCULATE(
    MAX(Coffe_sales[hour_of_day]),
    TOPN(1, ALL(Coffe_sales[hour_of_day]), [Total Revenue], DESC)
)
```
**Purpose**: Identifies the single hour generating the most revenue.  
**Result**: 10 AM consistently.

### Weekday Revenue
```dax
Weekday Revenue =
CALCULATE([Total Revenue], Coffe_sales[Weekday] IN {"Mon", "Tue", "Wed", "Thu", "Fri"})
```

### Weekend Revenue
```dax
Weekend Revenue =
CALCULATE([Total Revenue], Coffe_sales[Weekday] IN {"Sat", "Sun"})
```

---

## 📈 Time Intelligence (YoY / MoM)

### Month-over-Month Revenue Growth
```dax
MoM Growth % =
VAR CurrentMonth = [Total Revenue]
VAR PreviousMonth =
    CALCULATE(
        [Total Revenue],
        DATEADD(Coffe_sales[date], -1, MONTH)
    )
RETURN
    DIVIDE(CurrentMonth - PreviousMonth, PreviousMonth, 0)
```
**Purpose**: Tracks momentum. Positive = growth, Negative = decline.

### Year-over-Year Revenue
```dax
YoY Revenue =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR(Coffe_sales[date])
)
```

### YoY Growth %
```dax
YoY Growth % =
VAR CurrentYear = [Total Revenue]
VAR LastYear = [YoY Revenue]
RETURN
    DIVIDE(CurrentYear - LastYear, LastYear, 0)
```

---

## 🏆 Product Analysis

### Top Selling Product
```dax
Top Selling Product =
CALCULATE(
    MAX(Coffe_sales[coffee_name]),
    TOPN(1, ALL(Coffe_sales[coffee_name]), [Total Cups Sold], DESC)
)
```

---

## 🔮 What-If Parameter: Price Elasticity

### Price Adjustment Parameter
```dax
-- Created via Power BI What-If Parameter feature
-- Range: -20% to +30%, step: 5%
Price Adjustment = GENERATESERIES(-0.20, 0.30, 0.05)
```

### Simulated Revenue
```dax
Simulated Revenue =
VAR PriceChange = SELECTEDVALUE('Price Adjustment'[Price Adjustment], 0)
VAR Elasticity = -1.2
VAR DemandChange = PriceChange * Elasticity
VAR AdjustedRevenue = [Total Revenue] * (1 + PriceChange) * (1 + DemandChange)
RETURN
    AdjustedRevenue
```
**Logic**: Uses price elasticity of demand (-1.2) to estimate how demand changes when price changes.  
**Example**: +10% price → -12% demand → net revenue impact = -3.2%

### Revenue Impact
```dax
Revenue Impact = [Simulated Revenue] - [Total Revenue]
```
**Purpose**: Shows the ₹ change from the pricing scenario vs. baseline.

---

## 📝 Notes

- **Elasticity assumption** (-1.2) is a moderate value typical for specialty coffee. Adjust based on actual A/B test data if available.
- **SAMEPERIODLASTYEAR** requires a proper date table with continuous dates for accurate YoY calculations.
- All measures use `DIVIDE()` instead of `/` to handle division-by-zero gracefully.
