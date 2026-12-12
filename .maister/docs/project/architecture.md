# System Architecture

## Overview
GridPulse is planned as an event-driven modular monolith with a protocol-agnostic core. It is documented, not implemented. The architecture is provisional (ADR-0002, ADR-0004) and is revisited in the create-app journey.

## Architecture Pattern
**Pattern**: event-driven modular monolith (ADR-0002).

- Domain modules are isolated by database schema and communicate through in-process asynchronous events.
- Module boundaries are to be enforced by Spring Modulith or ArchUnit tests at test time (ADR-0004).
- Protocol and vendor specifics sit behind adapters at the edge, so domain logic does not depend on any field protocol.

## System Structure (planned)

### Ingestion
- **Purpose**: receive field-device data through pluggable stateless protocol adapters.
- **Transport**: NATS JetStream as the backbone, introduced after the first adapters (ADR-0007).
- **Open**: which two protocol adapters come first (DB-02).

### Domain modules
- **Domain**: power distribution v1. Core terms: Incident, Alarm, Feeder, Asset, Crew.
- **Responsibilities**: alarm-to-incident correlation, incident lifecycle, asset registry and health, audit trail.
- **Storage**: PostgreSQL with TimescaleDB, one schema per module (ADR-0009). Multi-tenancy is open (DB-07).

### Operator surfaces
- **Web operator console**: React map of assets and incidents.
- **iOS field-crew app**: native, stack undecided (DB-05).

### Contracts
- CloudEvents v1.0 envelopes with Protocol Buffers payloads, checked with `buf` in CI (ADR-0008). Planned `contracts/` module; not yet created.

## Data Flow (planned)
1. Simulated field devices send alarms through a protocol adapter.
2. The ingestion layer normalises alarms into events.
3. The correlation module groups alarms into incidents by feeder topology and time window.
4. The operator dispatches a crew; the crew app updates the job; restoration and closure are recorded.
5. Every action is written to the audit trail.

## Out of Scope (v1)
- Control and actuation channels are design-only. v1 is monitoring and workflow.

## Deployment Architecture (provisional)
- Oracle Cloud Always Free ARM64 hub with ephemeral Hetzner x86_64 nodes (ADR-0005)
- Infrastructure in a separate repository, managed with OpenTofu and a GitOps controller (ADR-0003, ADR-0006)

## Known Gaps
- Multi-tenancy versus schema-per-module (DB-07): must be decided before the first migration.
- Whether Kubernetes is needed for the first demo (DB-12).

---
*Based on docs/adr/0002 to 0009 and docs/PRODUCT.md. No code exists yet to analyse.*
