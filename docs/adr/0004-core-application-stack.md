# 0004. Core application stack: Java / Spring Modulith + React / TypeScript

- **Status:** Accepted — provisional (made before validation; revisit in create-app Phase 3)
- **Date:** 2026-12-07
- **Origin:** team decision log, ADR-003

## Context

The modular monolith (ADR-0002) needs first-class module-boundary enforcement and reliable internal eventing.
The operator console must render thousands of live assets on a map.

## Decision

- **Backend:** Java 25 (LTS) + Spring Boot 4.2 + Spring Modulith 2.2, with ArchUnit/Modulith boundary
  verification at test time and Transactional Outbox event publication.
- **Frontend:** React 19 + TypeScript + Vite, with TanStack Query and Leaflet / MapLibre GL for geospatial
  asset visualisation.

## Alternatives considered

- **Backend:** .NET, Go, TypeScript/NestJS.
- **Frontend:** Angular, Vue.

## Consequences

- Strong enterprise ecosystem; module encapsulation enforced by tooling.
- Not yet decided here: the **iOS field-crew app** stack (added to scope by the create-app intake; needs its
  own ADR).
- Follow-up: fill in the Commands table in `AGENTS.md` once the build is scaffolded.
