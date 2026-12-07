# 0003. GitHub with a two-repository GitOps strategy

- **Status:** Accepted — provisional (made before validation; revisit in create-app Phase 3)
- **Date:** 2026-12-07
- **Origin:** team decision log, ADR-002

## Context

CI should never hold cluster credentials, and source control must live outside the target cluster to avoid
circular recovery dependencies. Budget is near zero.

## Decision

Host on **GitHub**, using two strictly separated repositories:

1. **app repo** — backend + frontend source, unit and architecture-boundary tests, Dockerfiles, and CI that
   pushes multi-arch (`linux/amd64`, `linux/arm64`) images to GHCR. (This repository, `gridpulse-app`.)
2. **infra repo** — declarative IaC (OpenTofu) and Kubernetes manifests (Kustomize/Helm) watched by the
   GitOps controller.

## Alternatives considered

- **GitLab.com** — smaller free CI-minute allowance.
- **Self-hosted GitLab CE** — too RAM-heavy.
- **Self-hosted Forgejo** — deferred to an optional air-gapped simulation phase.

## Consequences

- Free CI minutes, GHCR and CodeQL; CI and CD decoupled.
- Changes that span app and infra need two coordinated PRs.
