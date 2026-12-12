## Git Workflow

### Branch Naming and No Direct Commits to main
Work on feat/, fix/, chore/ or docs/ branches with a short description. Never commit directly to main. Example: docs/initial-adrs.
Source: AGENTS.md.

### Conventional Commits
Use Conventional Commit types (feat, fix, chore, docs, refactor, test, ci). Imperative mood, subject 72 characters or fewer. Example: "docs: start create-app journey and import provisional ADRs".
Source: AGENTS.md.

### No Force-Push, No Rewritten History, No Skipped Hooks
Never force-push main, rewrite published history or skip hooks with --no-verify.
Source: AGENTS.md.

### One Concern per PR
One concern per branch or PR. Do not mix refactors with behaviour changes. Keep PRs under about 400 changed lines where possible.
Source: AGENTS.md.

### Fill In the PR Template
Every PR fills in the template (what and why, verification, checklist) and links its issue. The verification section states exactly what was run and what was not.
Source: .github/pull_request_template.md; AGENTS.md.
