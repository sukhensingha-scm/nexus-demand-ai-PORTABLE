# NEXUS Demand AI — Portable Windows Usage Instructions

## 1. Verify Checksum Before Extraction (Recommended)

In Windows PowerShell:

```powershell
Get-FileHash .\NEXUS-Demand-AI-Portable.zip -Algorithm SHA256
```

Confirm the printed hash equals:

```text
29BDB3C81901CC149521D2D15DB0534013669119156543F6E6A2A51BEF570003
```

---

## 2. Extract & Launch

1. Extract `NEXUS-Demand-AI-Portable.zip` to a local writable directory such as `C:\Apps\NEXUS-Demand-AI-Portable\` (avoid `Program Files` unless elevated).
2. Double-click **`NEXUS Demand AI.exe`** or **`START_NEXUS.bat`**.
3. Wait for startup (`~11–34s` depending on first-run template initialization). Your default browser opens `http://127.0.0.1:8000` automatically.
4. Use **`CHECK_NEXUS.bat`**, **`STOP_NEXUS.bat`**, **`BACKUP_NEXUS.bat`**, and **`RESTORE_NEXUS.bat`** for service checks, clean shutdown, and workspace ZIP backups.

---

## 3. Working with Your Own FMCG Data

1. Open **Workspaces & Backup** in the sidebar and create an isolated user workspace (for example `My Company FY26`). Your data remains separate from the `demo_bcfl` benchmark workspace.
2. Open **Data Input Centre -> Data Input Help & Library (15)** to browse documentation and download CSV/XLSX templates (`01_Historical_Sales_Template` through `15_External_Demand_Signals_Template`, `NEXUS_Complete_FMCG_Sample_Workbook.xlsx`, `My_FMCG_Test_3_SKU_12_Months.csv`, or `My_FMCG_Test_36_Months_Seasonal.xlsx`).
3. Upload CSV/XLSX/XLS/Parquet via the **10-Stage Import Wizard** or paste rows into **Manual Entry Grids**.
4. Switch filters via **MSKU / SSKU / SKU** searchable dropdowns and run forecasts, backtests, `SS_Workbench` overrides, inventory optimization, Digital Twin scenarios, or Excel/CSV/PDF exports.
5. Note on seasonality: annual monthly seasonality (`seasonal_period = 12`) requires at least `24` monthly observations (`2` full seasonal cycles) for Holt-Winters seasonal models; `12`-month uploads can use Seasonal Naive, SES, Holt, or Croston (for intermittent SKUs) with explicit data-sufficiency notices.

---

## 4. Privacy & Offline Operation

- Runs strictly locally on `127.0.0.1` loopback.
- All workspaces, SQLite metadata, DuckDB analytics, forecasts, and backups reside solely inside local `UserData/` storage (or `%LOCALAPPDATA%\NEXUS-Demand-AI\UserData` if launched from a removable USB drive to prevent database corruption).
