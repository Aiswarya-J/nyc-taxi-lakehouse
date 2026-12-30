# nyc-taxi-lakehouse
## Bronze Layer – Initial Ingestion

Successfully ingested the NYC Taxi dataset into the Bronze layer using **Databricks Free Edition**.

| Table | Row Count |
|---|---:|
| `bronze_trips` | 11,077,206 |
| `bronze_zones` | 265 |

- **Source:** NYC Taxi Dataset
- **Architecture:** Medallion Architecture
- **Status:** Initial ingestion completed and validated.
  
**Note:** The trip files use `TIMESTAMP_NTZ`, so the `timestampNtz` Delta table feature had to be enabled before loading.

## Silver Layer – Cleaning and Validation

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