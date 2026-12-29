# Adidas US Sales & Data Audit — Power BI Dashboard

An executive, monochrome (black-and-white) **Power BI** analytical report built on Adidas US sales data (2020–2021). The dashboard follows a strict, minimalist corporate design with a unified left-hand navigation panel and relies strictly on verified dataset metrics and transparent data-quality auditing.

---

## 📊 Dashboard Architecture (4 Pages)

![Landing Page](Landing%20Page.png)

All four pages share an identical structural template, strict black-and-white visual hierarchy, and interactive DAX-driven filtering:

1. **01. Sales & Profit Overview**
   - Executive KPI summary: Total Sales ($120.0M), Operating Profit ($47.2M), Operating Margin (39.31%), Units Sold (2.48M), and Total Invoice Records (9,641).
   - Time-series trends, quarterly/monthly performance, and top-level profitability breakdowns.
![01. Sales & Profit](Sales.png)

2. **02. Products & Pricing**
   - Product-level revenue, unit volume, pricing analysis (`Price per Unit`), and operating margin comparison across all 6 product lines.
   - Interactive **Top Product Ranking by Total Revenue** table.
   ![02. Products & Pricing](Products.png)

3. **03. Retailers & Channels**
   - Performance breakdown across the 6 active retailers (`West Gear`, `Foot Locker`, `Sports Direct`, etc.).
   - Channel analysis (`Online`, `Outlet`, `In-store`) featuring **Total Sales & Operating Profit by Retailer**, transaction share, and a formatted **Sales Method Matrix** showing weighted operating margins.
   ![03. Retailers & Channels](Retailers%26Sales%20Channels.png)

4. **04. Geography & Data Audit**
   - Regional, state (50), and city (52) revenue and profit coverage, including **Top 10 States** and **Top 10 Cities** rankings.
   - ![04. Geography & Data Audit](Geography.png)
   - **Data Audit & Quality Checks:** Tracks scale-corrected records (`Scale Fixed Rows`: 5,758 / 59.72%), variance impact (`Sales Scale Variance`: $30,176,208 by sales method), and documents edge-case records (`Zero Sale Rows`: 4 rows in Midwest / Nebraska).

---

## 🗂️ Dataset Overview (`Clean Data` / `data_sales_clean.xlsx`)

- **Timeframe:** 2020 – 2021
- **Dimensions:** `Retailer` (6), `Retailer ID`, `Invoice Date`, `Year`, `Month`, `Quarter`, `Region` (5), `State` (50), `City` (52), `Product` (6), `Sales Method` (3).
- **Row Count:** 9,641 rows × 19 columns.
- **Core Metrics:** `Price per Unit`, `Units Sold`, `Total Sales`, `Operating Profit`, plus audit columns (`Sales Scale Fixed`, `Zero Sale`, `Total Sales Original`).

---

## 🧮 Data Model & DAX Highlights

- All calculated measures are organized in a dedicated `_Measures` table grouped by display folders corresponding to each dashboard page.
- **Weighted Operating Margin %:**
  ```dax
  Operating Margin % =
  DIVIDE(
      [Operating Profit],
      [Total Sales],
      0
  )
  ```
- **Scale Audit Variance:** Measures the total monetary difference between the standardized `Total Sales` and `Total Sales Original` ($30,176,208 across `Online` and `Outlet`).
- **Zero Sale Flag:** Zero-value rows (4 records) are retained to preserve exact record counts (`9,641`) and can be selectively excluded inside unit-average calculations via `FILTER('Clean Data', 'Clean Data'[Zero Sale] = 0)`.

---

## 🎨 Design System

- **Color Palette:** Strict monochrome (`#FFFFFF` background, `#000000` primary bars/headers, `#737373` secondary comparison bars, `#EAEAEA` subtle gridlines).
- **Layout:** Unified left-hand navigation bar across all 4 pages, English-only headers, and zero decorative clutter.

---

## 🚀 How to Use

1. Open the `.pbix` report file in **Power BI Desktop**.
2. Ensure the data source points to your local copy of `data_sales_clean.xlsx` (`Clean Data` sheet) via **Transform data → Data source settings**.
3. Click **Refresh** to load the latest data.
4. Use the left-hand navigation buttons to switch between the 4 report pages (`Ctrl + Click` in Desktop mode).

---

