# Power Query M-Code Transformation Log: Coffee Sales Analysis

Documentation detailing data cleaning and feature transformation steps executed using Power Query (M Language).

---

## 1. Source Data Loading & Type Casting

```m
let
    Source = Excel.Workbook(File.Contents("Data\coffee_sales_data.xlsx"), null, true),
    Coffee_Sheet = Source{[Item="Coffe_sales", Kind="Sheet"]}[Data],
    Promoted_Headers = Table.PromoteHeaders(Coffee_Sheet, [PromoteAllScalars=true]),
    Changed_Types = Table.TransformColumnTypes(Promoted_Headers, {
        {"date", type date},
        {"datetime", type datetime},
        {"cash_type", type text},
        {"card", type text},
        {"money", Currency.Type},
        {"coffee_name", type text}
    })
in
    Changed_Types
```

---

## 2. Temporal Feature Extraction

Extracted hourly timestamps and day-of-week classifications for time-series modeling:

```m
let
    // Extract hour of day
    Add_Hour = Table.AddColumn(Changed_Types, "hour_of_day", each Time.Hour(DateTime.Time([datetime])), Int64.Type),

    // Extract day name
    Add_Weekday = Table.AddColumn(Add_Hour, "Weekday", each Date.DayOfWeekName([date]), type text),

    // Classify Weekday vs Weekend
    Add_IsWeekend = Table.AddColumn(Add_Weekday, "Is_Weekend", each 
        if [Weekday] = "Saturday" or [Weekday] = "Sunday" then "Weekend" else "Weekday", type text)
in
    Add_IsWeekend
```

---

## 3. Data Cleansing & Missing Value Resolution

```m
let
    // Remove duplicate rows
    Removed_Duplicates = Table.Distinct(Add_IsWeekend),

    // Replace null product descriptions
    Replaced_Nulls = Table.ReplaceValue(Removed_Duplicates, null, "Unknown Product", Replacer.ReplaceValue, {"coffee_name"}),

    // Filter non-positive sales records
    Filtered_Sales = Table.SelectRows(Replaced_Nulls, each [money] > 0)
in
    Filtered_Sales
```
