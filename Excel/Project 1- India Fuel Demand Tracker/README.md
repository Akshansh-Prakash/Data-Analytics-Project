# 🛢️ India Fuel Demand Tracker — Excel Dashboard

An interactive Excel dashboard analysing **India's domestic consumption of petroleum products** using provisional data from the **Petroleum Planning & Analysis Cell (PPAC)**, Ministry of Petroleum & Natural Gas.

**Data coverage:** April 2023 – November 2026 (FY 2023-24 to FY 2026-27 YTD) · 12 products · Monthly granularity

![Dashboard Preview](images/dashboard.jpg)

---

## 📌 Project Objective

Track how India's fuel demand is changing over time and answer:
- Is total fuel demand growing or slowing?
- Which products are driving growth, and which are dragging it down?
- How is the product mix changing between transport, household and industrial fuels?

---

## 📊 Key Insights (Apr–Nov 2026 vs Apr–Nov 2025)

| # | Insight |
|---|---------|
| 1 | **Demand is falling for the first time in years:** total consumption is down **3.5%** to 153.87 MMT (from 159.44 MMT). Growth had already slowed from +2.1% (2024-25) to +1.0% (2025-26). |
| 2 | **Petrol and diesel are still growing:** MS (petrol) is up **7.0%**, the fastest of any product, and HSD (diesel) is up **4.7%**. Diesel alone is **42.1%** of total demand. |
| 3 | **LPG is the biggest drag:** down **14.8%** (about 3,256 thousand tonnes), explaining more than half of the total decline. |
| 4 | **Industrial and construction fuels are falling sharply:** petroleum coke −21.9%, bitumen −24.6%, naphtha −16.4%. |
| 5 | **The mix is shifting toward transport:** petrol, diesel and ATF now make up **65.7%** of demand, up from 60.3% a year ago. |

---

## 🧩 Dashboard Features

- **5 KPI cards:** Total FYTD consumption, growth vs last year, latest-month consumption, diesel share, fastest-growing product
- **Monthly trend line chart:** compares each month across 4 financial years, with the current year highlighted
- **Annual consumption column chart:** year-over-year totals in MMT
- **Consumption by product:** current vs previous year, sorted by volume
- **Growth by product:** diverging bar chart (gains vs declines)
- **Product summary table:** volumes, absolute change, growth % (conditional formatting) and share % (data bars)
- **Interactive slicers:**
  - **Products:** filter any combination of the 12 products
  - **YTD:** switch between year-to-date (Apr–latest month) and full-year comparison

---

## 🗂️ Workbook Structure

| Sheet | Purpose |
|-------|---------|
| `Combined Fuel Consumption Table` | Clean, structured source data in an Excel Table (`Fuel`), 528 rows (12 products × 44 months) |
| `Pivots` | 6 pivot tables powering the dashboard: `Yearly`, `Monthly`, `Product`, `GrowthVSLastYear`, `Summary`, `Latest` |
| `Dashboard` | Final interactive dashboard: KPI cards, 4 charts, slicers and summary table |

### Data model (`Fuel` table)

| Column | Description |
|--------|-------------|
| `Products` | Petroleum product (HSD, MS, LPG, ATF, Naphtha, etc.) |
| `Month` | Month name (APR–MAR) |
| `Qty` | Consumption in '000 tonnes |
| `Year` | Calendar year |
| `MonthNo` | Month number for sorting |
| `FY` | Financial year (e.g. 2026-27) |
| `Period` | Month-year label |
| `YTD` | Flag for whether the month falls within the year-to-date window (used by the YTD slicer) |

---

## 🛠️ Tools & Techniques

- **Microsoft Excel**
- Excel Tables for dynamic, expandable source data
- Pivot Tables and Pivot Charts
- Slicers connected to multiple pivots
- Calculated helper columns (FY, YTD flag, month ordering)
- Conditional formatting (colour fills, data bars)
- Linked KPI cards (shapes driven by pivot outputs)
- Custom number formats and a consistent navy & amber colour theme

---

## 📁 Products Covered

HSD (Diesel) · MS (Petrol) · LPG · Petroleum Coke · Naphtha · ATF · FO & LSHS · Bitumen · Lubricants & Greases · LDO · SKO (Kerosene) · Others

---

## 🚀 How to Use

1. Download `Fuel_Demand_Tracker.xlsx`
2. Open it in Microsoft Excel (2016 or later recommended)
3. Go to the **Dashboard** sheet
4. Use the **Products** and **YTD** slicers to explore the data
5. To update with new months: add rows to the `Fuel` table, then **Data → Refresh All**

---

## 📚 Data Source

**Petroleum Planning & Analysis Cell (PPAC)**, Ministry of Petroleum & Natural Gas, Government of India: *Consumption of Petroleum Products* (provisional data).
🔗 https://ppac.gov.in

> Note: Figures are provisional and may be revised by PPAC. Units are '000 tonnes unless stated (1 MMT = 1,000 thousand tonnes).
