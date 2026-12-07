# ph-rainfall-pipeline

Batch data pipeline that fetches 7-day rainfall forecasts from Open-Meteo for 10 Philippine cities, saves raw JSON snapshots, and loads them into PostgreSQL with every forecast version preserved. Orchestrated with Airflow 3 in Docker Compose.

**Pipeline:** Open-Meteo API → Python fetcher → partitioned raw JSON (`dt=` folders) → PostgreSQL, orchestrated by the `rainfall_pipeline` and `rainfall_backfill` DAGs.

**Reliability:** idempotent load keyed on `(city_id, forecast_date, fetched_at_utc)` with `ON CONFLICT DO NOTHING`; reloading a saved snapshot inserts 0 of 70 rows. 32 pytest tests. A backfill DAG reloads saved partitions.
