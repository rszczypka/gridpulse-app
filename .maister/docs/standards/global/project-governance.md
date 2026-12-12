## Project Governance

### Secrets Stay Out of Git
Env files, keys and secrets folders are gitignored; only .env.example, with dummy values, is versioned. Never commit credentials, real device addresses or customer or grid data.
Source: .gitignore; AGENTS.md.

### Safety and Auditability Are Not Weakened
Operational actions on real infrastructure are traceable. Never weaken audit logging, authorization checks or input validation to make something work.
Source: AGENTS.md.

### Ask Before Risky Changes
Ask before adding a dependency, changing public APIs or data schemas, deleting files the agent did not create, or touching auth, audit logging or production configuration.
Source: AGENTS.md.

### Dependencies Must Have Compatible Licences
Add only dependencies whose licence is compatible with Apache-2.0.
Source: AGENTS.md.

### Record Hard-to-Reverse Decisions as ADRs First
New dependencies, frameworks, data stores, protocols and cross-cutting patterns get an ADR in docs/adr/ (copy 0000-template.md) before code depends on them.
Source: AGENTS.md; docs/adr/0001-record-architecture-decisions.md.

### ADR Numbering, Format and Supersession
ADRs are named NNNN-title.md and numbered sequentially. They have status, date, context, decision, alternatives considered and consequences sections. Superseded ADRs are kept and linked, not deleted.
Source: docs/adr/0000-template.md; docs/adr/0001-record-architecture-decisions.md.

### Keep AGENTS.md Current
When commands, layout or conventions change, update AGENTS.md in the same change, and add new top-level directories to its layout section.
Source: AGENTS.md.

### Protocol-Agnostic Core and Multi-Domain Model
Domain logic does not depend on any field protocol or vendor; protocol and vendor specifics live behind adapters at the edge. Water, power and rail share one core model; domain behaviour is an extension, not a fork.
Source: AGENTS.md.
