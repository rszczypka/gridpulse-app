## Data Engine

### Single PostgreSQL and TimescaleDB Engine
PostgreSQL 18 with TimescaleDB 2.32 or later is the single data engine. One schema per module; no cross-schema foreign keys; separate Flyway migration paths; telemetry in hypertables in the telemetry schema. Provisional: recorded before validation.
Source: docs/adr/0009-postgresql-timescaledb-data-layer.md.

### Check the TimescaleDB Licence
Before relying on compression or continuous aggregates, check the TimescaleDB licence: the Apache-2.0 core and the Timescale License differ by feature.
Source: docs/adr/0009-postgresql-timescaledb-data-layer.md.
