# Cottonil Business Intelligence Dashboard

An Arabic-language Power BI dashboard that brings sales, purchasing, inventory, supplier accounts, and product performance into one report. Built by **Reem Ashraf and Sally Louis** as a two-person project.

## Business questions

- Which products drive sales by revenue and units sold?
- How do sales and purchases change over time?
- Which suppliers account for the largest purchase volumes or outstanding balances?
- Which categories hold the most stock, and which items should be reviewed before reordering?

## What the report contains

Seven pages, built for right-to-left Arabic reading:

| Page | What it shows |
| --- | --- |
| Cover | Report cover |
| Summary (الملخص) | Headline sales, purchasing, and inventory indicators |
| Sales (مبيعات) | Sales trend across the year, top products by quantity and by sales, product-level table |
| Purchases (مشتريات) | Purchases over time, before and after discount |
| Suppliers (الموردين) | Purchase volumes and balances per supplier |
| Inventory (المخزون) | Products in stock, stock by colour, quantity by size, product drill-down |
| Products (المنتجات) | Product-level sales and performance |

## Power BI preview

![Cottonil executive overview](02-overview.png)

| Report page | Preview |
| --- | --- |
| Cover | [Open](01-cover.png) |
| Overview | [Open](02-overview.png) |
| Sales | [Open](03-sales.png) |
| Purchases | [Open](04-purchases.png) |
| Suppliers | [Open](05-suppliers.png) |
| Inventory | [Open](06-inventory.png) |
| Products | [Open](07-products.png) |

The previews are the original Power BI captures embedded in the project report.

## The data

Excel workbooks supplied by the business: sales, purchases (before and after discount, with source and cleaned versions), inventory counts, a supplier account statement, and one workbook per supplier.

## Project files

- [Power BI report](Cottonil-Dashboard.pbix)
- Excel workbooks for sales, purchases, inventory counts, and supplier accounts
- [Analysis report](Cottonil-Analysis-Report.pdf)

## Tools

Power BI Desktop, Power Query, DAX, data modelling, and Excel.

## Open and refresh

Open the PBIX in Power BI Desktop. If refresh reports missing files, open **File - Options and settings - Data source settings** and point the file connections to the corresponding workbooks. Some workbooks have both source and cleaned versions.
