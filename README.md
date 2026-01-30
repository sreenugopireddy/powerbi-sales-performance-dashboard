📊 Power BI Sales Performance Dashboard

An interactive **Sales Performance Dashboard** built using **Microsoft Power BI**, designed to analyze revenue, profit, growth trends, product performance, regional performance, and salesperson effectiveness using a clean **star schema data model** and optimized **DAX measures**.

<img width="1323" height="745" alt="image" src="https://github.com/user-attachments/assets/a5e53dff-a889-412f-97fd-3405d9ff79d2" />



## 🔍 Business Problem

Sales teams and management need a **single source of truth** to:
- Track overall revenue and profitability
- Monitor month-over-month (MoM) growth
- Identify top-performing products, regions, and salespeople
- Quickly detect declining trends and performance gaps

This dashboard converts raw sales data into **actionable business insights**.

---

## 📈 Key KPIs & Insights

- **Total Revenue**
- **Total Profit**
- **Profit Margin (%)**
- **Revenue Growth (Month-over-Month)**
- **Top Products by Revenue & Profit**
- **Salesperson Performance Ranking**
- **Regional Revenue Contribution**
- **Monthly Revenue Trends**

---

## 🧱 Data Model

The dashboard follows a **Star Schema** design for performance and scalability:

### Fact Table
- **Fact_Sales**
  - Revenue
  - Cost
  - Profit
  - Units Sold
  - Date
  - Product
  - Region
  - Salesperson

### Dimension Tables
- **Dim_Date** (Year, Quarter, Month, Month Name)
- **Dim_Product** (Product, Category, Price Band)
- **Dim_Region** (Region)
- **Dim_Salesperson** (Salesperson, Region)

---

## 🧮 Key DAX Measures

```DAX
Total Revenue =
SUM ( Fact_Sales[Revenue] )

Total Profit =
SUM ( Fact_Sales[Profit] )

Profit Margin % =
DIVIDE ( [Total Profit], [Total Revenue] )

Revenue Previous Month =
CALCULATE (
    [Total Revenue],
    DATEADD ( Dim_Date[Date], -1, MONTH )
)

Revenue MoM % =
DIVIDE (
    [Total Revenue] - [Revenue Previous Month],
    [Revenue Previous Month]
)
