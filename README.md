# Beverage Sales Performance Analysis

**An interactive Excel sales analytics dashboard built on a 2025 beverage sales dataset.**

![Dashboard](https://github.com/abubakkaru8-collab/Beverage-Sales-Analytics/blob/6e0939064092131c96b1f7a3d323d1698be60fbf/Screenshot%202026-12-19%20221938.png)

---

## Project Overview

This project analyzes **200 invoices** of 2025 beverage sales (January 2 to December 28, 2025) across **12 retailers, 12 states, 4 regions and 8 beverage brands**. Transaction-level data is turned into headline KPIs and an interactive dashboard that shows performance by region, brand, retailer, state and month. Slicers let a viewer filter the dashboard by region, brand or invoice date.

## Objectives

- Summarize overall performance with six headline KPIs: sales, profit, units sold, orders, average price and profit margin.
- Compare sales across regions, brands, retailers and states.
- Track the monthly sales trend and identify peaks and dips.
- Deliver an interactive, slicer-driven dashboard that is easy for non-technical stakeholders to use.

## Tools & Techniques

| Component | Usage |
|---|---|
| Microsoft Excel | Entire project |
| Excel Table | `tbl_CocaCola` (200 rows, 12 columns) on the `Raw_Data` sheet |
| PivotTables | Seven PivotTables on the `Report` sheet |
| Slicers | Region, Beverage_Brand and Invoice_Date |
| Charts | Column chart with linear trendline, doughnut chart, line chart and filled map |
| Formulas | `GETPIVOTDATA`, `SUM`, `AVERAGE`, `COUNTA` and a profit-margin ratio |

> **Note:** KPIs are calculated with Excel formulas and PivotTables. The workbook does not contain a Power BI data model or DAX measures.

## Features

- Six KPI cards: Total Sales, Total Profit, Units Sold, Orders, Avg. Price and Margin
- Regional Sales column chart with a linear trendline
- Brand Performance doughnut chart
- Monthly Sales Performance line chart
- State-wise sales filled map
- Region, Beverage_Brand and Invoice_Date slicers
- Built-in project task tracker (16 of 16 tasks complete)

## Key Metrics

| KPI | Value | Calculation |
|---|---|---|
| Total Sales | $233,002.91 | `GETPIVOTDATA` on `Total_Sales_USD` |
| Total Profit | $60,667.47 | `GETPIVOTDATA` on `Operating_Profit_USD` |
| Units Sold | 192,184 | `SUM` of `Units_Sold` |
| Orders | 200 | `COUNTA` of `Invoice_ID` |
| Avg. Selling Price | $1.21 | `AVERAGE` of `Price_per_Unit_USD` |
| Profit Margin | 26% | Total Profit / Total Sales |

## Key Findings

- **Regions:** South ($72,149.22), West ($72,098.95) and Midwest ($71,677.82) each contribute about 31% of sales. Northeast contributes $17,076.92 (7.3%) and is represented by a single retailer (CVS) in a single state (New York).
- **Brands:** Minute Maid ($38,743.94), Powerade ($38,213.89) and Sprite ($36,260.23) are the top three and together make up 48.6% of sales. Coca-Cola Zero Sugar is the lowest at $18,664.42.
- **Profitability:** Powerade ($10,106.06) and Minute Maid ($10,052.17) earn the most profit. Dasani (27.6%) and Fanta (27.2%) have the highest margins; Sprite has the lowest (24.1%) despite the highest unit volume (31,483).
- **Monthly trend:** Sales peaked in May ($35,714.01) and August ($34,030.49) and were lowest in July ($4,023.70). Sales grew steadily through Q4 (Oct $20,639.84, Nov $24,020.02, Dec $28,579.92), and the second half of the year ($125,200.43) outperformed the first ($107,802.48).
- **Retailers and states:** Target leads with $32,310.66 (13.9% of sales); Dollar General is lowest at $12,077.11. Each retailer operates in exactly one state in this dataset, so the state view mirrors the retailer ranking (Illinois is the top state).

## Screenshots

### Dashboard
![Dashboard](Screenshots/01_Dashboard.png)

### Report sheet: PivotTables and KPIs
![Report](Screenshots/02_Report_PivotTables.png)

### Raw_Data sheet: source dataset
![Raw Data](Screenshots/03_Raw_Data.png)

### Task_List sheet: project tracker
![Task List](Screenshots/04_Task_List.png)

## Repository Structure

```
Beverage_Sales_Performance_Analysis/
├── Beverage_Sales_Performance_Analysis.pdf    # Portfolio case study
├── Beverage_Sales_Performance_Analysis.xlsx   # Complete Excel workbook
├── README.md
└── Screenshots/
    ├── 01_Dashboard.png
    ├── 02_Report_PivotTables.png
    ├── 03_Raw_Data.png
    └── 04_Task_List.png
```

## How to Access the Project

1. Clone or download this repository.
2. Open **`Beverage_Sales_Performance_Analysis.xlsx`** in Microsoft Excel (desktop version recommended; slicers and the filled map chart require a recent version of Excel / Microsoft 365).
3. Go to the **Dashboard** sheet and use the Region, Beverage and Invoice_Date slicers to explore the data.
4. Open the **Report** sheet to see the PivotTables and KPI calculations, and **Raw_Data** for the source dataset.
5. Read **`Beverage_Sales_Performance_Analysis.pdf`** for the full case study.

### Workbook Sheets

| Sheet | Purpose |
|---|---|
| `Task_List` | Project checklist (16 tasks, 100% complete) |
| `Raw_Data` | Source dataset (`tbl_CocaCola`) |
| `Report` | PivotTables and KPI calculations |
| `Dashboard` | Final interactive dashboard |
