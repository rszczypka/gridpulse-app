# 0001. Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-07

## Context

GridPulse is starting from an empty repository and will be built largely with AI coding agents alongside
humans. Agents start each session without memory of earlier discussions, so decisions that live only in
chat or in someone's head get re-litigated or silently violated.

## Decision

Record every significant, hard-to-reverse decision (stack, frameworks, data stores, protocol adapter
strategy, deployment model, cross-cutting patterns) as an Architecture Decision Record in `docs/adr/`,
numbered sequentially and based on `0000-template.md`. `AGENTS.md` points agents here.

## Consequences

- Agents and new contributors can recover the "why" behind the codebase.
- Small overhead per decision; superseded ADRs are kept and linked rather than deleted.
- The first follow-up ADR should choose the technology stack and fill in the Commands table in `AGENTS.md`.
