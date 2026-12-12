## Claude Code Setup

### Destructive Git Commands Denied for Claude Code
Shared permissions deny force push, pushes to main and git reset --hard, and reading .env files, secrets folders, keys and certificates. Keep these rules.
Source: .claude/settings.json.

### Shared Permissions, Gitignored Personal Overrides
Shared permissions live in .claude/settings.json. Personal overrides go in .claude/settings.local.json, which is gitignored.
Source: CLAUDE.md; .gitignore.
