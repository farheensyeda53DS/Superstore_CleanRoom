
# Power Query (M) — Superstore

## Create Parameter: DataFolder (Text)
- Name: `DataFolder`
- Type: Text
- Current Value: folder path to your data (default: `data/samples`)

---

## Orders
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "/orders.csv"),[Delimiter=",", Columns=20, Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    ToTable = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    ChangedTypes = Table.TransformColumnTypes(ToTable,{
        {"Order ID", type text},
        {"Order Date", type date},
        {"Ship Date", type date},
        {"Ship Mode", type text},
        {"Customer ID", type text},
        {"Customer Name", type text},
        {"Segment", type text},
        {"Country", type text},
        {"City", type text},
        {"State", type text},
        {"Postal Code", type text},
        {"Region", type text},
        {"Product ID", type text},
        {"Category", type text},
        {"Sub-Category", type text},
        {"Product Name", type text},
        {"Sales", type number},
        {"Quantity", Int64.Type},
        {"Discount", type number},
        {"Profit", type number}
    }),
    WithYear = Table.AddColumn(ChangedTypes, "Order Year", each Date.Year([Order Date]), Int64.Type),
    WithMonth = Table.AddColumn(WithYear, "Order Month", each Date.Month([Order Date]), Int64.Type),
    WithMonthName = Table.AddColumn(WithMonth, "Order Month Name", each Date.ToText([Order Date], "MMM"), type text)
in
    WithMonthName
```

## Returns
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "/returns.csv"),[Delimiter=",", Columns=2, Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    ToTable = Table.PromoteHeaders(Source, [PromoteAllScalars=true])
in
    ToTable
```

## People
```m
let
    Source = Csv.Document(File.Contents(DataFolder & "/people.csv"),[Delimiter=",", Columns=2, Encoding=65001, QuoteStyle=QuoteStyle.Csv]),
    ToTable = Table.PromoteHeaders(Source, [PromoteAllScalars=true])
in
    ToTable
```
