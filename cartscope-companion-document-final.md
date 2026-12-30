# CartScope | Sales Overview — Companion Report Summary

**Project Title:** AI-Assisted Retail Sales Analysis and Interactive Dashboard using Power BI\
**Project Type:** Individual\
**Report File:** `CartScope.pbix` (Single-page dashboard: `CartScope | Sales Overview`)\
**Data Model:** Star schema with `Sales_500` (fact) connected to `Products` (`Product ID`, 1-to-many, single-direction) and `DateTable` (`Date` / `Order Date`, 1-to-many, single-direction).

---

## 1. Business Objective & Analytical Questions

**Business Objective:** Evaluate retail sales, profitability, order volume, and regional/category performance from 2014 to 2017 using an interactive Power BI dashboard to support management decisions.

1. **Category & Regional Performance:** Which product categories and geographic regions generate the highest share of total sales?
2. **Time-Series Trends:** How do total sales and total profit trend month-over-month across 2014–2017, and where do peak spikes occur?
3. **Product Profitability & Pricing:** Which individual products drive the highest revenue and profit, and are there high-revenue items with thin or negative profit margins?

---

## 2. Dashboard KPI Snapshot (Unfiltered View)

* **Total Sales:** `$101.02K` (table total: `$1,01,019.74` due to locale comma grouping)
* **Total Profit:** `$16.67K` (table total: `$16,672.49`)
* **Profit Margin %:** `16.5%`
* **Total Orders:** `470`
* **Total Quantity:** `1,841` units

---

## 3. Business Insights (Checked Against the Source Data)

1. **Office Supplies leads in sales and profit.** It earned $44.03K in sales (43.6%) and $11.10K in profit (25.2% margin). Furniture earned $26.62K in sales but only $0.80K in profit (3.0% margin).
2. **Central is the strongest region and South the weakest.** Sales: Central $31.59K (31.3%), West $27.39K (27.1%), East $23.90K (23.7%), South $18.15K (18.0%).
3. **Sales and profit depend heavily on a few orders and products.** GBC Ibimaster 500 Manual ProClick Binding System earned $9.89K in sales and $4.95K in profit, about 30% of all profit. December 2016 was the highest month ($12.65K sales, $5.29K profit). Some products lose money, such as Swingline SM12-08 MicroCut Jam Free Shredder (-$479.99).

---

## 4. Actionable Recommendations

1. **Review pricing and discounts on Furniture and loss-making products**, starting with those with the largest losses, to improve margin.
2. **Grow South region sales** by testing Central's better-performing product mix there, and plan stock ahead of the November to December peak.

---

## Data Preparation and Limitations

* Column data types were set, and Remove Duplicates and Remove Blank Rows were applied to both tables in Power Query. The Sales and Products sheets have no blank values or fully duplicated rows.
* The dataset is a 500-row sample of Sample Superstore, so results may not represent the full business.
* Some Product IDs had more than one product name in the original data. The first name was kept (see the `Data_Quality_Audit` sheet).
* The dataset has no Unit Price field. Effective Unit Price is calculated as Total Sales / Total Quantity.

---

## 5. AI Prompts & Validation Log

| # | Prompt (as typed) | AI Output Summary | Validation in Power BI |
| --- | --- | --- | --- |
| 1 | "how to incresae the font size in table bar,line charts all the chards on the canvas" | Suggested changing theme text sizes, or each visual's format settings. | Applied in Power BI. The text became larger, and the table columns then needed resizing. |
| 2 | "how is this" (with the report file attached) | Suggested aligning the KPI cards and resizing the visuals. | Entered the sizes and positions, then checked the layout on the canvas. |
| 3 | "does above project matched the project description and requirements" | Compared the project with the requirements, found region sales matched to the wrong regions in an earlier summary, and listed missing cleaning steps. | Corrected the region insight (check it against the donut chart) and added the cleaning steps in Power Query. |
