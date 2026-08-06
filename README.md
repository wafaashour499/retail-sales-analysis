# 📊 Retail Sales Analysis

End-to-end retail sales analysis project built entirely in **Microsoft Excel** — from messy raw data to a cleaned dataset and an interactive dashboard.

**Author:** Alwafa Mohamed

---

## 🗂️ Project Overview

This project analyzes 1,000 retail orders (2016–2019) across the US market, covering sales, profit, discounts, regions, categories, and customers. The goal is to turn raw, unstructured order data into clear, decision-ready business insights.

**Workflow:**
1. **Raw data** → messy export with no consistent structure (`data/raw`)
2. **Data cleaning** → fixed columns, removed a stray total row, added calculated fields (Amount, Discount %, Year, Month) (`data/cleaned`)
3. **Analysis** → PivotTables for Region, Ship Mode, and Top Customers (`dashboard`)
4. **Dashboard** → interactive Excel dashboard with slicers for Month / Category / Year (`dashboard`, `images`)
5. **Report** → summarized findings in a professional PDF (`Retail_Sales_Analysis_Report.pdf`)

---

## 📁 Repository Structure

```
retail-sales-analysis/
│
├── data/
│   ├── raw/                       # Original, unprocessed data
│   │   └── Work_File.xlsx
│   └── cleaned/                   # Cleaned dataset ready for analysis
│       └── retail_sales_cleaned.csv
│
├── dashboard/
│   └── new_dashboard.xlsx         # Full workbook: cleaned data + PivotTables + dashboard
│
├── images/
│   ├── raw_data_before_cleaning.png
│   └── dashboard_final.png
│
├── Retail_Sales_Analysis_Report.pdf
├── LICENSE
├── .gitignore
└── README.md
```

---

## 🧹 Data Cleaning Steps

- Standardized column names (e.g. `customer name`, extra spaces removed)
- Removed a stray **"Total" summary row** mixed into the raw data table
- Verified no missing values or duplicate orders remained
- Added calculated columns: **Amount** (Sales × Quantity), **Discount %**, **Year**, **Month**
- Converted `Order Date` into a proper date type for time-based analysis

---

## 📈 Key Insights

| Metric | Value |
|---|---|
| Total Orders | 1,000 |
| Total Sales Amount | $977,996 |
| Total Profit | $18,746 |
| Overall Profit Margin | ~1.9% |
| Orders with a Loss | 186 (18.6%) |

- **Region:** West generates the highest sales ($311.9K), followed by Central ($282.3K), East ($225.9K), and South ($157.9K).
- **Category:** Technology leads in sales ($376.6K), but **Furniture is losing money overall (-$1.7K profit)** — driven mainly by heavy discounting on Tables and Bookcases.
- **Sub-Category:** Machines (-$4.95K) and Tables (-$3.45K) are the biggest profit drains; Binders and Accessories are the most profitable.
- **Shipping:** Standard Class dominates order volume ($627.9K in sales), suggesting most customers aren't paying for faster shipping.
- **Top Customer:** Becky Martin is the highest-value customer ($51.5K in total sales).

**Recommendation:** Review discount policy on Furniture (especially Tables & Bookcases/Machines) — high discounts are eroding profit despite strong sales volume.

---

## 🛠️ Tools Used

- Microsoft Excel (Power Query concepts, PivotTables, Slicers, Dashboard design)

---

## 📄 Full Report

See [`Retail_Sales_Analysis_Report.pdf`](./Retail_Sales_Analysis_Report.pdf) for the complete write-up with methodology and detailed findings.

---

## 📬 Contact

**Alwafa Mohamed**

Feel free to connect for feedback, freelance work, or collaboration opportunities.

LinkedIn: https://www.linkedin.com/in/alwafa-ashour/

Email: wafaashour499@gmail.com
