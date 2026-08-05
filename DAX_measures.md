# DAX Measures Documentation: Coffee Sales Dashboard

Catalog of DAX calculated measures and time intelligence expressions utilized in the Coffee Sales Power BI report.

---

## 1. Core KPI Measures

### Total Revenue
```dax
Total Revenue = SUM(Coffe_sales[money])
```
Sum of all transaction amounts.

### Total Cups Sold
```dax
Total Cups Sold = COUNTROWS(Coffe_sales)
```
Aggregate transaction volume.

### Average Order Value (AOV)
```dax
Average Order Value = DIVIDE([Total Revenue], [Total Cups Sold], 0)
```
Mean revenue generated per transaction.

---

## 2. Temporal & Segmentation Measures

### Peak Sales Hour
```dax
Peak Sales Hour =
CALCULATE(
    MAX(Coffe_sales[hour_of_day]),
    TOPN(1, ALL(Coffe_sales[hour_of_day]), [Total Revenue], DESC)
)
```
Identifies the specific hour producing maximum total sales volume.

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

## 3. Time Intelligence (YoY & MoM Growth)

### Month-over-Month Growth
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

### Year-over-Year Revenue
```dax
YoY Revenue =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR(Coffe_sales[date])
)
```

---

## 4. What-If Price Elasticity Simulation

### Price Adjustment Parameter
```dax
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
Simulates price elasticity impacts assuming an elasticity factor of -1.2.
