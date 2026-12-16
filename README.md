# Business Opportunities Dashboard · Power BI template

![Dashboard preview](dashboard-preview.png)

[Watch the 17-second demo video](media/dashboard-demo.mp4)

Free Power BI template to track a commercial pipeline (business opportunities / commercial leads).
**All data is fictional**: 520 opportunities, 8 made-up sales agents (KAMs), Jan 2025 to Dec 2026.

## Files
| File | What it is |
|---|---|
| `Business Opportunities Dashboard.pbix` | Ready-to-open report with sample data |
| `Business Opportunities Dashboard.pbit` | Template version (model + report, no data cached) |
| `Business Opportunities Dashboard.pbip` + folders | Same report as a Power BI Project (TMDL + PBIR), Git friendly |
| `business_opportunities_sample_data.xlsx` / `.csv` | Sample data, shows the expected columns |

## What's inside
**KPI cards:** Open BOs Amount, Negotiation BOs Amount, Closed BOs Amount (won + lost), Won BOs Amount, Win Rate % (won ÷ closed amount).

**Visuals**
1. Active pipeline by KAM: open + negotiation amount per sales agent.
2. Active vs Closed vs Won amount by quarter created.
3. Pipeline by stage.
4. Win rate vs closed amount by KAM (scatter): volume vs conversion.
5. Win rate by lead source.
6. Active opportunities table, largest first, with age in days.

**Slicers:** created date range, year, quarter, KAM, stage, region (more fields in the filter pane).

**Measures (table Opportunities, folder KPIs):** Total / Open / Negotiation / Won / Lost / Closed / Active BOs Amount, Win Rate %, # BOs counts, Weighted Pipeline (amount × probability), Avg Won Deal Size, BO Age (days).

## Use your own data
Transform data → query `Opportunities` → replace the `Source` step with your Excel/CSV/CRM export.
Keep these columns: BO ID, Account, Opportunity, Industry, Region, Country, KAM, Product Line, Lead Source,
Stage (Open / Negotiation / Won / Lost), Stage Group (Active / Closed), Created Date, Close Date, Amount USD, Probability %, Stage Order (1-4).

Made by Carlos Patiño. Feel free to use and adapt it.
