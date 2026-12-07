# Product

## Vision

GridPulse turns the alarm floods coming from heterogeneous, multi-vendor field devices in a **power
distribution grid** into prioritised incidents with asset context — so control rooms locate faults faster,
field crews are dispatched to the right place, and asset-health trends flag failing transformers before they
trip. Success is framed in the regulator's language: **SAIDI / SAIFI** (average outage minutes and
interruptions per customer).

GridPulse is primarily a **showcase**: it must prove to a mixed audience (hiring managers, consulting
clients, potential partners/investors in grid tech) three things at once —

1. the ability to frame and build real **business value**,
2. **deep domain knowledge** of distribution-grid operations,
3. **advanced, enterprise-grade engineering**.

The long-term model stays multi-domain (water, power, rail — see `AGENTS.md`), but v1 is power distribution
only.

## MVP Definition

**Type:** demo-driven single-scenario MVP (simulated field, real software).

**The demo (≈3 minutes, end to end):**

> A cable fault on MV feeder F12 → 14 alarms arrive from 3 vendors' devices over 2 protocols → GridPulse
> correlates them into **1 incident** with an estimate of affected customers → the operator dispatches a crew
> → the crew receives and works the job in the **iOS field app** → restoration is recorded → the console shows
> the incident's SAIDI impact.

**In scope (v1):**

- Simulated field devices behind **2 protocol adapters** (which two: decided in Phase 3, see ADR-0007).
- Alarm → incident correlation (by feeder topology and time window).
- Incident lifecycle: open → acknowledged → crew dispatched → restored → closed.
- Asset registry: primary/secondary substations, feeders, transformers; basic **asset health** indicators
  (transformer loading and temperature trends, threshold breaches).
- Web operator console with map (React).
- Native iOS field-crew app.
- Audit trail of every operator and crew action.

**Deliberately excluded from v1:**

- Southbound control / actuation (remote switching, FLISR). Monitoring and operator workflow only.
- Real grid, device-address or customer data — simulated only (`AGENTS.md` boundary).
- Multi-tenancy beyond one demo tenant.
- ML-based failure prediction (rule/threshold-based health only).
- LV grid visibility and DER/flexibility orchestration (v2 candidates, see Outcome Roadmap).
- Live staging/prod environments (manifests only, per ADR-0006).

## Outcome Roadmap

| Outcome / problem | Job served | Priority | Status |
|---|---|---|---|
| Fault → incident → crew → restoration demo scenario | Control room restores supply faster (SAIDI) | P1 | planned (v1) |
| Transformer health trends and threshold alerts | Asset manager avoids unplanned failures | P1 | planned (v1) |
| LV grid visibility (transformer/feeder overload from EVs, heat pumps, PV) | DSO sees congestion below the secondary substation | P2 | candidate (v2) |
| DER / flexibility orchestration (curtail/dispatch PV, batteries, EV chargers) | DSO manages congestion without new copper — introduces actuation | P3 | candidate (v2+) |

## Opportunity Solution Tree Notes

## Hook Model

## Activation & Retention Plan

| Friction / moment | Fix | Owner | Status |
|---|---|---|---|

## Discovery Cadence
