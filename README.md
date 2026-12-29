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
