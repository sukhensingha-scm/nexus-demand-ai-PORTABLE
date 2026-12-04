# NEXUS Demand AI v1.0.0 — Portable Windows Release Notes

**Product Owner & Creator:** Sukhen Singha (`Created by Sukhen`)  
**Release Artifact:** `NEXUS-Demand-AI-Portable.zip` (`403,590,952` bytes / `384.89 MiB`)  
**SHA256 Checksum:** `29BDB3C81901CC149521D2D15DB0534013669119156543F6E6A2A51BEF570003`  
**Target Platform:** Windows 10 / Windows 11 (64-bit) — Zero external Python, Node.js, or DB server prerequisites  

---

## Release Highlights

- **Self-Contained Portable Runtime:** Bundled FastAPI + Uvicorn (`127.0.0.1:8000` loopback only), React + TypeScript + ECharts Control Tower UI, DuckDB, SQLite, StatsForecast, LightGBM, XGBoost, CatBoost, and Google OR-Tools inside `NEXUS Demand AI.exe`.
- **Isolated Multi-Workspace Management:** Pre-seeded synthetic BCFL demo workspace (`demo_bcfl`: `360` SKUs, `360` MSKUs, `49` SSKUs, `262,080` demand rows, `1,562,518` total fact rows) strictly isolated from user workspaces. Supports create, rename, duplicate, archive, delete confirmation, `.zip` backup/restore, and versioned dataset rollback.
- **Data Input Centre & 15-Template Library:** 10-Stage CSV/XLSX/XLS/Parquet Ingestion Wizard with synonym auto-mapping (`Sales_Quantity`, `demand_quantity`, `SKU`, `Date`), date chronology validation, per-SKU observation reporting, Excel-paste Manual Entry Grids, configurable preprocessing, and interactive documentation + downloadable templates for all 15 FMCG datasets.
- **Commercial Hierarchy Search (`SearchableSelect`):** Full searchable multi-tier filters for Division, SBU, Category, Brand, MSKU, SSKU, SKU, Region, State, and Channel without 120-item dropdown truncation.
- **Quantitative Forecasting & Statistical Rigor:** 26-model registry with calendar-accurate monthly horizons (`DateOffset`), seasonal cycle validation (`>= 2 * seasonal_period` required for Holt-Winters), data sufficiency warnings (`12`-month vs `24`-month/36-month seasonal checks), Croston/SBA/TSB intermittent demand handling, rolling-origin backtesting, and `SS_Workbench` 5-layer forecast lineage.

## Release Assets (`NEXUS_GitHub_Release/`)

- `NEXUS-Demand-AI-Portable.zip`
- `NEXUS-Demand-AI-Portable.zip.sha256`
- `RELEASE_NOTES.md`
- `USAGE_INSTRUCTIONS.md`
