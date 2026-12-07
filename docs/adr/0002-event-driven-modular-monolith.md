# 0002. Event-driven modular monolith

- **Status:** Accepted — provisional (made before validation; revisit in create-app Phase 3)
- **Date:** 2026-12-07
- **Origin:** team decision log, ADR-001

## Context

A single domain expert is building a mission-critical field-operations platform. Distributed-systems
overhead (network hops, distributed transactions, DevOps cost) is expensive at this size, but domain
boundaries must stay clean enough to extract modules later if their compute profiles diverge.

## Decision

Build the core backend as one deployable **event-driven modular monolith**: strictly encapsulated domain
modules, each with an isolated database schema, communicating through in-process asynchronous events.

## Alternatives considered

- **Traditional tightly coupled monolith** — accumulates complexity debt.
- **Microservices from day 1** — excessive operational overhead for a two-person team.

## Consequences

- ACID transactions within the process, simple deployment, fast recovery (target MTTR ~12 s).
- Module boundaries must be enforced by tooling (see ADR-0004), or they will erode.
- Wrong if: a module's load or release cadence diverges enough to justify extraction before v1.
