# Aviation Revenue & FinOps Analytics on Databricks

Hands-on pipeline by **Sultan Sundetkazin** — Senior System Analyst / Technical PM.
5 years at Air Astana (Amadeus Altéa PSS, PROS, B2B booking platform +$2M revenue),
10+ years fintech data (Halyk Finance, Globerce Capital / Freedom Bank).

## Stack
Databricks Community Edition · Delta Lake · PySpark SQL · FinOps cost modeling

## What it does
1. **Ingestion** — 10,000 flight bookings (8 routes, 5 channels, 3 cabin classes) → Delta table
2. **Revenue analytics** — route yield, channel mix, monthly seasonality
3. **FinOps** — simulated Azure/Databricks cluster costs by team and cluster type

## Key findings from my run
- **Direct Web** leads revenue-per-booking ($8,536) vs OTA ($8,134) — the direct-channel
  thesis I proved at Air Astana (B2B platform, +$2M, +60%)
- **TMC/B2B** is #2 ($8,505/booking) — the channel I built and scaled
- **AUH–ALA (Almaty)** in top-3 revenue routes with lower volume → higher yield per seat
- **FinOps:** Job clusters $0.08/hr vs All-Purpose $0.1499/hr → migrating ETL
  workloads to Job clusters saves ~47% on pipeline spend
- **SQL warehouse** is the costliest type ($0.22/hr, $238 total) → use it for BI
  queries only, dashboards should read pre-aggregated Delta tables

## Files
- `01_aviation_analytics.py` — notebook source code
- `01_aviation_analytics_results.html` — exported notebook with outputs
- `finops_by_cluster_type.csv` — FinOps summary export
- `screenshots/` — revenue, channel, and FinOps tables

## Contact
sultan.sundetkazin@gmail.com · linkedin.com/in/sultan-sundetkazin
