# FinOps Budget Control 2025-26: Power BI Project

An end-to-end **Power BI** project on financial operations (FinOps) data: 300 budget line items across 9 projects, 5 departments and 4 regions for FY 2025-26 (Apr 2025 to Mar 2026), covering budget vs actual tracking, risk analysis and an assessor review workflow. All amounts are in **INR Lakhs**.

## Business Problem
Finance leadership needs to know where spend exceeds budget, how risky the overruns are, and whether they are being caught in review. The raw data came as five files in mixed formats (CSV and Excel) with inconsistent text, duplicates, missing dates and combined `Dept | Region` fields.

## Files in this repository
| File | Description |
|---|---|
| `01_Transactions_Apr-Sep_FY26.csv` | Raw H1 transactions |
| `02_Transactions_Oct-Mar_FY26.xlsx` | Raw H2 transactions |
| `03_Project_Master.csv` | Project names and business units |
| `04_Budget_Actuals_Long.csv` | Budget and actual amounts (long format) |
| `05_Review_Log.xlsx` | Assessor, review status, due date, risk |
| `FinOps_Cleaned_Data.pbix` | Complete Power BI file: cleaning (Power Query), data model, DAX measures and the 3-page dashboard |
| `README.md` | Project documentation |
| `LICENSE` | MIT License |

## Tools & Skills
Power BI Desktop, Power Query (M), DAX, data modelling, drill-through, slicers, custom theme.

## Project Workflow
1. **Ingest** the five CSV/Excel sources in Power Query.
2. **Clean**: trim and standardise text, remove duplicates and blank keys, fill down missing dates, split `Dept / Region`, fix abbreviations (`Mktg`, `Ops`, `Med`), strip "INR" text, pivot budget/actuals.
3. **Model**: merge into `FinOps_Cleaned_data` (300 rows); 1:1 relationships on `Record ID` to Review_Log, Transactions and Budget_Actuals; many-to-one on `Project Code` to Project_Master.
4. **Measure** with DAX (below).
5. **Visualise** in a 3-page interactive report.

## DAX Measures
| Measure | Logic |
|---|---|
| Total final Budget | `SUM(Final Budget (INR Lakhs))` |
| Total Actual Budget | `SUM(Actual Budget (INR Lakhs))` |
| Variance | Actual minus Final Budget |
| Variance % | Variance / Final Budget |
| Budget Utilization % | `DIVIDE(Actual, Final Budget)` |
| High Risk Lines | `CALCULATE(COUNTROWS(...), Risk = "High")` |
| Reviews Assigned / Approved / Open | Row count / Approved count / Assigned minus Approved |
| Clearance % | Reviews Approved / Reviews Assigned |

## Dashboard Pages
| Page | Content |
|---|---|
| **Main Dashboard** | KPI cards, Final vs Actual combo chart, variance by department, spend by region, risk donut, assessor table, Department and Project slicers |
| **Department Details** | Drill-through on Department: KPIs and line-item table |
| **Assessor Details** | Drill-through on Assessor: review KPIs and line-item table |

## Key Insights
- **+₹1,005 L (+6.9%) overspend**: actual ₹15,474 L vs budget ₹14,469 L; 62% of line items exceeded budget.
- **IT is +12.2%** (+₹526 L), over half of the total overrun; **HR is the only department under budget** (-2.7%).
- **High-risk lines overspent by 34.8%** and explain about 80% of the total variance; Low-risk lines are 5.9% under budget.
- **32 of 42 High-risk lines were still Approved**, a gap in review control.
- Hotspots: IT-South (+17.8%), Marketing-East (+17.5%), IT-East (+15.0%).
- Top overrunning projects: Energy Savings (+11.6%), Fare Analytics (+10.2%), Pos Modernisation (+9.5%).
- Clearance rate is **73.3%**; 80 reviews remain open (28 Pending, 26 In Review, 26 Rework).

## Recommendations
1. Add a second sign-off gate for High-risk lines above a variance threshold.
2. Hold a budget review with IT and Marketing, focused on South and East.
3. Clear the 80 open reviews, starting with Rework items.
4. Re-baseline budgets for Energy Savings, Fare Analytics and Pos Modernisation.

## How to Use
Download `FinOps_Cleaned_Data.pbix` and open it in Power BI Desktop. To refresh from source, place the five raw files in one folder and update the paths in *Transform data > Data source settings*.

## License
Released under the [MIT License](LICENSE).
