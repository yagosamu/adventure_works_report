# 🧮 Medidas DAX – AdventureWorks Power BI

Este arquivo documenta todas as medidas DAX utilizadas no dashboard AdventureWorks.
As medidas estão organizadas por categoria, seguindo boas práticas de modelagem tabular
para facilitar leitura, manutenção e versionamento em GitHub.

---

## 📦 Volume & Operações

### Quantity Sold
```DAX
Quantity Sold =
SUM ( 'Sales Data'[OrderQuantity] )
```

### Quantity Return
```DAX
Quantity Return =
SUM ( 'Returns Data'[ReturnQuantity] )
```

### Total Orders
```DAX
Total Orders =
DISTINCTCOUNT ( 'Sales Data'[OrderNumber] )
```

### Total Customers
```DAX
Total Customers =
DISTINCTCOUNT ( 'Sales Data'[CustomerKey] )
```

### Bulk Orders
```DAX
Bulk Orders =
CALCULATE ( [Total Orders], 'Sales Data'[OrderQuantity] > 1 )
```

### Weekend Orders
```DAX
Weekend Orders =
CALCULATE ( [Total Orders], 'Calendar Lookup'[Weekend] = "Weekend" )
```

---

## 🔄 Returns & Qualidade

### Total Returns
```DAX
Total Returns =
COUNT ( 'Returns Data'[ReturnQuantity] )
```

### Return Rate
```DAX
Return Rate =
DIVIDE ( [Quantity Return], [Quantity Sold] )
```

### Bike Returns
```DAX
Bike Returns =
CALCULATE ( [Total Returns], 'Product Categories Lookup'[CategoryName] = "Bikes" )
```

### Bike Sales
```DAX
Bike Sales =
CALCULATE ( [Quantity Sold], 'Product Categories Lookup'[CategoryName] = "Bikes" )
```

### Bike Return Rate
```DAX
Bike Return Rate =
CALCULATE ( [Return Rate], 'Product Categories Lookup'[CategoryName] = "Bikes" )
```

---

## 💰 Receita, Custo & Lucro

### Average Retail Price
```DAX
Average Retail Price =
AVERAGE ( 'Product Lookup'[ProductPrice] )
```

### Overall Average Price
```DAX
Overall Average Price =
CALCULATE ( [Average Retail Price], ALL ( 'Product Lookup' ) )
```

### Total Revenue
```DAX
Total Revenue =
SUMX (
    'Sales Data',
    'Sales Data'[OrderQuantity]
        * RELATED ( 'Product Lookup'[ProductPrice] )
)
```

### Average Revenue per Customer
```DAX
Average Revenue per Customer =
DIVIDE ( [Total Revenue], [Total Customers] )
```

### Total Cost
```DAX
Total Cost =
SUMX (
    'Sales Data',
    'Sales Data'[OrderQuantity]
        * RELATED ( 'Product Lookup'[ProductCost] )
)
```

### Total Profit
```DAX
Total Profit =
[Total Revenue] - [Total Cost]
```

---

## ⏱ Time Intelligence

### YTD Revenue
```DAX
YTD Revenue =
CALCULATE ( [Total Revenue], DATESYTD ( 'Calendar Lookup'[Date] ) )
```

### Previous Month Revenue
```DAX
Previous Month Revenue =
CALCULATE ( [Total Revenue], DATEADD ( 'Calendar Lookup'[Date], -1, MONTH ) )
```

### Previous Month Orders
```DAX
Previous Month Orders =
CALCULATE ( [Total Orders], DATEADD ( 'Calendar Lookup'[Date], -1, MONTH ) )
```

### Previous Month Profit
```DAX
Previous Month Profit =
CALCULATE ( [Total Profit], DATEADD ( 'Calendar Lookup'[Date], -1, MONTH ) )
```

### 10-day Rolling Revenue
```DAX
10-day Rolling Revenue =
CALCULATE (
    [Total Revenue],
    DATESINPERIOD (
        'Calendar Lookup'[Date],
        MAX ( 'Calendar Lookup'[Date] ),
        -10,
        DAY
    )
)
```

### 90-day Rolling Profit
```DAX
90-day Rolling Profit =
CALCULATE (
    [Total Profit],
    DATESINPERIOD (
        'Calendar Lookup'[Date],
        MAX ( 'Calendar Lookup'[Date] ),
        -90,
        DAY
    )
)
```

---

## 🎯 Targets & Performance

### Revenue Target
```DAX
Revenue Target =
[Previous Month Revenue] * 1.1
```

### Order Target
```DAX
Order Target =
[Previous Month Orders] * 1.1
```

### Profit Target
```DAX
Profit Target =
[Previous Month Profit] * 1.1
```

### Revenue Target Gap
```DAX
Revenue Target Gap =
[Total Revenue] - [Revenue Target]
```

### Order Target Gap
```DAX
Order Target Gap =
[Total Orders] - [Order Target]
```

### Profit Target Gap
```DAX
Profit Target Gap =
[Total Profit] - [Profit Target]
```

---

## 🧪 Simulação de Preço

### Adjusted Price
```DAX
Adjusted Price =
[Average Retail Price]
    * ( 1 + 'Price Adjustment (%)'[Price Adjustment (%) Value] )
```

### Adjusted Revenue
```DAX
Adjusted Revenue =
SUMX (
    'Sales Data',
    'Sales Data'[OrderQuantity] * [Adjusted Price]
)
```

### Adjusted Profit
```DAX
Adjusted Profit =
[Adjusted Revenue] - [Total Cost]
```

---

## 📊 Métricas de Contexto Global

### All Orders
```DAX
All Orders =
CALCULATE ( [Total Orders], ALL ( 'Sales Data' ) )
```

### % of All Orders
```DAX
% of All Orders =
DIVIDE ( [Total Orders], [All Orders] )
```

### All Returns
```DAX
All Returns =
CALCULATE ( [Total Returns], ALL ( 'Returns Data' ) )
```

### % of All Returns
```DAX
% of All Returns =
DIVIDE ( [Total Returns], [All Returns] )
```

---

## 👤 Medidas Condicionais (Detail View)

### Total Orders (Customer Detail)
```DAX
Total Orders (Customer Detail) =
IF ( HASONEVALUE ( 'Customer Lookup'[CustomerKey] ), [Total Orders], "-" )
```

### Total Revenue (Customer Detail)
```DAX
Total Revenue (Customer Detail) =
IF ( HASONEVALUE ( 'Customer Lookup'[CustomerKey] ), [Total Revenue], "-" )
```

---

📌 **Observação**: todas as medidas seguem boas práticas de DAX, com uso consistente de
`DIVIDE`, `CALCULATE`, `FILTER`, `ALL` e funções de inteligência temporal.

