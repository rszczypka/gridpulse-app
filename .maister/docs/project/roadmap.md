# Development Roadmap

This roadmap outlines the planned outcomes for GridPulse. Status reflects the repository as of initialization: no application code exists yet.

## Phase 1: v1 Power Distribution Demo (planned)
**Scope**: the end-to-end demo scenario in `docs/PRODUCT.md`.

- [ ] **Simulated field devices** behind two protocol adapters (which two is open: DB-02 in `docs/CREATE-APP-PLAN.md`)
- [ ] **Alarm-to-incident correlation** by feeder topology and time window
- [ ] **Incident lifecycle**: open, acknowledged, crew dispatched, restored, closed
- [ ] **Asset registry and health**: substations, feeders, transformers; threshold-based health (loading, temperature)
- [ ] **Web operator console** with a map
- [ ] **Native iOS field-crew app** (stack undecided: DB-05)
- [ ] **Audit trail** of every operator and crew action

## Phase 2: Validate the Stack (planned)
Revisit the provisional ADRs (0002 to 0009) in the create-app journey (Phases 3, 4 and 7) before committing to them. A thin working slice tests the recorded stack.

## Outcome Candidates (after v1)
| Outcome | Job served | Priority | Status |
|---|---|---|---|
| LV grid visibility (transformer and feeder overload) | DSO sees congestion below the secondary substation | P2 | candidate (v2) |
| DER and flexibility orchestration | DSO manages congestion; introduces actuation | P3 | candidate (v2+) |

## Open Decisions Blocking Progress
- **DB-07**: multi-tenancy and isolation. Conflicts with schema-per-module (ADR-0009); decide before the first migration.
- **DB-02**: which two protocol adapters come first.
- **DB-05**: iOS field-app stack; needs its own ADR.
- **DB-12**: whether Kubernetes is needed at all for the first demo.

---
*Source: docs/PRODUCT.md and docs/CREATE-APP-PLAN.md. Effort estimates are not set.*
