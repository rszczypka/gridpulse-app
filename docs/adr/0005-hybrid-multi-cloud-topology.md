# 0005. Hybrid multi-cloud topology (OCI Always Free + Hetzner hourly)

- **Status:** Accepted — provisional (made before validation; revisit in create-app Phase 7)
- **Date:** 2026-12-07
- **Origin:** team decision log, ADR-004

## Context

The team wants real multi-cloud, multi-architecture and "cattle, not pets" practice on a near-zero budget,
without heavy local laptop clusters and without breaking provider terms of service.

## Decision

- **Permanent hub / cell 01:** Oracle Cloud Always Free tier (Ampere ARM64, 2 OCPU, 12 GB RAM, 200 GB block
  storage), $0/month.
- **Ephemeral dev / cell 02:** Hetzner Cloud hourly x86_64 node (CX33 8 GB or CX43 16 GB), created with
  `tofu apply` and removed with `tofu destroy` (~€2–4/month actual use).

## Alternatives considered

- **Local k3d cluster** — too heavy for the laptop.
- **Two OCI free-tier accounts** — violates Oracle ToS; high ban risk.
- **OVH fixed VPS** — no hourly create/destroy workflow.

## Consequences

- 12 GB RAM on the hub is the binding constraint for everything else (see ADR-0006 RAM budget).
- Free-tier cloud hosting suits a showcase; a real DSO would require on-prem or sovereign hosting and
  IEC 62443 / NIS2 controls — out of scope for v1.
