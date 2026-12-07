# 0007. Protocol-agnostic ingestion and NATS JetStream backbone

- **Status:** Accepted — provisional (made before validation; revisit in create-app Phases 3 and 7).
  The choice of the first two protocol adapters is still open.
- **Date:** 2026-12-07
- **Origin:** team decision log, ADR-006

## Context

The core must be isolated from noisy, malformed and vendor-specific OT/IoT protocols (`AGENTS.md`:
protocol-agnostic core). The backbone must fit the 12 GB hub, carry no commercial licensing traps, and keep a
cheap escape route to Kafka.

## Decision

Three-layer ingestion: **pluggable stateless protocol adapters → canonical messaging backbone → core
monolith**, with **NATS JetStream** (Apache-2.0, CNCF) as the backbone and the Spring Modulith Event
Publication Registry in PostgreSQL for transactional outbound delivery. Domain modules use Spring messaging
abstractions only and never import broker SDKs.

**Kafka-portability guardrails:**

1. Coarse streams (`telemetry.raw`, `events.critical`, `commands.requested`, `commands.ack`); `tenantId`,
   `protocol`, `assetId` travel in headers/keys, not in deep wildcard subjects.
2. All southbound commands are asynchronous (`CommandRequested` → `CommandAcknowledged`, linked by
   `correlationId`); no synchronous NATS request-reply.
3. At-least-once delivery with a unique `eventId` and device timestamp on every message; idempotency is
   enforced in PostgreSQL/TimescaleDB.
4. Remote-site/WAN bridging lives inside adapters or the infrastructure topology, never in application code.
5. No application state in JetStream KV or Object Store.

**Adopted patterns (inspired by Eclipse Hono):**

1. **Telemetry vs. critical events:** `telemetry.raw` (high-frequency readings; shedding an isolated tick
   under backpressure is acceptable) vs. `events.critical` (alarms and state changes; strict at-least-once,
   durable, prioritised for incidents).
2. **Connection-aware southbound routing:** the core publishes to `commands.requested`; the adapter layer
   routes each command to the adapter instance holding the device's live session, or queues it until the
   device's next wake/poll window.
3. **Normalised device identity and lifecycle:** adapters authenticate field credentials at the edge, map
   them to `(tenantId, assetId)`, and emit `DeviceConnected` / `DeviceDisconnected` on `events.critical`.

## Alternatives considered

- **EMQX as the core backbone** — BSL 1.1 restrictions since v5.9, MQTT-centric, `ExProto` removed.
- **Eclipse Hono** — needs Kafka/AMQP, lacks OT protocols (Modbus, OPC UA, IEC 60870-5-104), ~8 GB RAM,
  duplicates the asset registry and Zero Trust layers.
- **Kafka (KRaft) on day 1** — ~1.5–2 GB RAM; kept as a future swap target.

## Consequences

- ~30–50 MB RAM; clean 1–2 day path to Kafka if long replay or stream analytics are needed.
- v1 has no actuation (see `docs/PRODUCT.md`), so the command channels stay design-only until a safety ADR
  exists.
- Open: choose the first two adapters. For the power-distribution beachhead, IEC 60870-5-104 or Modbus TCP
  (OT) plus MQTT are the candidates.
