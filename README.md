# Startup Financial Dashboard (FY2026)

A 12-month financial model and 6-month forecast for a software startup in INR, built in **Google Sheets** (`12_startup_finance`) with revenue vs. expense tracking, burn rate, cash runway, margin trends, and scenario-ready assumptions.

## Business Question
Can founders and investors immediately see revenue growth, gross margin, monthly burn, cash runway, and the effect of funding—and test how growth assumptions change the outlook?

## Assumptions & Data
- **Currency:** Indian Rupees (INR)
- **Opening cash (1 Jan 2026):** INR 6,000,000
- **Default forecast growth rates:** 6% monthly revenue growth, 2% monthly expense growth
- **Tabs:**
  - `startup_dashboard`: Visual summary with all 5 charts
  - `KPIs`: Full-year summary metrics and expense breakdown (`A12:B17`)
  - `forecast`: 6-month projection (`+1` to `+6`) driven by `Assumptions`
  - `Model`: Monthly inputs (`A:J`) and calculated metrics (`K:U`, including funding in July)
  - `Assumptions`: Editable model inputs

## Key Insights
- **Revenue vs. cost growth:** Monthly revenue rose **90.0%** from January (210,000) to December (399,000), while total expenses grew from 475,000 to 670,000 (+41%).
- **Full-year totals:** FY Revenue **3,531,000**, FY Total Expenses **6,976,000**, FY Net Profit **-3,445,000**, FY Gross Margin **73.6%**.
- **Funding & runway:** A **3,000,000** funding round in July lifted cash balance temporarily before ending the year at **5,555,000**; recent 3-month average burn is **284,000** (~**19.6 months** runway).
- **Break-even & forecast:** At December's cost base (670,000), revenue still trails expenses. At 6% revenue and 2% expense growth, Month +6 narrows net loss to **-188,540** with cash at **4,194,171**.

## How to Change Inputs
1. Open the **Assumptions** tab.
2. Update the input values in column `B`:
   - `B2`: Opening cash (1 Jan 2026)
   - `B3`: Forecast monthly revenue growth %
   - `B4`: Forecast monthly expense growth %
3. Review the updated `forecast`, `KPIs`, and `startup_dashboard` charts; restore defaults before taking final screenshots.

## Repository Contents
- Google Sheets workbook: `12_startup_finance`
- `dashboard.png`: Screenshot of the `startup_dashboard` tab
- `README.md`: Project documentation
