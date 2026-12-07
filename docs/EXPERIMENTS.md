# Experiments

## Experiment Cards

### EXP-001 — Showcase lands with the target audience (SKIPPED)

- Hypothesis: We believe the target audience (hiring managers, consulting clients, partners in grid tech)
  will read GridPulse as solving a real distribution-grid problem — not as a generic IoT dashboard on an
  impressive stack — if shown a one-page pitch and a 3-minute demo storyboard.
- Type: smoke test (pitch + storyboard review)
- Primary metric & threshold (proposed, pre-committed): of 5 audience members, count actions — intro offered,
  deeper walkthrough requested, realistic dataset shared, forwarded to someone. ≥3/5 → build; 2 → reshape use
  case; ≤1 → pick another problem.
- Guardrail metric: —
- Decision rule (pivot / persevere / iterate): as above.
- Result & verdict: **Skipped by owner decision, 2026-12-07.** The following risks are **accepted, not
  validated**:
  - **S1 — domain-credibility risk:** the showcase reads as technology-first rather than domain/business-first.
  - **S2 — delivery risk:** the large provisional infrastructure stack (k8s, Cilium, ArgoCD, SPIRE, Keycloak,
    OTel, NATS) delays the first demo-able slice; an unfinished showcase proves nothing.
  - **S3 — sector-growth risk:** the chosen use case is not where the sector is growing.
  Mitigations: S1 → Phase 2 grounds the domain flow and language; S2 → Phases 7 and 9 size the system and fix
  an appetite. The backlog items below remain available as cheap checks at any time.

## Experiment Backlog

| Idea | ICE (impact/confidence/ease) | Status |
|---|---|---|
| Demo-storyboard review with 5 audience members (EXP-001 rule) | 9 / 5 / 8 | backlog — run before the build gets expensive |
| A DSO contact reviews the incident model and glossary (alarm, incident, feeder, SAIDI) for domain correctness | 8 / 6 / 8 | backlog — natural fit at end of Phase 4 |
