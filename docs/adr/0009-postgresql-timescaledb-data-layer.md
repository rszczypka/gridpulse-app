# 0009. Unified relational and time-series data layer: PostgreSQL 18 + TimescaleDB

- **Status:** Accepted — provisional (made before validation; revisit in create-app Phase 7)
- **Date:** 2026-12-07
- **Origin:** team decision log, ADR-008

## Context

The platform needs relational domain state (assets, incidents, audit) and high-frequency telemetry. Running
two database engines on a 12 GB node doubles operational, backup and security work.

## Decision

Use **PostgreSQL 18** (supported through November 2030) with **TimescaleDB 2.32+** as the single engine:

- **Schema per module:** each module owns a schema (e.g. `telemetry`, `assets`, `incidents`, `audit`), with
  **no cross-schema foreign keys** and separate Flyway migration paths.
- **Hypertables** for telemetry in the `telemetry` schema.
- **Transactional outbox:** the Spring Modulith Event Publication Registry lives in PostgreSQL.

## Alternatives considered

- **Separate time-series DB (QuestDB / InfluxDB)** — a second engine with no scale justification yet.
- **Distributed SQL (CockroachDB) on day 1** — more RAM and operations; deferred to optional active-active
  experiments.

## Consequences

- Full ACID and standard SQL across relational and time-series data; any module's schema can be extracted
  into its own database later.
- Open: retention/downsampling and backup/DR policy (decision-log open area 6).
- The TimescaleDB licence differs by feature (Apache-2.0 core vs. Timescale License for some features); check
  before relying on compression or continuous aggregates (`AGENTS.md` licence rule).
