## Backend Architecture

### Strict Module Encapsulation
One deployable modular monolith. Domain modules are strictly encapsulated with isolated schemas and communicate through in-process asynchronous events; boundaries are verified by ArchUnit and Spring Modulith tests. Planned.
Source: docs/adr/0002-event-driven-modular-monolith.md; docs/adr/0004-core-application-stack.md.

### Messaging Abstractions, Never Broker SDKs
Domain modules use Spring messaging abstractions only and never import broker SDKs. Ingestion is stateless protocol adapters, then a messaging backbone, then the core monolith. Planned.
Source: docs/adr/0007-protocol-agnostic-ingestion-nats.md.

### Delivery Semantics and Idempotency
At-least-once delivery with a unique eventId and device timestamp on every message. Idempotency is enforced in PostgreSQL or TimescaleDB. Southbound commands are asynchronous (CommandRequested to CommandAcknowledged, linked by correlationId) with no synchronous request-reply. No application state in JetStream KV or Object Store. Planned.
Source: docs/adr/0007-protocol-agnostic-ingestion-nats.md.

### Coarse Streams
Use coarse streams (telemetry.raw, events.critical, commands.requested, commands.ack). Carry tenantId, protocol and assetId in headers or keys, not wildcard subjects. Telemetry may shed under backpressure; critical events stay durable. Planned.
Source: docs/adr/0007-protocol-agnostic-ingestion-nats.md.

### Transactional Outbox via the Modulith Registry
Event publication uses the Spring Modulith Event Publication Registry stored in PostgreSQL as the transactional outbox. Planned.
Source: docs/adr/0004-core-application-stack.md; docs/adr/0009-postgresql-timescaledb-data-layer.md.

### CloudEvents Binary Mode with Protobuf Payloads
Messages use a CloudEvents 1.0 envelope in binary content mode. Payloads are Protocol Buffers from the shared contracts/ module; buf lint and buf breaking run in CI. REST and JSON with OpenAPI at the frontend edge. Planned.
Source: docs/adr/0008-cloudevents-protobuf-contract.md.

### Java and Spring Backend Stack
Java 25 LTS with Spring Boot 4.2 and Spring Modulith 2.2, using Transactional Outbox publication. Provisional: recorded before validation.
Source: docs/adr/0004-core-application-stack.md.
