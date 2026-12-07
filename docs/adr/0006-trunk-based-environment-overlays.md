# 0006. Trunk-based three-environment overlays with standby gating

- **Status:** Accepted — provisional (made before validation; revisit in create-app Phase 3)
- **Date:** 2026-12-07
- **Origin:** team decision log, ADR-005

## Context

The team wants to demonstrate dev → staging → prod promotion discipline without paying the RAM cost of three
live environments on a 12 GB node, and without letting unused manifests rot.

## Decision

Keep all three overlays (`dev`, `staging`, `prod-cell-01`) in the infra repo on a single `main` branch from
day 1, gated with a Git Files Generator `.active.yaml` / `.standby.yaml` pattern:

- **dev** (`dev.active.yaml`) — deployed in namespace `cc-dev` on OCI.
- **staging**, **prod-cell-01** (`*.standby.yaml`) — complete manifests with zero cluster footprint, verified
  on every PR by CI (`kustomize build` + `kubeconform` + policy-as-code).

## Alternatives considered

- **Environment-per-branch GitOps** — merge-conflict anti-pattern.
- **All three environments live on day 1** — unnecessary RAM pressure.
- **Add staging/prod manifests later** — rework risk.

## Consequences

- Keeps ~7.8 GB of the 12 GB node free for security and observability tooling.
- Standby overlays are only as trustworthy as the CI checks run against them.
