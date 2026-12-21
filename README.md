# Sales Performance Dashboard (Excel)

An interactive Excel dashboard that turns raw retail sales data into clear answers on revenue, profit, margin, and the discounts that are hurting the business.

**Tools:** Excel, Power Query, SUMIFS, INDEX/MATCH, Pivot-style summary tables, Data Validation, Conditional Formatting, Charts

---

## Business Problem

A retail company keeps its sales in raw Excel files. Managers cannot quickly see:

- Which regions, categories and products make money, and which lose money
- How sales and profit change month to month
- Whether heavy discounting is helping or hurting profit

Decisions are slow because every question needs manual reporting.

**Goal:** Build one dashboard where a manager can filter by Year, Region and Category and see the answer instantly.

---

## Dashboard Preview

> The screenshots below are taken with the **Category filter set to Furniture**, so the KPIs and insights describe the Furniture category only.

### KPIs and trends

![Dashboard top: KPI cards, monthly trend and sales by region](screenshot01.png)

### Category, products and segments

![Profit by category, top 10 products and sales share by segment](/screenshot01(continue).png)

### Sub-category profit, discount impact and key insights

![Profit by sub-category, margin by discount band and auto-updating insights](screenshot01(End).png)

---

## Key Insights (Furniture view)

| Metric | Value |
|---|---|
| Total sales | $997,656 |
| Total profit | $37,985 |
| Profit margin | 3.8% |
| Total orders | 1,625 |
| Average order value | $613.94 |
| Units sold | 5,658 |

1. **Tables lose money.** It is the weakest sub-category at **-$23,336 profit**, and the only one of the 4 Furniture sub-categories running at a loss.
2. **Discounts destroy profit.** Margin is **20.4% with no discount** but **-37.9% when the discount is over 40%**. Orders in the 21-40% band are already loss-making.
3. **Regions differ.** Margin ranges from **-1.6% in Central to 6.0% in West**.
4. **Customer mix:** Consumer 54%, Corporate 28%, Home Office 18% of sales.
5. Chairs and Furnishings are the main profit drivers inside Furniture, and a chair is the top-selling product.

---

## Recommendations

- **Cap discounts at 20%.** Profit turns negative once discounts pass about 20%.
- **Reprice, renegotiate or drop** the Tables products that sell at heavy discounts.
- **Review the Central region:** it has the weakest margin and is the first place to check discount approvals.
- **Promote** high-margin sub-categories such as Chairs and Furnishings instead of discounting Tables.

---

## What the Dashboard Does

- **6 KPI cards:** Total Sales, Total Profit, Profit Margin, Total Orders, Average Order Value, Units Sold
- **3 drop-down filters:** Year, Region, Category. Every KPI, table and chart updates
- **7 charts:** monthly trend, sales and profit by region, profit by category, top 10 products, segment share, profit by sub-category, margin by discount band
- **5 auto-updating insights** written with formulas, so the text changes with the filters
- **Customer lookup tool** (INDEX/MATCH): type a Customer ID and get name, segment, sales, profit and last order date

---

## Workbook Structure

| Sheet | Purpose |
|---|---|
| README | Project notes inside the workbook |
| Dashboard | KPI cards, charts, filters, insights |
| Pivot_Summary | Summary tables by region, category, segment, year, discount band, sub-category, top 10 products and customers, monthly trend |
| Calculations | Filter logic, customer lookup tool, helper lists for rankings |
| Clean Data | Cleaned table (9,994 rows) with formula columns: Year, Profit Margin, Discount Band, order flags |
| Raw Data | Original messy data, kept untouched |
| Cleaning Log | Every problem found, the fix, and a row-count reconciliation |

---

## Data Cleaning

The raw file had 10,036 rows. After cleaning, 9,994 remain.

| Problem | Rows | Fix |
|---|---|---|
| Duplicate rows | 30 | Remove duplicates |
| Extra spaces and inconsistent capitals in Region / Segment | 160 | Trim and Proper case |
| Order Date stored as text | 41 | Convert to real dates |
| Missing Sales and Profit | 12 | Remove rows |

A reconciliation check in the Cleaning Log confirms that every removed row is explained.

---

## Excel Skills Demonstrated

`SUMIFS` `INDEX / MATCH` `IF / IFERROR` `MAXIFS / MINIFS` `LARGE` `EDATE` `TEXT` `YEAR` Named ranges, Data Validation drop-downs, Conditional Formatting, Line / Column / Bar / Doughnut charts, Power Query cleaning steps

---

## Dataset

> **Note:** The data in this repository is **sample retail sales data (2023 to 2026)** with the same structure as the well-known Superstore dataset: Order, Customer, Region, Category, Sales, Quantity, Discount and Profit columns. It was created for learning and portfolio purposes and does not represent a real company.

---

## How to Use

1. Download `Sales_Performance_Dashboard.xlsx` from this repository.
2. Open it in Excel and go to the **Dashboard** sheet.
3. Change the yellow drop-downs (Year, Region, Category) and watch everything update.
4. Open **Cleaning Log** to see how the raw data was cleaned.
5. Open **Calculations** and type a Customer ID in the yellow cell to use the lookup tool.

---

## Limitations and Next Steps

- Drill-down is done with drop-down filters. A next step is to add native PivotTables with Slicers.
- Rebuild the same dashboard in Power BI with a star schema and DAX measures.
- Add forecasting for monthly sales.

---

## Author

**[Rohit Kumar]**
[LinkedIn]([https://www.linkedin.com/in/your-profile](https://www.linkedin.com/in/rohit-kumar-974bb21b1/)) | [Email](rohit756567@gmail.com)
