# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot, etc.) and humans working in this repo.
Keep this file short, current and true. If something here is wrong, fix it in the same change.

## Project

GridPulse is a **protocol-agnostic Field Operations Platform** for distributed water, power and rail grids.

Status: **pre-code**. A stack is recorded in ADRs 0002–0009 but is **provisional** until it is revisited in the
create-app journey ([`docs/CREATE-APP-PLAN.md`](docs/CREATE-APP-PLAN.md)). v1 scope (power distribution:
outage & fault management + asset health, no actuation) is in [`docs/PRODUCT.md`](docs/PRODUCT.md). Record
every decision that is expensive to reverse as an ADR in [`docs/adr/`](docs/adr/) before writing code that
depends on it.

### Guiding principles

- **Protocol-agnostic core.** Domain logic must not depend on any specific field protocol or vendor.
  Protocol/vendor specifics live behind adapters at the edge.
- **Multi-domain.** Water, power and rail share one core model; domain-specific behaviour is an extension,
  not a fork.
- **Field-first.** Assume unreliable connectivity and constrained devices on the field side.
- **Safety and auditability.** Operational actions on real infrastructure must be traceable. Never weaken
  audit logging, authZ checks or input validation to make something "work".

## Commands

> TODO: fill in once a stack is chosen. Agents rely on these to verify their work — keep them exact and
> runnable from the repo root.

| Task        | Command |
|-------------|---------|
| Install     | _TBD_   |
| Build       | _TBD_   |
| Test (all)  | _TBD_   |
| Test (one)  | _TBD_   |
| Lint        | _TBD_   |
| Format      | _TBD_   |
| Type-check  | _TBD_   |
| Run locally | _TBD_   |

## Repository layout

```
AGENTS.md            # this file (canonical agent instructions)
CLAUDE.md            # Claude Code entry point; imports AGENTS.md
.claude/settings.json# shared Claude Code permissions (personal overrides: .claude/settings.local.json, gitignored)
docs/
  CREATE-APP-PLAN.md # create-app journey tracker (phase status, key decisions, next actions)
  PRODUCT.md         # vision, MVP definition, outcome roadmap
  EXPERIMENTS.md     # validation experiments and accepted risks
  adr/               # Architecture Decision Records (NNNN-title.md)
.github/             # PR and issue templates
```

Update this section when you add top-level directories.

## How to work here

1. **Understand first.** Read the relevant code, ADRs and issue before changing anything.
2. **Small, focused changes.** One concern per branch/PR. Don't mix refactors with behaviour changes.
3. **Verify.** Run the build, tests, lint and type-check (see Commands) before saying a change is done.
   If you could not run something, say so explicitly.
4. **Tests with behaviour.** New behaviour ships with tests; bug fixes start with a failing test.
5. **Decisions → ADRs.** New dependencies, frameworks, data stores, protocols, or cross-cutting patterns
   need an ADR (copy [`docs/adr/0000-template.md`](docs/adr/0000-template.md)).
6. **Docs stay in sync.** If you change commands, layout or conventions, update this file.

## Conventions

- **Branches:** `feat/<short-desc>`, `fix/<short-desc>`, `chore/<short-desc>`, `docs/<short-desc>`.
  Never commit directly to `main`.
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) — `feat:`, `fix:`, `chore:`,
  `docs:`, `refactor:`, `test:`, `ci:`. Imperative mood, subject ≤ 72 chars.
- **PRs:** fill in the PR template; link the issue; keep PRs reviewable (< ~400 changed lines where possible).
- **Line endings:** LF everywhere (enforced by `.gitattributes`; the main dev machine is Windows).
- **Formatting:** follow `.editorconfig` until a stack formatter is configured.

## Boundaries

- **Never** commit secrets, credentials, real device addresses, or customer/grid data. Use `.env` (gitignored)
  and provide `.env.example` with dummy values.
- **Never** force-push to `main`, rewrite published history, or skip hooks (`--no-verify`).
- **Ask before:** adding a dependency, changing public APIs or data schemas, deleting files you didn't create,
  or anything touching auth, audit logging or production configuration.
- Licensed under Apache-2.0; only add dependencies with compatible licenses.
