# 📊 AdventureWorks – Power BI Analytics Project

This repository presents a complete **Business Intelligence project built with Power BI**, using the AdventureWorks dataset, with a focus on **sales performance, profitability, returns analysis, and time‑based insights**.

The project is structured following **Power BI tabular modeling best practices**, with fully documented DAX measures and a repository layout designed for **professional use and portfolio presentation**.

---

## 🎯 Project Objective

The main goal of this project is to build an analytical dashboard that enables:

- Monitoring **sales volume, orders, and customers**
- Evaluating **revenue, cost, and profit**
- Analyzing **return rates** by product category
- Comparing **actual performance vs targets**
- Applying **Time Intelligence** (YTD, MoM, rolling windows)
- Simulating **price adjustment scenarios** and their financial impact

The dashboard is designed to support **data‑driven decision making** through clear, reusable, and well‑structured metrics.

---

## Dashboards Overview

The report is composed of four main analytical views, each designed to answer specific business questions and support decision-making.

### Executive Dashboard
![Executive Dashboard](screenshots/exec_dashboard.png)

High-level KPIs focused on overall performance, including revenue, profit, orders, return rate, and progress against targets. Designed for leadership and quick decision-making.

### Customer Detail
![Customer Detail](screenshots/customer_detail.png)

Customer-level analysis enabling drill-down into individual customer behavior, revenue contribution, order volume, and profitability.

### Product Detail
![Product Detail](screenshots/product_detail.png)

Product and category performance analysis, including sales volume, revenue, returns, and margin, with comparisons against averages and targets.

### Geographic Analysis
![Geographic Analysis](screenshots/map.png)

Map-based visualization highlighting sales and performance distribution across regions, supporting geographic and market expansion analysis.

---

## Business Questions Answered

This project was designed starting from **business questions**, not visuals.  
Each dashboard view and DAX measure was built to help stakeholders understand **what is happening, why it is happening, and what actions can be taken**.

Below are some of the key questions this analysis aims to answer:

- How are **revenue, profit, and order volume** evolving over time?
- Are we **meeting revenue, order, and profit targets**, and where are the gaps?
- Which **products and categories** drive the highest revenue and profitability?
- Which products or categories show **higher return rates**, indicating potential quality or logistics issues?
- How does performance vary across **regions and markets**?
- Who are the **most valuable customers**, and how concentrated is revenue?
- How does recent performance compare to **previous periods** (MoM, YTD, rolling windows)?
- What is the **financial impact of price adjustments** on revenue and profit?

By answering these questions, the dashboard supports both **strategic decision-making** (executive view) and **operational analysis** (customer, product, and geographic detail).

---

## 🧱 Data Model

The data model follows a **Star Schema** design, composed of:

- **Sales Fact Table** (`Sales Data`)
- **Returns Fact Table** (`Returns Data`)
- **Dimension Tables**:
  - Calendar
  - Products
  - Categories
  - Customers

In addition, the project uses a **dedicated Measures table (`Measures`)**, which is a recommended best practice for medium and large Power BI models.

---

## 🧮 DAX Measures

All DAX measures used in the project are **fully documented and categorized** in the following file:

📄 [`dax/measures.md`](dax/measures.md)

The measures cover the following analytical areas:

- 📦 Volume & Operations (sales quantity, orders, customers)
- 🔄 Returns & quality indicators
- 💰 Revenue, cost, and profit metrics
- ⏱ Time Intelligence (YTD, previous month, rolling windows)
- 🎯 Targets and performance gaps
- 🧪 Price simulation scenarios
- 📊 Global context metrics (% of total)

DAX best practices applied include:
- Consistent use of `DIVIDE`
- Measure chaining and reuse
- Clear separation between base and analytical measures
- Time Intelligence functions (`DATESYTD`, `DATEADD`, `DATESINPERIOD`)

---

## 📈 Key KPIs

Some of the main indicators analyzed in the dashboard include:

- Total Revenue
- Total Profit
- Profit Margin
- Total Orders
- Total Customers
- Return Rate
- Revenue vs Target
- Profit vs Target
- 10‑day Rolling Revenue
- 90‑day Rolling Profit
- Price adjustment impact on revenue and profit

---

## 🛠️ Tools & Technologies

- **Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **Tabular Editor** (measure organization and export)
- **Git & GitHub** (version control and documentation)

---

## 📂 Repository Structure

```text
├── AdventureWorks Report.pbix
├── README.md
└── dax
    └── measures.md
```

---

## 👤 Author

**Yago Lopes**  
Python Developer | Data Analytics | Business Intelligence

- Power BI
- Python
- SQL
- Data Analysis
- Analytics Engineering



