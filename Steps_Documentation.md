# Steps Documentation – Retail Sales Analysis Dashboard

## 1. Dataset Preparation
- Created a dataset `retail_sales_data.xlsx` with attributes: OrderID, Date, Product, Category, City, Quantity, UnitPrice, and TotalSales.
- Ensured **cleaning of missing values** and calculated `TotalSales = Quantity * UnitPrice`.

## 2. SQL Transformation
- Used advanced SQL queries for data aggregation:
  - `GROUP BY` → Monthly revenue and product sales.
  - `JOIN` → Combine multiple tables if needed.
  - `CTE` (Common Table Expressions) → Simplify complex queries.
  - `DATE` functions → Extract year, month for trend analysis.

## 3. Tableau Data Import
- Imported `retail_sales_data.xlsx` into Tableau.
- Connected data source and validated field types.

## 4. Visualizations Created
1. **Monthly Revenue Trend** (Line Chart).  
2. **Top Products** (Bar Chart).  
3. **City-Wise Sales** (Map/Bar Chart).  
4. **KPIs Cards** (Revenue, Total Orders, Average Order Value).  

## 5. Dashboard Design
- Combined all sheets into a single **interactive dashboard**.
- Added **filters for City, Category, and Date Range**.
- Applied **32 dynamic themes** with TailwindCSS/DaisyUI-inspired styling.

## 6. Publishing
- Uploaded dashboard to **Tableau Public**.  
- Collected screenshots:
  - Data Source view
  - Monthly Revenue
  - Top Products
  - City Sales
  - KPI Cards
  - Final Dashboard  

## 7. GitHub Upload
- Files to upload:
  - `retail_sales_data.xlsx`
  - `README.md`
  - `Steps_Documentation.md`
  - `/Images/` folder with screenshots
