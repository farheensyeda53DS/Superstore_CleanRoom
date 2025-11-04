
# Superstore Sales — Clean‑Room Power BI Dashboard

**New build from scratch** using synthetic/public sample data, new theme, new model, new M and DAX. No files were copied from any third‑party repo.

## Features
- Star schema with Orders, Returns, People, and a dedicated Date table
- KPI cards (Sales, Profit, Orders, Margin), Category contribution, YoY, 12‑month rolling
- Drill‑through on Customer and Product
- Tooltip pages for Category and Region
- Minimal Pro theme with single accent

## Quick Start
1. Open Power BI Desktop.
2. Create a **Text parameter** `DataFolder` with value `data/samples` (or a full path).
3. Import Queries from `src/m/Queries.md` (copy M into Power Query).
4. Create Date table (see `src/dax/Measures.md`) and mark as date table.
5. Paste measures from `src/dax/Measures.md`.
6. Apply theme: `theme/reportTheme.json`.
7. Refresh.

## Data
Synthetic tiny CSVs under `data/samples/`. Replace with your own data by changing the `DataFolder` parameter.

## Repo Map
- `data/samples/` — CSV samples
- `src/m/Queries.md` — Power Query (M)
- `src/dax/Measures.md` — DAX
- `theme/reportTheme.json` — Theme
- `docs/screenshots/` — Add screenshots after opening the report
- `meta/schema.md` — Tables/columns
- `meta/lineage.png` — Simple lineage diagram


## Open
- Open the `.pbix` (if added later) in Power BI Desktop.
- If using CSV/XLSX, place them in `./data/` and update data source paths.
- <img width="1536" height="1024" alt="ChatGPT Image Nov 4, 2025, 09_46_27 PM" src="https://github.com/user-attachments/assets/c6935f61-7591-4d19-85fc-aaac32a30178" />

