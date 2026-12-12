# Project Vision

## Pitch
GridPulse is a protocol-agnostic field operations platform for distributed power, water and rail grids. Starting with power distribution, it turns alarm floods from multi-vendor field devices into prioritised incidents with asset context, so control rooms locate faults faster, field crews are dispatched to the right place, and asset-health trends flag failing transformers before they trip.

## Problem Statement
Field devices in a power distribution grid come from several vendors and speak several protocols. A single cable fault can produce dozens of separate alarms, which control-room operators must correlate by hand. Restoration is slower than it needs to be, and asset-health data is not used to spot failing equipment early.

## Target Users
- **Control-room operators** who need correlated incidents instead of raw alarms.
- **Field crews** who need dispatch and job information on a mobile device (planned iOS app).
- **Asset managers** who need health trends for transformers and feeders.

## Key Features (v1, planned)
- Simulated field devices behind two protocol adapters.
- Alarm-to-incident correlation by feeder topology and time window.
- Incident lifecycle: open, acknowledged, crew dispatched, restored, closed.
- Asset registry for substations, feeders and transformers, with threshold-based health indicators.
- Web operator console with a map.
- Native iOS field-crew app.
- Audit trail of every operator and crew action.

## Success Criteria
- The v1 demo runs end to end in about three minutes: a cable fault on MV feeder F12 produces 14 alarms from 3 vendors over 2 protocols, which become one incident with an estimate of affected customers, and the console shows its SAIDI impact.
- Success is framed in the regulator's language: SAIDI and SAIFI (average outage minutes and interruptions per customer).

## Differentiators
- Protocol-agnostic core: vendor and protocol specifics sit behind adapters at the edge.
- Multi-domain model: water, power and rail share one core model; v1 covers power distribution only.
- Built as a showcase of business value, domain knowledge of distribution-grid operations, and enterprise-grade engineering.

## Explicit Exclusions (v1)
- Southbound control and actuation (remote switching, FLISR). v1 is monitoring and operator workflow only.
- Real grid, device or customer data. Simulated only.
- Multi-tenancy beyond one demo tenant.
- ML-based failure prediction. v1 uses rules and thresholds.

---
*Source: docs/PRODUCT.md. Stack and protocol choices are provisional (see ADR-0002 to ADR-0009).*
