<p align="center">
  <img src="images/banner.svg" alt="banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power_Pivot-0b1030?style=for-the-badge&logo=microsoftexcel&logoColor=00f0ff" />
  <img src="https://img.shields.io/badge/DAX-0b1030?style=for-the-badge&logo=powerbi&logoColor=7b61ff" />
  <img src="https://img.shields.io/badge/Data_Model-0b1030?style=for-the-badge&logo=databricks&logoColor=ff2bd6" />
</p>

# Business Performance Dashboard: Excel Power Pivot and DAX

A sales and profitability dashboard built on a **star-schema data model** in Excel Power Pivot. Four related tables (Sales, Customers, Products and Stores) feed DAX measures for sales, cost, profit and margin. A slicer filters every KPI and chart at once.

> Module 6 assignment for the **AI Native Data Analytics** course at [OSTAD](https://ostad.app/en) (Batch 21).

![Business Dashboard](images/dashboard.png)

<details><summary>Sales by product and region (chart of the PivotTable results)</summary>

![Results summary](images/results-summary.png)
</details>

## Key results

| KPI | Value |
|-----|-------|
| Total Sales | **£24,831** |
| Total Cost | **£16,216** |
| Total Profit | **£8,615** |
| Profit Margin | **34.7%** |

- **North** is the strongest region with £10,646, which is 43% of sales.
- **Laptops and smartphones** together bring in 55% of revenue.
- Stationery items (Pen Box, Stapler Set) contribute less than 3%, which makes them candidates for a bundling or pricing review.

## Data model

```
             Customers (12)                Products (10)
          Customer ID · Name ·        Product ID · Name ·
                 Region             Category · Unit Cost
                    │ 1                       │ 1
                    │                         │
                    └─────────┐   ┌───────────┘
                              * │   │ *
                          ┌─────────────┐
                          │ Sales (30)  │  Order ID · Order Date · Customer ID
                          │  fact table │  Product ID · Store ID · Quantity
                          └─────────────┘  Sales Amount
                                │ *
                                │ 1
                           Stores (10)
                     Store ID · Name · City
```

All relationships are one-to-many, from each dimension table to the **Sales** fact table. They were built in the Power Pivot Diagram View.

## DAX measures

| Measure | Logic |
|---------|-------|
| `Total Sales` | Sum of `Sales[Sales Amount]` |
| `Total Cost` | Row-by-row `Sales[Quantity] × Products[Unit Cost]`, with the unit cost pulled across the relationship from the Products table, then summed |
| `Total Profit` | `[Total Sales] − [Total Cost]` |
| `Profit Percentage` | `[Total Profit] ÷ [Total Sales]` |

Because these are measures rather than calculated cells, every value recalculates for whatever region, product or category is selected.

## Dashboard features

- Four **KPI cards** for Total Sales, Total Cost, Total Profit and Profit %
- **Total Sales by Product** and **Total Sales by Region** PivotCharts
- **Slicers** connected to every PivotTable through *Report Connections*, so one click filters the whole dashboard
- A helper sheet that uses `GETPIVOTDATA` wrapped in `IFERROR` to feed the cards reliably

## How to use

1. Download [`workbook/module-6-business-dashboard.xlsx`](workbook/module-6-business-dashboard.xlsx).
2. Open it in **Excel for Windows**. Power Pivot isn't available in Excel for Mac or Excel on the web.
3. Go to the **Dashboard** sheet and use the slicers.
4. To see the model, open **Data → Manage Data Model**, then choose **Diagram View**.

## Tools

Excel Power Pivot · DAX · Data modelling (star schema) · PivotTables and PivotCharts · Slicers

---
**Author:** Md. Ridwanul Kabir Mahi, BBA (MIS), BRAC University
