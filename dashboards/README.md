# Dashboard

**[Brazil Credit Delinquency on Tableau Public](https://public.tableau.com/app/profile/lu.za.b.a.morte/viz/BrazilCreditDelinquency/Dashboard12)**

Tableau Public cannot connect to a warehouse, so the dashboard reads a CSV export of `reporting.rpt_delinquency_monthly`. No credentials go into the published workbook.

**[Executive summary on Looker Studio](https://datastudio.google.com/reporting/bdfa8324-0d3e-4e54-9c9d-2628d5019ce8)**

## Looker Studio

A one-page executive summary built from the same CSV (uploaded as a file, so no warehouse credentials are involved):

- Four scorecards for the latest month (outstanding portfolio, nonperforming rate overall, for individuals and for companies), each compared with the same month a year earlier. A rising rate shows in red.
- Nonperforming rate by month for individuals and companies, with a note on the January 2025 accounting change.
- Nonperforming rate by product group for the latest month.

Calculated fields (rates are computed after aggregation, as in Tableau and dbt):

| Field | Formula |
|---|---|
| `Month` | `PARSE_DATE("%Y-%m-%d", month_date)` (the uploaded CSV keeps dates as text) |
| `Nonperforming rate` | `SUM(nonperforming_portfolio) / SUM(outstanding_portfolio)` |
| `Outstanding (R$ tn)` | `SUM(outstanding_portfolio) / 1000000000000` |
| `Individuals rate` | `SUM(CASE WHEN customer_type = "PF" THEN nonperforming_portfolio ELSE 0 END) / SUM(CASE WHEN customer_type = "PF" THEN outstanding_portfolio ELSE 0 END)` |
| `Companies rate` | the same with `"PJ"` |

To refresh: export again, then in Looker Studio open **Resource → Manage added data sources**, replace the file and update the latest-month date range on the scorecards and the ranking.

## Power BI

Built in the Power BI service from the same CSV (table `monthly`). One page, **What got worse in a year**: two cards (latest rate and change against the same month a year earlier), a table of products sorted by the change in percentage points with data bars, a product × region heatmap (matrix with background color scale) and a slicer for individuals and companies.

The DAX is in [powerbi/measures.dax](powerbi/measures.dax). The latest month is found with `ALL`, so it does not move with the slicer, while the slicer still filters the rates. The comparison uses `EOMONTH(latest, -12)` because the dates are month ends and the model has no calendar table. A screenshot is in [docs/img/powerbi.png](../docs/img/powerbi.png).

To refresh: export again, replace the file in the semantic model and refresh; the latest month moves on its own.

## Export

```bash
python dashboards/export_reporting.py                 # local DuckDB (default)
python dashboards/export_reporting.py --target dev    # Snowflake (source .env first)
```

The file lands in `dashboards/data/reporting_monthly.csv` (ignored by git) and the script prints the latest `month_date`, to check the dashboard's "data as of" label.

## Views

1. Map: nonperforming rate by state, latest month.
2. Line: nonperforming rate per product group over time, with a reference line at January 2025 (CMN Resolution 4,966 accounting change).
3. Bars: individuals (PF) vs companies (PJ).

The rate is a calculated field, `SUM([Nonperforming Portfolio]) / SUM([Outstanding Portfolio])`, so it stays correct at any filter. Never average the `nonperforming_rate` column.

## Refresh

When the BCB publishes a new batch (the weekly watcher opens a `bcb-release` issue): load it, run `dbt build`, export again, then in Tableau Public replace the data source with the new CSV and republish.
