# nyc-taxi-lakehouse

A Medallion Architecture pipeline on NYC Yellow Taxi data (January–April 2026), built with Databricks Free Edition, PySpark, SQL and Delta Lake.

## How to run
1. Run `01_setup`, then upload the trip files to `raw/trips` and the zone lookup to `raw/zones`.
2. Run `02_bronze`, then `03_silver` for the first full load.
3. Add a new month, rerun `02_bronze`, then run `04_incremental`.

`00_transforms` holds the shared cleaning logic.

## Bronze Layer – Initial Ingestion (January–March 2026)

Successfully ingested the NYC Taxi dataset into the Bronze layer using **Databricks Free Edition**.

| Table | Row Count |
|---|---:|
| `bronze_trips` | 11,077,206 |
| `bronze_zones` | 265 |

- **Source:** NYC Taxi Dataset
- **Architecture:** Medallion Architecture
  
**Note:** The trip files use `TIMESTAMP_NTZ`, so the `timestampNtz` Delta table feature had to be enabled before loading.

## Silver Layer – Cleaning and Validation (January–March 2026)

| Result | Row Count |
|---|---:|
| `silver_trips` | 10,494,332 |
| `silver_trips_rejected` | 582,874 |

| Reject reason | Rows |
|---|---:|
| invalid_distance | 366,573 |
| invalid_duration | 134,800 |
| invalid_amount | 81,456 |
| outside_file_month | 42 |
| duplicate | 3 |

- Rejected rows are kept with a reason for auditing, not deleted.
- Each row is counted under the first rule it failed.
- The data has no trip ID, so duplicates are matched on vendor, timestamps, zones, fare and total.

## Incremental Load – April 2026

| Table | Before | After |
|---|---:|---:|
| `bronze_trips` | 11,077,206 | 14,908,446 |
| `silver_trips` | 10,494,332 | 14,170,139 |
| `silver_trips_rejected` | 582,874 | 738,307 |

- `COPY INTO` skips files that are already loaded.
- Only files not yet in Silver are processed, using `MERGE` for good rows.
- Rerunning the load leaves the row counts unchanged.
- A rerun test caught duplicate rejected rows, which I fixed in the shared cleaning function.