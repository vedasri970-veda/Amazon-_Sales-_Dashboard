# Amazon Sales 2025 – Interactive Excel Dashboard

An interactive Microsoft Excel dashboard built to explore and summarize a sample Amazon sales dataset for 2025. This was my first Excel dashboard project and a practical step in my data analytics learning journey.

## Project overview

The workbook contains 500 order records covering January–December 2025. It includes a dashboard, supporting PivotTable summaries, and detailed order data.

## Dashboard highlights

- KPI cards for **Total Orders**, **Total Sales**, **Average Rating**, **Average Delivery**, and **Total Quantity**.
- Monthly sales trend.
- Sales by product category.
- Sales distribution by payment method.
- Product-level sales comparison.
- State-wise sales summary.
- Order details table.
- Interactive slicers for **Seller**, **Payment Method**, and **Month**.

## Key figures in the supplied dataset

| Metric | Value |
|---|---:|
| Orders | 500 |
| Total sales | 23,006,417 |
| Total quantity | 2,280 |
| Average rating | 4.118 |
| Average delivery | 4.292 |

These figures are calculated from the `Table2` data included in the workbook. The sales currency/unit and delivery unit are not specified in the source workbook, so no currency or time unit is assumed here.

## Repository structure

```text
amazon-sales-2025/
├── workbook/
│   └── Amazon_Sales_Dashboard.xlsx
├── data/
│   └── amazon_sales_2025.csv
├── preview/
│   └── (add a screenshot exported directly from Excel)
├── README.md
└── .gitignore
```

## Tools and Excel features

- Microsoft Excel
- PivotTables and PivotCharts
- KPI calculations
- Slicers
- Charts and data summaries

## How to use

1. Download `workbook/Amazon_Sales_Dashboard.xlsx`.
2. Open it in Microsoft Excel (desktop version recommended).
3. Go to the **Dashboard** sheet.
4. Use the slicers to filter the dashboard by seller, payment method, or month.
5. Explore the supporting summaries and order-level data in the other worksheets.

> Note: Slicers and some Excel-specific dashboard objects may not display or work correctly in spreadsheet applications that do not fully support Excel PivotTable slicers. Use Microsoft Excel for the intended interactive experience.

## Dataset fields

The dataset includes order ID, date, customer name, product, category, state, seller, payment method, sales, quantity, rating, delivery, and month.

## Project note

This repository documents a learning project. The workbook and dataset are provided as included in the project file. The dashboard should be interpreted within the scope and limitations of this dataset.
