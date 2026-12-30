# Power BI Operations Dashboard Showcase

> **Problem:** plant and operations managers get OEE, quality, scrap, downtime and energy numbers from different spreadsheets, late and inconsistent.
>
> **For whom:** manufacturing and operations teams that want one trustworthy Power BI view of production performance — executive summary plus drill-down by line, shift and product.
>
> **What this demonstrates:** a star-schema KPI model, a KPI dictionary, example DAX measures and a page-by-page dashboard design for operations analytics.
>
> **Honest scope:** this is a **showcase built on synthetic manufacturing data — not a real client project**. There is no PBIX file in this repo yet; this README documents the model and measures I build for clients, and the dashboard is delivered as a PBIX/report in a paid engagement.
>
> **Hire me on Fiverr** — Power BI dashboard packages from **150 USD**: https://www.fiverr.com/samrdzv1/design-clean-and-interactive-power-bi-dashboards-for-your-business

---

## Proposed star schema

```
                 DimDate          DimShift
                    \              /
DimLine ─────── FactProduction ─────── DimProduct
                    /
        DimDowntimeReason      DimQualityDefect
```

- **FactProduction** — one row per line/shift/order: planned time, run time, total units, good units, scrap units, energy kWh
- **Dimensions** — Date, Shift, Line/Machine, Product, Downtime Reason, Quality Defect
- **Measures table** — all DAX in one place, grouped by OEE / Quality / Downtime / Energy

## KPI dictionary

| KPI | Definition |
|---|---|
| OEE | Availability × Performance × Quality |
| Availability | Run time ÷ Planned production time |
| Scrap % | Scrap units ÷ Total units |
| First Pass Yield | Units passing first time ÷ Units started |
| Downtime Hours | Sum of unplanned stop time |
| Energy per Unit | Total kWh ÷ Good units |

## Example DAX measures

```dax
Availability =
DIVIDE ( SUM ( FactProduction[RunMinutes] ), SUM ( FactProduction[PlannedMinutes] ) )

Quality Rate =
DIVIDE ( SUM ( FactProduction[GoodUnits] ), SUM ( FactProduction[TotalUnits] ) )

Performance =
DIVIDE (
    SUM ( FactProduction[TotalUnits] ),
    SUM ( FactProduction[RunMinutes] ) * AVERAGE ( DimProduct[IdealRatePerMinute] )
)

OEE = [Availability] * [Performance] * [Quality Rate]

Scrap % =
DIVIDE ( SUM ( FactProduction[ScrapUnits] ), SUM ( FactProduction[TotalUnits] ) )

First Pass Yield =
DIVIDE ( SUM ( FactProduction[FirstPassUnits] ), SUM ( FactProduction[UnitsStarted] ) )

Downtime Hours =
DIVIDE ( SUM ( FactProduction[DowntimeMinutes] ), 60 )

Energy per Unit =
DIVIDE ( SUM ( FactProduction[EnergyKWh] ), SUM ( FactProduction[GoodUnits] ) )
```

## Dashboard pages

1. **Executive overview** — OEE, scrap %, downtime and energy per unit cards, trend vs target, worst lines
2. **Production & OEE** — availability/performance/quality breakdown by line, shift and product
3. **Quality & scrap** — defect Pareto, scrap % trend, first pass yield
4. **Downtime** — Pareto of stop reasons, MTBF-style views, planned vs unplanned
5. **Energy** — kWh and energy per unit by line/product, cost estimate

## How it adapts to your data

- **Excel / CSV exports** — Power Query cleans and reshapes them into the star schema
- **SQL (MySQL, PostgreSQL, SQL Server)** — direct query or import with incremental refresh
- **APIs / IoT feeds** — scheduled ingestion into a staging table, then the same model

The KPI definitions are agreed with you first, so the numbers match how your plant already talks about performance.

## Hire me

Want this dashboard on your production data? **Packages from 150 USD on Fiverr:** https://www.fiverr.com/samrdzv1/design-clean-and-interactive-power-bi-dashboards-for-your-business

— Samuel Rodriguez · Data, IoT & AI automation · Kraków, remote worldwide
