<!-- Maintained by maister — edit the source documents, not this file. -->
# Documentation Index

A map of this project's documentation: one entry per file, saying what it is for and when to open it. Open the files themselves; an entry never holds their content.

## Project documentation

### System Architecture (`project/architecture.md`)
How the planned system is structured: modules, ingestion, storage, operator surfaces and contracts. Open when a change touches module boundaries, data flow or deployment shape.

### Development Roadmap (`project/roadmap.md`)
Planned phases, outcome candidates and the open decisions blocking progress. Open when planning work or checking what belongs in v1.

### Technology Stack (`project/tech-stack.md`)
Recorded technology choices, marked provisional where an ADR backs them. Open when choosing a language, framework, database, messaging or infrastructure tool.

### Project Vision (`project/vision.md`)
Why GridPulse exists, its target users, v1 features and exclusions. Open when judging whether a feature or change fits the product.

## Standards: backend

### Backend Architecture (`standards/backend/architecture.md`)
How backend modules are bounded, how messages and events flow between them, and the stack they run on. Read in full before: module boundaries, messaging and broker use, event delivery and idempotency, stream naming, transactional outbox, message contracts, Java and Spring stack.

## Standards: data

### Data Engine (`standards/data/engine.md`)
Which database engine holds the data and how its features are licensed. Read in full before: choosing a data store, PostgreSQL and TimescaleDB schemas, telemetry hypertables, compression, continuous aggregates.

### Database Queries (`standards/data/queries.md`)
How database queries are written so they stay fast and correct. Read in full before: SQL and ORM queries, N+1 risks, indexes for new filters, transactions, query timeouts.

### Schema and Migrations (`standards/data/schema.md`)
How database schemas and migrations change safely. Read in full before: writing or editing a migration, rollback, expand-then-contract changes, index builds, constraints, column types, delete behaviour.

## Standards: frontend

### Accessibility (`standards/frontend/accessibility.md`)
How user interfaces stay usable with a keyboard, screen reader and varied screens. Read in full before: markup and ARIA, heading structure, focus handling, colour contrast, accessible names, announcing changes, responsive layout, images, text scaling, target size.

### Components and Styling (`standards/frontend/components.md`)
How UI components hold state and take their styling. Read in full before: component state, derived values, design tokens, styling conventions.

### Frontend Stack (`standards/frontend/stack.md`)
Which libraries and tools build the user interface and map views. Read in full before: starting a frontend, data fetching, geospatial map views, build tooling.

## Standards: global

### Claude Code Setup (`standards/global/claude-code-setup.md`)
How Claude Code permissions are shared and personalised for the repository. Read in full before: changing .claude settings, permission rules, denied commands, personal overrides.

### Coding Style (`standards/global/coding-style.md`)
How code is written and reused across the project. Read in full before: writing new code, reusing existing helpers, backward compatibility, comments.

### Development Conventions (`standards/global/conventions.md`)
How changes are made to the repository and its docs. Read in full before: updating docs with a change, handling secrets, adding a dependency, generated files.

### Error Handling (`standards/global/error-handling.md`)
How errors are reported, caught, retried and cleaned up. Read in full before: user-facing error messages, catch blocks, retry logic, releasing resources.

### Formatting and Line Endings (`standards/global/formatting-and-line-endings.md`)
How files are formatted and which line endings each file type uses. Read in full before: creating files, editor settings, formatting, line endings for scripts.

### Git Workflow (`standards/global/git-workflow.md`)
How branches, commits and pull requests are made, and what history must not change. Read in full before: creating a branch, writing a commit message, force-pushing, skipping hooks, PR scope, filling in the PR template.

### Minimal Implementation (`standards/global/minimal-implementation.md`)
How to keep a change to what the task needs. Read in full before: starting an implementation, scoping a change, removing leftovers.

### Project Governance (`standards/global/project-governance.md`)
How secrets, risky changes, dependencies, decisions and the domain model are governed. Read in full before: committing config or secrets, adding a dependency, changing APIs or schemas, recording an ADR, protocol or vendor code, updating AGENTS.md.

### Validation (`standards/global/validation.md`)
How input is validated and protected from injection. Read in full before: handling external input, writing to data stores or output, enforcing rules on the server.

## Standards: infra

### Infrastructure (`standards/infra/infrastructure.md`)
How infrastructure is declared, built and deployed across environments. Read in full before: OpenTofu changes, container image builds, GitOps repositories, environment overlays, cluster credentials in CI.

## Standards: testing

### Test Writing (`standards/testing/test-writing.md`)
How tests are written to check behaviour reliably. Read in full before: writing or changing tests, choosing what to test, handling failing tests.

### Verification (`standards/testing/verification.md`)
How a change is verified and reported as done, and when tests are required. Read in full before: reporting a change complete, writing new behaviour, fixing a bug.
