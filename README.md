# sales-etl-pipeline-


A Python data pipeline that ingests messy raw sales data, cleans it, loads it into a Star Schema database, and auto-generates 5 business KPI reports.

## What it does
- **Extract** — reads raw CSV and profiles data quality issues
- **Transform** — fixes 5 real-world problems: duplicates, nulls, type mismatches, date format errors, schema violations
- **Load** — inserts clean data into SQLite using a Star Schema (fact + dimension tables)
- **Reports** — runs 5 automated SQL KPI queries: monthly revenue, top products, customer lifetime value, average order value, revenue by category

## Tech Stack
- Python, Pandas, SQLite, pytest

## Data Problems Handled
| Problem | Fix |
|---|---|
| Duplicate rows | drop_duplicates() |
| Null critical fields | dropna(subset=[...]) |
| Price = "free" (string) | pd.to_numeric(errors='coerce') |
| Mixed date formats | Custom multi-format parser |
| Negative quantities | Schema validation filter |

## Tests
8 pytest unit tests — one per data quality fix, plus a regression test for the date parsing bug and a happy path test.

## How to run
```
pip install pandas pytest
python run_pipeline.py
```
