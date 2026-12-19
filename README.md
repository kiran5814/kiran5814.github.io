# Katta Satya Chandra Kiran | Data analytics portfolio

[View the live site](https://kiran5814.github.io/) · [GitHub](https://github.com/kiran5814)

I use SQL, Power BI, Excel and Python to investigate operational questions and check the numbers behind dashboards.

## [Sales and customer profitability](https://github.com/kiran5814/SQL_Data_Analytics_Project)

**How much does each order contribute?** I joined sales lines to product costs and counted distinct orders. The CSV contains 130 product keys with sales out of 295 catalog keys. I documented why that count needs reconciliation with the dashboard snapshot.

[Read the reconciliation SQL](https://github.com/kiran5814/SQL_Data_Analytics_Project/blob/main/scripts/14_reconcile.sql) · [Full-size preview](images/sales.png)

## [Inventory and supplier performance](https://github.com/kiran5814/Supply_Chain_Inventory_Supplier_Analytics)

**Why did orders fall short with 82 days of inventory?** I traced short shipments to supplier and SKU combinations in a simulated network. Two suppliers accounted for 62.93% of estimated lost sales. The planner lets a buyer test an alternative reorder policy.

[Inspect the analysis](https://github.com/kiran5814/Supply_Chain_Inventory_Supplier_Analytics/blob/main/python/analysis.py) · [Full-size preview](images/inventory.png)

## [Sales data quality and MIS reporting](https://github.com/kiran5814/Product-Sales-Data-Cleaning-MIS-Dashboard)

**Can the sales team trust the monthly total?** I checked every field for duplicates, classified 370 blank promotion codes and recalculated each line after discount. One order differed by ₹10.93. I kept that exception visible and documented how the missing date affects monthly reporting.

[View the Excel workbook](https://github.com/kiran5814/Product-Sales-Data-Cleaning-MIS-Dashboard/blob/main/datasets/cleaned_dataset/Product_Sales_Cleaned.xlsx) · [Full-size preview](images/excel.png)

## [Hospital revenue dashboard](https://github.com/kiran5814/hospital-revenue-dashboard)

**Why do bill counts exceed visit counts?** I built a fictional billing model that separates inpatient, outpatient and pharmacy revenue. Pharmacy bills have no visit IDs. Distinct counts keep them out of patient activity while preserving their revenue. All records in this public demo are generated.

[Review the DAX measures](https://github.com/kiran5814/hospital-revenue-dashboard/blob/main/measures.dax) · [Full-size preview](images/hospital.png)

## [A SQL warehouse for CRM and ERP data](https://github.com/kiran5814/SQL_Data_Warehouse_Project)

**Can a join silently inflate sales?** I staged six source files, resolved customer duplicates and mapped products to categories. Checks compare row counts and sales before and after the dimension joins to expose duplication or missing keys.

[Explore the Gold views](https://github.com/kiran5814/SQL_Data_Warehouse_Project/blob/main/scripts/gold/ddl_gold.sql) · [Full-size preview](images/warehouse.png)

## Run locally

This is a static site with local PNG previews and no build step. Open index.html or run `python -m http.server 8000 --bind 127.0.0.1` in this directory and browse to http://127.0.0.1:8000/.
