# Chicago Public Library Circulation Analysis (2011–2022)

MIS210 – Python Programming data-analysis assignment. Combines 12 years of Chicago
Public Library circulation data (one CSV per year) into a single dataset and analyses
it with **pandas** and **matplotlib**.

## Contents

| Path | Description |
|------|-------------|
| `Dataset/circ_2011.csv … circ_2022.csv` | Raw yearly circulation files (source: City of Chicago Data Portal) |
| `Dataset/MIS210_Assignment_STUDENTID.ipynb` | The analysis notebook (all 8 tasks) |
| `Dataset/Chicago_Library_Circulation_2011_2022.csv` | Final merged & cleaned dataset produced by the notebook |
| `requirements.txt` | Python package versions |

## What the notebook does

1. **Load** – find all `circ_*.csv` files with `glob`.
2. **Combine** – read each year, standardise the messy raw columns, add a `year` column, and concatenate into one table.
3. **Explore** – shape, dtypes, missing values, unique branches/years.
4. **Select / slice / filter / sort** – `.loc`, `.iloc`, filtering, sorting.
5. **Transform** – add `average_monthly_circulation` (`ytd / 12`).
6. **Group & summarise** – totals per year and per branch with `groupby`.
7. **Visualise** – line, bar, and histogram charts.
8. **Save** – write the final merged CSV.

## Data cleaning notes

The raw portal files are inconsistent, so the notebook:

- reads comma-formatted numbers (`"8,427"`) as real integers,
- unifies the branch column (`LOCATION` vs `BRANCH`) to `branch`,
- drops the stray geographic `POINT (...)` column in 2020–2022,
- removes non-branch summary rows (online renewals, e-books, downloadable media, etc.)
  by detecting rows that never have a street address.

Result: **90 physical branches**, 963 branch-year records.

## Running it

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
jupyter notebook Dataset/MIS210_Assignment_STUDENTID.ipynb
```

## Data source

City of Chicago Data Portal — "Libraries – Circulation by Location" (one dataset per year).
