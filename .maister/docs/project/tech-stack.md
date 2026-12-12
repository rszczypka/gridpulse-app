# Technology Stack

## Overview
This document records the technology choices for GridPulse. The repository holds documentation and configuration only: no application code, package manifests, build files or CI workflows exist yet. Every choice below is recorded in an ADR and is **provisional** unless noted, meaning it was made before validation and is to be revisited in the create-app journey.

## Languages and Frameworks

### Backend (provisional, ADR-0004)
- **Language**: Java 25 (LTS)
- **Framework**: Spring Boot 4.2, Spring Modulith 2.2
- **Testing**: ArchUnit and Modulith boundary verification at test time
- **Eventing**: Transactional Outbox

### Frontend (provisional, ADR-0004)
- **Language**: TypeScript
- **Framework**: React 19
- **Build**: Vite
- **Data fetching**: TanStack Query
- **Maps**: Leaflet or MapLibre GL

### iOS field app (open)
- Undecided: SwiftUI or a cross-platform option. Needs its own ADR (DB-05).

## Database (provisional, ADR-0009)
- **Engine**: PostgreSQL 18 with TimescaleDB 2.32+
- **Layout**: schema per module
- **Migrations**: Flyway
- **Open**: multi-tenancy strategy (DB-07) conflicts with schema-per-module

## Messaging (provisional, ADR-0007)
- Protocol-agnostic ingestion through pluggable stateless adapters, then NATS JetStream as the backbone.

## Contracts (provisional, ADR-0008)
- CloudEvents v1.0 in binary mode
- Protocol Buffers, with `buf lint` and `buf breaking` in CI

## Infrastructure (provisional, ADR-0003, 0005, 0006)
- **Infrastructure as code**: OpenTofu
- **Orchestration**: Kustomize or Helm; GitOps controller in a separate infrastructure repository. Open: DB-12, DB-14.
- **Hosting**: Oracle Cloud Always Free ARM64 hub, with ephemeral Hetzner x86_64 nodes
- **CI and registry**: GitHub, GitHub Actions, images to GHCR

## Tooling
- **Editor and line endings**: `.editorconfig` and `.gitattributes` (LF everywhere)
- **Lint, format, test runners**: not yet configured. The Commands table in `AGENTS.md` is `_TBD_` until a stack is scaffolded.

## Version Management
Versions above are recorded intent from ADRs, not verified against manifests. Update this document when the stack is scaffolded.

---
*Auto-detected: none (no code or manifests). Recorded from docs/adr/0002 to 0009.*
