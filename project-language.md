# Project Language

This project is a Codex and Claude Code plugin whose skills carry one developer through a software
development life cycle: file the work, plan it, build it test-first, review it, ship it.

## Terms

**Item**
A single piece of tracked work — one issue or one feature. Lives as `<NNN>_<slug>.md`, and the
filename never changes.
_Avoid:_ ticket, task, card

**Tracker**
The markdown table that owns every item's status and dates. There is exactly one per directory
and it is the single source of truth; an item file that disagrees with it is wrong.
_Avoid:_ backlog, board, index

**Producer**
A skill that files an item and then stops — `/he:add-issue`, `/he:add-feature`. A producer never
does the work it just described.

**Consumer**
A skill that takes an already-filed item and does it — `/he:fix-issues`,
`/he:implement-features`. A consumer never picks which item; the user chooses.

**Guard**
A skill that fires on its own from its `description` rather than being typed, and holds rules
rather than running a procedure. `tracker-conventions`, `db-migration-guard`,
`api-contract-guard`.
_Avoid:_ hook, linter, check

**Reference**
A file under a skill's `references/` directory, reached by a link from `SKILL.md` and loaded only
when that path is taken. Where detail goes so it isn't paid for on every turn.
_Avoid:_ doc, appendix

**Bootstrap**
The one-time `/he:ready-steady-begin` run that sets a repository up. Everything after it is
incremental.
_Avoid:_ init, setup, onboarding

**Recipe**
A project's `deploy.md` — its release commands, health check, rollback, and deploy log.
`/he:deploy` follows it rather than improvising.

**HeliumStack**
The named default stack this plugin offers a greenfield project. A suggestion, never an
assumption; whatever the user confirms is what gets recorded.
