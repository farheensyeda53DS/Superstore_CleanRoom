
# DAX Measures — Superstore

Create a dedicated measures table (Modeling → New Table):
```DAX
_ Measures = { "Use as container for measures only" }
```

Then create these measures in `_ Measures`:

```DAX
Total Sales := SUM(Orders[Sales])

Total Profit := SUM(Orders[Profit])

Total Orders := DISTINCTCOUNT(Orders[Order ID])

Profit Margin % := DIVIDE([Total Profit], [Total Sales])

Avg Order Value := DIVIDE([Total Sales], [Total Orders])

Sales LY := CALCULATE([Total Sales], DATEADD('Date'[Date], -1, YEAR))

Sales YoY % := DIVIDE([Total Sales] - [Sales LY], [Sales LY])

Sales 12M Rolling := 
CALCULATE(
    [Total Sales],
    DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -12, MONTH)
)

Contribution % by Category := 
DIVIDE( [Total Sales], CALCULATE([Total Sales], ALL(Orders[Category])) )

Returned Orders := 
CALCULATE(DISTINCTCOUNT(Orders[Order ID]), FILTER(Orders, RELATED(Returns[Returned]) = "Yes"))

Return Rate % := DIVIDE([Returned Orders], [Total Orders])
```

> Remember to create a proper Date table and mark it as date table:
```DAX
Date = 
ADDCOLUMNS(
    CALENDAR(DATE(2018,1,1), DATE(2026,12,31)),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMM"),
    "MonthNo", MONTH([Date]),
    "YearMonth", FORMAT([Date], "YYYY-MM")
)
```
