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
- **Power Query:** Data cleaning, transformation, and dimension table structuring (`Fact_Sales`, `Dim_Store`, `Dim_Flavour`,`Dim_Payment`).
- **DAX Measures:**
  ```dax

  
  Total Sales = SUM(Fact_Sales[Total Sales])
  Total Orders = COUNTROWS(Fact_Sales)
  Total Units = SUM(Fact_Sales[Units Sold])
  Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
  Average Price = AVERAGE(Fact_Sales[Price per Unit ($)])
  Average Rating = AVERAGE(Fact_Sales[Customer Rating])


---

##  Key Business Insights & Recommendations
1. **Peak Shift Optimization:** Morning shift generates the highest revenue ($21.0K / 35%), followed closely by Afternoon ($20.1K). Introducing evening bundle offers can boost Evening sales ($18.9K) and minimize end-of-day waste.
2. **Store Performance vs. Customer Satisfaction:** **Miami** ($13.08K) and **New York** ($12.57K) lead in revenue but show slightly lower ratings (3.9) compared to **Los Angeles**, **Chicago**, and **Boston** (4.0), highlighting a need for peak-hour staffing optimization in high-volume branches.
3. **Low Price Sensitivity:** Scatter plot analysis confirms steady demand even for higher-priced flavors ($2.35–$2.40), indicating strong pricing power and opportunities to bundle lower-selling flavors (e.g., *Boston Kreme*) with top sellers (*Vanilla Frosted*, *Jelly*).
4. **Digital Payment Dominance:** Combined digital transactions (**Mobile Payment** 34% + **Credit Card** 30.2%) account for **64.2%** of orders, emphasizing the need for fast POS checkout lanes.

---


-----

## Repository Structure
- `projet donuts power bi.pbix` — Interactive Power BI report file.
- `images.pdf` — Static PDF export of the dashboard.
- `dashboard.png` — Main dashboard preview image.
