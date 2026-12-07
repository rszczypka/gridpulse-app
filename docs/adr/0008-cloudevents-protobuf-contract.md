# 0008. Canonical payload contract: CloudEvents binary mode + Protobuf, governed by `buf`

- **Status:** Accepted — provisional (made before validation; revisit in create-app Phase 4)
- **Date:** 2026-12-07
- **Origin:** team decision log, ADR-007

## Context

Adapters, the backbone (NATS, possibly Kafka later) and the core need one contract that routers,
deduplicators and tracing can read without deserialising payloads, that is cheap on 2 ARM cores, and that
guards against breaking changes without a runtime schema registry.

## Decision

- **Envelope:** CloudEvents v1.0, **binary content mode**. `ce-id`, `ce-type`, `ce-source`, `ce-tenantid`,
  `ce-correlationid` and W3C `traceparent` travel as broker headers.
- **Payload:** Protocol Buffers in a shared `contracts/` module of this repo. Binary on the internal backbone
  only; REST/JSON (OpenAPI) at the frontend edge.
- **Governance:** `buf lint` + `buf breaking` in GitHub Actions CI (no runtime cost).

**Deferred design hints (decide in Phase 4 domain modelling):**

- Dual timestamps: `device_time` and `ingested_time`, for telemetry buffered through WAN outages.
- Data-quality flag (OPC UA / IEC 60870-5-104 style: `GOOD`, `UNCERTAIN`, `BAD_SENSOR`, `STALE`).
- Strongly typed `oneof` values with canonical SI/UCUM units, normalised at the adapter boundary.
- Command expiry / safety TTL: `expires_at` + `idempotency_key` on southbound commands.

## Alternatives considered

- **JSON + JSON Schema** — easier to debug; 3–5× larger payloads and more GC/CPU.
- **Apache Avro** — needs a runtime schema registry (~0.5–1 GB RAM); poor fit with NATS.
- **CBOR / MessagePack** — better for constrained edge protocols than as an internal contract.

## Consequences

- Polyglot codegen (Java, TypeScript, Swift for the iOS app via the REST edge, Go/Rust for adapters).
- Debugging binary messages needs tooling (`buf curl`, a decoding CLI).
