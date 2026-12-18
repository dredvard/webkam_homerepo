@AGENTS.md
@.claude/pstack-models.md

## Agent skills

Hand-maintained: the source of truth for the mattpocock/skills setup. Do not run `/setup-matt-pocock-skills` here; it rewrites this section and `docs/agents/`.

### Issue tracker

Issues and specs live in each project's GitHub Issues (`gh` CLI, with `-R <owner>/<repo>` from homerepo). See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.
