# Donuts Sales Performance Dashboard (Power BI)

##  Project Overview
An interactive **Dark Mode Power BI Dashboard** designed to analyze retail sales performance across **5 store locations**, **10 donut flavors**, **3 work shifts**, and **3 payment methods**. The report provides actionable insights into revenue drivers, pricing sensitivity, promotional impact, and customer satisfaction.

---

## Key Performance Indicators (KPIs)
- **Total Sales:** $60.02K
- **Total Orders:** 500
- **Total Units Sold:** 27K
- **Average Order Value (AOV):** $120.04
- **Average Customer Rating:** 3.98 / 5.0

---

## Tools & Technical Implementation
- **Power BI Desktop:** Data modeling (Star Schema), interactive slicers, and custom dark-theme UI/UX design.
- **Power Query:** Data cleaning, transformation, and dimension table structuring (`Fact_Sales`, `Dim_Store`, `Dim_Flavour`).
- **DAX Measures:**
  ```dax
  Total Sales = SUM(Fact_Sales[Total Sales])
  Total Orders = DISTINCTCOUNT(Fact_Sales[Order ID])
  Total Units = SUM(Fact_Sales[Units Sold])
  Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
  Average Price = AVERAGE(Fact_Sales[Unit Price])
  Average Rating = AVERAGE(Fact_Sales[Customer Rating])
