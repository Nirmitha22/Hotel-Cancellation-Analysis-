# Hotel Booking Cancellation Analysis

Same hotel booking dataset, analyzed four different ways: SQL, Python, Excel, and Power BI. Built to compare how each tool handles the same set of questions — cancellation rates, seasonality, guest demographics, top countries — using one shared dataset.

## What's in here

~119K hotel booking records (City Hotel vs. Resort Hotel) get enriched once in Excel, then picked up separately by a SQL query set, a Python notebook, an Excel dashboard, and a Power BI report. No single "app" ties these together — each tool is a self-contained look at the same data.

## Features

- Cancellation rate breakdown by hotel type, month, and country
- Guest composition analysis (adults/children/babies, couples/families/singles) and how it correlates with cancellations
- Room type demand and reserved-vs-assigned room mismatches
- Four parallel implementations (SQL / Python / Excel / Power BI) of the same core analysis, so you can compare approaches side by side

## Preview

**Power BI Dashboard**
![Power BI Dashboard](screenshots/powerbi_dashboard.png)

**Python Notebook**
![Python Notebook](screenshots/python_notebook.png)

**SQL Queries**
![SQL Queries](screenshots/sql_queries.png)

## Skills Demonstrated

- SQL: aggregation, filtering, subqueries, window functions (`ROW_NUMBER`, `RANK`), CTEs
- Python / pandas: data loading, cleaning, groupby aggregations, correlation analysis
- Data visualization: matplotlib (line, bar, pie), Power BI (cards, map, donut, clustered/stacked charts)
- Excel: Power Query for data import/transformation, PivotTables, chart-based dashboarding
- Working with one dataset across multiple BI/analytics tools and keeping the analysis consistent between them

## Tech Stack

| Category | Tools |
|---|---|
| Languages | Python 3, SQL |
| Python libs | pandas, numpy, matplotlib |
| Notebook | Jupyter (`.ipynb`) |
| BI / Spreadsheet | Excel (Power Query, PivotTables, Charts), Power BI Desktop |
| Docs | Word (`.docx`) |
| Data | XLSX, CSV |

## How the data flows

```
Raw CSV (119,390 rows, 12 columns)
        │
        ▼
Excel Power Query ("Query - hotel_booking")
  → adds room_status, guest_type
        │
        ▼
Enriched dataset (14 columns)
        │
   ┌────┼─────────────┬─────────────────┐
   ▼    ▼             ▼                 ▼
 SQL   Excel        Python            Power BI
queries PivotTables/  notebook          report
        Dashboard     (pandas/EDA)
```

`data/hotel_cancellation.xlsx` is the enriched version and the one actually loaded by the notebook. The raw CSV is the original 12-column export before `room_status` and `guest_type` were added.

## Repository Structure

```
archive/
├── data/
│   ├── hotel_cancellation.xlsx           # Enriched dataset + PivotTables + Dashboard sheet
│   └── hotel_cancellation_raw.xlsx.csv   # Original 12-column export
├── powerbi/
│   ├── hotel_cancellation..pbix          # Power BI report (1 page, 10 visuals)
│   └── powerbi_report.docx               # Notes on each visual
├── python/
│   ├── hotel_cancellation.ipynb          # EDA notebook
│   └── python.docx                       # Notes on each notebook step
├── query/
│   ├── hotel_cancellation.txt            # 16 SQL queries
│   └── hotel_cancellation.docx           # Notes on each query
└── screenshots/                          # Preview images used in this README
```

- **data/** — the shared dataset both raw and enriched
- **powerbi/** — the Power BI report plus a write-up of what each visual shows
- **python/** — the EDA notebook plus a write-up of what each step does
- **query/** — the SQL query set plus a write-up of what each query demonstrates

## Data

Raw columns: `hotel`, `is_canceled`, `arrival_date_year`, `arrival_date_month`, `adults`, `children`, `babies`, `country`, `reserved_room_type`, `assigned_room_type`, `reservation_status`, `reservation_status_date`

Two columns get added in the Excel workbook via Power Query:
- `room_status` — Desired/Undesired, based on whether the assigned room matches the reserved one
- `guest_type` — Couples/Single/Families, derived from the adults/children/babies split

Data quality notes from the EDA: `country` is missing on 488 rows, `children` on 4 rows. Overall split is 38,173 City Hotel bookings vs. 24,641 Resort Hotel.

## Prerequisites

- **Notebook**: Python 3, Jupyter, pandas, numpy, matplotlib
- **Excel workbook**: Excel 2016+ (for Power Query / PivotTables)
- **Power BI report**: Power BI Desktop
- **SQL queries**: any engine that supports window functions and CTEs (MySQL 8+, Postgres, SQL Server) — you'll need to create and load the `hotel_cancellation` table yourself, there's no schema/seed script included

## Configuration

The notebook has a hardcoded path from the original author's machine:

```python
df = pd.read_excel(r"C:\Users\Nirmitha\OneDrive\Documents\Book1.xlsx")
```

Point it at the actual dataset before running:

```python
df = pd.read_excel("../data/hotel_cancellation.xlsx")
```

## Running it

**Notebook**
```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook python/hotel_cancellation.ipynb
```
Fix the file path first (see above).

**Excel** — open `data/hotel_cancellation.xlsx`. Three sheets: `hotel_booking` (raw table, live Power Query connection), `Pivote` (PivotTables), `Dashboard` (charts/KPIs).

**Power BI** — open `powerbi/hotel_cancellation..pbix`. Single page, 10 visuals: bookings by month/hotel, adults by month, arrival year by hotel, adults by guest type, reservation status by hotel, adults by country (map), cancellation status, plus Total Bookings / Total Cancellations / Cancellation Rate cards.

**SQL** — load either CSV into a `hotel_cancellation` table, then run the queries in `query/hotel_cancellation.txt` one at a time. `query/hotel_cancellation.docx` explains what each one is for.

## Known Limitations

- Notebook path is hardcoded to the original author's machine
- No DDL/seed script for the SQL side — table setup is manual
- `room_status` and `guest_type` only exist in the enriched XLSX, not the raw CSV
- Missing values in `country` (488) and `children` (4) aren't handled anywhere
- Power BI report is a single static page, no drill-through or bookmarks
- No tests, no CI, no data validation

## Future Improvements

- Make the notebook's data path configurable instead of hardcoded
- Add a DDL/seed script so the SQL queries run without manual table setup
- Split the Power BI report into multiple pages with drill-through
- Add a cancellation-prediction model on top of the current descriptive analysis
- Handle the missing `country`/`children` values explicitly

## Credits

Analysis and reporting by **Nirmitha N**.
