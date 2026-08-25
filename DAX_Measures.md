# DAX Measures Documentation
**AnalystLab Africa — Week 3, Part 4 | Sample Superstore Dataset**

These measures are written for a Power BI data model where the Raw Data table (from
`Superstore_Sales_Dashboard.xlsx`, sheet "Raw Data") has been loaded as a table named
**`RawData`**. Create each as a New Measure on the `RawData` table.

---

### 1. Total Sales
```dax
Total Sales = SUM(RawData[Sales])
```

### 2. Total Profit
```dax
Total Profit = SUM(RawData[Profit])
```

### 3. Total Orders
```dax
Total Orders = DISTINCTCOUNT(RawData[Order ID])
```

### 4. Profit Margin
```dax
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
```

### 5. Average Sales per Order
```dax
Avg Sales per Order = DIVIDE([Total Sales], [Total Orders], 0)
```

### 6. Average Profit per Order
```dax
Avg Profit per Order = DIVIDE([Total Profit], [Total Orders], 0)
```

### 7. Sales Growth % (year-over-year, requires a Year filter/slicer or a date table)
```dax
Sales Growth % =
VAR CurrentYearSales = [Total Sales]
VAR PriorYearSales =
    CALCULATE(
        [Total Sales],
        DATEADD(RawData[Order Date], -1, YEAR)
    )
RETURN
    DIVIDE(CurrentYearSales - PriorYearSales, PriorYearSales, BLANK())
```
> Note: `DATEADD` requires `RawData[Order Date]` to be marked as a Date column and, ideally,
> a continuous Date table marked as the model's date table (Modeling > Mark as Date Table).

### 8. Profit Growth % (year-over-year)
```dax
Profit Growth % =
VAR CurrentYearProfit = [Total Profit]
VAR PriorYearProfit =
    CALCULATE(
        [Total Profit],
        DATEADD(RawData[Order Date], -1, YEAR)
    )
RETURN
    DIVIDE(CurrentYearProfit - PriorYearProfit, PriorYearProfit, BLANK())
```

### 9. Loss-Making Orders (count of order LINES with negative profit)
```dax
Loss-Making Order Lines = CALCULATE(COUNTROWS(RawData), RawData[Profit] < 0)
```

### 10. Average Discount
```dax
Avg Discount = AVERAGE(RawData[Discount])
```

---

## How to add these in Power BI Desktop
1. Click on the `RawData` table in the **Fields** pane.
2. Home ribbon > **New Measure**.
3. Paste in the formula bar exactly as written above (the part after the `=` sign, keeping the
   measure name before it).
4. Press Enter. Repeat for each measure.
5. Drag `[Total Sales]`, `[Total Profit]`, etc. onto Card visuals for your KPI section.

## Why these measures (not just Power Query columns)
Measures recalculate dynamically based on whatever filters/slicers are active on the report page
(Year, Region, Category, Segment). A calculated *column* would freeze a single value per row and
would not respond to slicer selections — which is why KPIs and growth rates are built as
measures, not columns.
