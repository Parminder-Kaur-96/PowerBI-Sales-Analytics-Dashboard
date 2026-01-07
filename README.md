# 📊 Power BI Sales Analytics Dashboard  
**Data Warehousing | ETL | Business Intelligence Visualization**

## 📌 Project Overview
This business intelligence project involves building an end-to-end sales analytics dashboard using **Power BI**. Starting from raw sales data, I performed **ETL with Power Query**, designed a **star-schema data model**, created **DAX measures**, and developed **interactive visualizations** to analyze sales performance across brands, regions, and time periods.

**Data Model:** 1 Fact Table + 3 Dimension Tables | **Tools:** Power BI, Power Query, DAX

---

## 🛠️ Tools & Technologies
- **Microsoft Power BI** (Data Modeling & Visualization)
- **Power Query** (ETL & Data Transformation)
- **DAX** (Measures & Calculations)
- **Data Warehousing Principles** (Star Schema Design)
- **Business Intelligence Reporting**

---

## 🔄 ETL & Data Modeling Process

### **1. Data Cleaning & Transformation (Power Query):**
- Fixed missing date column by deriving `SaleDate` from Quarter information
- Converted `LaunchDate` from text to proper date format
- Renamed columns for clarity and consistency
- Merged `Fact_Sales` with `Dim_Country` using `CountryCode`
- Validated data types and handled missing values

### **2. Data Modeling (Star Schema):**
- Fact_Sales
- ProductKey → Dim_Product
- CountryCode → Dim_Country
- SaleDate → Date_Table


### **3. DAX Measures Created:**
| Measure | Formula | Purpose |
|---------|---------|---------|
| **Total Units** | `SUM(Fact_Sales[Units])` | Total quantity sold |
| **Total Revenue** | `SUM(Fact_Sales[Revenue])` | Overall revenue aggregation |
| **ASP** | `DIVIDE([Total Revenue], [Total Units])` | Average selling price |

---

## 📈 Key Insights & Business Findings

### **Brand Performance:**
- **Apple & Huawei** achieved high customer ratings (>4.2) with strong sales
- **Xiaomi & Oppo** dominated unit sales through price-sensitive strategies
- **Apple** leads in ASP ($), followed by Huawei and Samsung

### **Market Analysis:**
- **Top 3 markets:** India, USA, China
- **Top 3 revenue contributors:** Google, Apple, Huawei (40% combined share)
- **High-volume, low-ASP** brands significantly impact total revenue

### **KPIs Tracked:**
- **Total Units Sold:** 8M
- **Total Revenue:** $5B
- **Average Selling Price:** $690

---

## 🎯 Dashboard Features
- **Interactive filtering** by date, country, and brand
- **Quarterly trend analysis** with derived date mapping
- **Regional distribution** visualization (maps & pie charts)
- **Brand comparison** across units, revenue, and customer ratings
- **KPI cards** for at-a-glance performance metrics

---

## ⚠️ Limitations & Solutions Implemented

### **Challenge 1: Missing Date Granularity**
- **Problem:** Fact_Sales contained only quarterly data (e.g., "2022-Q1")
- **Solution:** Created derived `SaleDate` column mapping quarters to first day of quarter
- **Trade-off:** Analysis limited to quarterly level instead of daily

### **Challenge 2: Data Model Optimization**
- **Problem:** Redundant columns in date table and inconsistent relationships
- **Solution:** 
  - Removed duplicate `DateKey` column
  - Established clean one-to-many relationships
  - Hidden unused columns for clarity

### **Challenge 3: ETL Data Quality**
- **Problem:** Inconsistent data types and naming conventions
- **Solution:** Standardized formats, renamed columns, validated merges

---

## 🚀 Business Impact
- **Enabled data-driven decision making** for sales and marketing teams
- **Reduced manual reporting time** through automated dashboard
- **Identified high-value segments** (premium vs. volume brands)
- **Provided regional performance insights** for strategic allocation
- **Created reusable data model** for future reporting needs

---

## 👤 Contributor
**Parminder Kaur** (NFI030012) – End-to-end implementation: ETL, data modeling, DAX, visualization, and insights generation

*Project for: Data Warehousing/Visualization (CPSC-510-22), University of Niagara Falls Canada*

---

## 📄 License
This project is for academic and portfolio purposes. Data is simulated for educational demonstration.
---

## 📞 Contact
For questions about this project, reach out via [LinkedIn](https://www.linkedin.com/in/parminder-kaur-ba93b3146/) or [Email](mailto:parminder.kaur9396@gmail.com).
