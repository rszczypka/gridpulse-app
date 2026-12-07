# Create an App Plan

## Context

Started 2026-12-07. Inputs: the team's pre-existing decision log (ADR-001…008, imported as `docs/adr/0002`–`0009`).

Intake answers:

- **Idea:** protocol-agnostic field-operations platform; v1 = **power distribution** outage & fault
  management + asset health.
- **Purpose:** showcase first. Prove business-value building, deep domain knowledge and advanced engineering
  to a mixed audience (hiring managers, consulting clients, potential partners/investors). Product thinking leads.
- **Evidence:** hunch. Validation experiment (EXP-001) skipped by owner decision; risks S1–S3 accepted
  (see `EXPERIMENTS.md`).
- **Access to people:** the team has contacts in the target sector.
- **Control/actuation:** not in v1 (monitoring + operator/crew workflow only).
- **Native iOS:** **yes** — field-crew app (Phase 8 applies).
- **Team:** owner only. 
- **Expected load:** simulated field only; size it in Phase 7.

## Phase Status

| Phase | Skill | Status | Artifact | Date |
|---|---|---|---|---|
| 1 | lean-startup | skipped: owner accepts risks S1–S3; showcase framing and MVP recorded | PRODUCT.md, EXPERIMENTS.md | 2026-12-07 |
| 2 | design-sprint | pending — next: map control-room + crew flow for the demo scenario, ground domain terms | DESIGN.md, EXPERIMENTS.md | |
| 3 | clean-architecture | pending — re-examine provisional ADRs 0002–0009 deliberately (S2) | ARCHITECTURE.md | |
| 4 | domain-driven-design | pending — Incident, Alarm, Feeder, Asset, Crew language | ARCHITECTURE.md | |
| 5 | clean-code | pending | TESTING.md | |
| 6 | pragmatic-programmer | pending — tracer bullet: one alarm → incident → console | TESTING.md, TECH-DEBT.md | |
| 7 | system-design | pending — size simulated load; justify or cut k8s/NATS for v1 | ARCHITECTURE.md | |
| 8 | ios-hig-design | pending (iOS crew app confirmed) | DESIGN.md | |
| 9 | 37signals-way | pending — fixed appetite to contain S2 | PRODUCT.md, STRATEGY.md | |
| 10 | software-design-philosophy | pending | TECH-DEBT.md, ARCHITECTURE.md | |

Statuses: pending · in-progress · awaiting-evidence · done · deferred: <reason> · skipped: <reason>

## Key Decisions

| Date | Phase | Decision | Rationale |
|---|---|---|---|
| 2026-12-07 | Intake | GridPulse is a showcase first, product thinking leads | Owner's goal: demonstrate business value, domain depth and engineering to a mixed audience |
| 2026-12-07 | 1 | Beachhead domain: power distribution | Team's sector focus; growing sector |
| 2026-12-07 | 1 | v1 use case: outage & fault management + asset health | Closest fit for a first version; LV visibility and DER kept as v2 candidates |
| 2026-12-07 | 1 | No actuation in v1 | Fault management works read-only; control needs a separate safety design (open area 2 in the decision log) |
| 2026-12-07 | 1 | EXP-001 skipped; risks S1–S3 accepted | Owner decision; cheap checks kept in the experiment backlog |
| 2026-12-07 | 1 | Pre-existing ADR-001…008 imported as **Accepted — provisional** | Made before validation; to be revisited deliberately in Phases 3 and 7 |

## Decision Backlog

Pending proposals (decision log §2) and open design areas (decision log §3), each assigned to the phase that
decides it. **Every phase starts by pulling its rows from this table**; a decided row moves to Key Decisions
(and an ADR when expensive to reverse). Rule: lock only what is expensive to reverse; decide the rest at the
last responsible moment.

| ID | Item | Source | Phase | Reversal cost | Stance going in | Status |
|---|---|---|---|---|---|---|
| DB-01 | Ingress, DNS & public exposure | §3.5 | 2 (revisit 7) | Medium | For a showcase, how the audience reaches the demo is a product question; private-only Tailscale defeats the purpose | open |
| DB-02 | First two protocol adapters | §2 | 3 (input from 2) | Medium | Power-distribution domain favours IEC 60870-5-104 over generic Modbus; likely MQTT + IEC 104 | open |
| DB-03 | Identity interface (Keycloak / SPIFFE / OPA) | §2 | 3 (interface), 7 (product) | Interface high, product low | Lock now only "core depends on standard OIDC, not a vendor"; pick product against the RAM budget | open |
| DB-04 | Observability interface (OTel + OpenObserve vs LGTM) | §2 | 3 (interface), 7 (backend) | Interface high, backend low | Lock OpenTelemetry as the interface; choose backend later | open |
| DB-05 | iOS field-app stack (native SwiftUI vs cross-platform) | gap | 3 (ADR), 8 (detail) | High | Needs its own ADR | open |
| DB-06 | Domain model, bounded contexts, modules + ADR-0008 deferred hints (dual timestamps, quality flag, units) | §3.1 | 4 | High | Main subject of Phase 4; addresses risk S1 | open |
| DB-07 | Multi-tenancy & B2B isolation | §3.4 | 4 (concept), 7 (data) | **High** | **Conflicts with ADR-0009 schema-per-module** (schema-per-tenant multiplies schemas); Row-Level Security likely; decide before the first migration | open |
| DB-08 | Bi-directional command safety (TTL, four-eyes, interlocks) | §3.2 | deferred (v1 has no actuation); 4 keeps contract room | High (later) | Phase 4 only ensures `expires_at` + idempotency key fit the contracts; full design + ADR when DER/actuation enters the roadmap | deferred: no actuation in v1 |
| DB-09 | Secrets management in GitOps (Sealed Secrets / SOPS+age / ESO+OCI Vault) | §3.3 | 6 | Low–medium | Decide before the tracer bullet's first deploy | open |
| DB-10 | IaC tool (OpenTofu vs Terraform) | §2 | 6 | Low | Confirm OpenTofu (licence aligned with Apache-2.0) | open |
| DB-11 | Remote dev inner loop (Tailscale + mirrord vs Tailscale K8s Operator) | §2 | 6 | Low | Pick when the tracer bullet needs it | open |
| DB-12 | Container orchestration (k3s vs Talos) | §2 | 7 | Medium | First question: does a solo-built v1 need Kubernetes at all, or is Compose on OCI enough to demo? | open |
| DB-13 | Service mesh & networking (Cilium vs Istio Ambient) | §2 | 7 | Medium | Likely "not yet" for v1 | open |
| DB-14 | GitOps controller (ArgoCD vs Flux) | §2 | 7 (appetite in 9) | Low | Pick what demos best; ArgoCD's UI is audience-friendly | open |
| DB-15 | Backup, retention & disaster recovery | §3.6 | 7 (+ optional `release-it` phase) | Medium | Retention falls out of the Phase 7 load estimate; RTO/RPO drills via optional release-it phase | open |

## Next Actions

- [ ] Enter Phase 2 (design-sprint): map the demo scenario's control-room and crew flow (owner + Claude, next session)
- [ ] Decide whether to run the demo-storyboard review (EXPERIMENTS.md backlog) before Phase 3 (owner)
- [ ] Revisit on the provisional status of ADR 0002–0009 (owner)
