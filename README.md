# Schema Drift Auditor

A Jupyter-based data auditing tool that automatically detects schema drift,
type mismatches, and statistical anomalies between two versions of a dataset —
flagging silent data-quality regressions before they hit downstream reports.

## Why I built this
Data pipelines break silently all the time — a source file gets a renamed
column, a data type quietly changes, or a null rate creeps up — and it's
often not caught until a report looks wrong weeks later. This tool automates
the comparison so those issues surface immediately.

## What it detects
- **Renamed / added / removed columns** — fuzzy-matched using `difflib`, not
  just exact name comparison
- **Type drift** — e.g. a numeric column that silently became a string
- **Null-rate drift** — flags columns where missing-data rate shifted
  significantly
- **Statistical drift** — flags columns where the mean shifted beyond a
  z-score threshold (e.g. a hidden pricing change)
- **Severity-scored visual report** — color-coded table + bar chart showing
  exactly what changed and how severe it is
  
Sample summary:
1 column(s) removed: quantity
1 column(s) added: payment_method
1 column(s) changed type
2 column(s) show statistical drift

## Tech stack
- Python, pandas, numpy, difflib, matplotlib
- Jupyter Notebook

## How to run
1. Clone this repo
2. `pip install pandas numpy matplotlib jupyter`
3. Open `schema_audit.ipynb` and run all cells
4. Swap in your own two CSVs by changing the file paths in Cell 2

## Known limitations
- Fuzzy column matching relies on name similarity, so renames like
  `region` → `sales_region` may need a lower similarity threshold or
  content-based matching (a planned improvement)
- Currently supports CSV input; adding Excel/Parquet support is a next step

## Future improvements
- Content-based column matching (compare value distributions, not just names)
- Support for auditing more than two dataset versions (full lineage)
- Export report as PDF/HTML for sharing with non-technical stakeholders
