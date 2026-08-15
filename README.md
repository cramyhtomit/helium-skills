# helium-skills

A workflow for working a codebase with Claude Code — whether it's a brand-new project or a
handwritten one being adopted. Issues and features are tracked **in the repo itself**, as
markdown files, with no external tracker.

Installed as a plugin named `he`, so every command below is typed as `/he:add-issue`,
`/he:fix-issues`, and so on.

## The idea

Filing work and doing work are separate runs.

```
/he:ready-steady-begin  ← once per repo: CLAUDE.md, project-language.md, issues/, features/

  /he:add-issue    ─────►  issues/<NNN>_<slug>.md    ─────►  /he:fix-issues
  /he:add-feature  ─────►  features/<NNN>_<slug>.md  ─────►  /he:implement-features
     (producer)                (the record)                     (consumer)

                          /he:review-branch  ──►  merge by hand  ──►  /he:deploy
```

The producer interviews you while the problem is fresh and writes a file concrete enough to
be executed cold. The consumer picks it up later with a clean context. The file in between is
the handoff — which is why the producers refuse to start work, and the consumers refuse to
pick an item without asking you.

Each tracker file carries its own "Instructions for agents" section. That's deliberate: the
instructions live *in the repo being worked*, so they travel with it and apply even to an
agent that never loaded any of these skills.

## Skills

**User-invoked** — type the slash command:

| Command | Does |
|---|---|
| `/he:ready-steady-begin` | Bootstraps a repo: scans it, settles the stack, writes `CLAUDE.md` via `/init`, seeds `project-language.md`, creates `issues/` and `features/` with trackers. On an existing codebase, also audits it and offers to file what it finds. Run once. |
| `/he:add-issue` | Interviews you about a bug, verifies it against the code, files it. Does not fix it. |
| `/he:fix-issues` | Shows open issues, you pick one, it fixes and closes it out. |
| `/he:add-feature` | Interviews you about a feature, branches, files the plan. Does not build it. |
| `/he:implement-features` | Shows planned features, you pick one, it builds and closes it out. |
| `/he:review-branch` | Reviews a branch against the item it claims to close, checks the conventions held, and gives a merge-or-block verdict. Never merges. |
| `/he:deploy` | Records a project's deploy recipe in `deploy.md` the first time, then runs it: release, health check, roll back if the check fails, log the result. |

**Agent-invoked** — fires on its own:

| Skill | Fires when |
|---|---|
| `tracker-conventions` | Working in any repo containing the trackers. Enforces branch-first, no-co-author, and file-it-before-doing-it even when you didn't type a command. |
| `project-language` | A domain term is being defined, or a vague word is doing too many jobs. Keeps `project-language.md` sharp. |
| `db-migration-guard` | An Alembic revision is being written, edited, or run, or a model column changes. Blocks editing applied revisions, unread autogenerate output, fake downgrades, and one-shot destructive changes. |
| `api-contract-guard` | A FastAPI route, request/response model, status code, or auth requirement changes. Finds the web and mobile callers first, and holds the line that a shipped mobile app cannot be force-updated. |

## Install

```
/plugin marketplace add cramyhtomit/helium-skills
/plugin install he@helium-skills
```

Then run `/he:ready-steady-begin` in a repo you want to work this way.

**Developing on it instead?** Symlink the skills so edits take effect immediately, in every
project:

```bash
mkdir -p ~/.claude/skills
for s in skills/*/; do ln -sfn "$PWD/$s" ~/.claude/skills/; done
```

To remove one: `rm ~/.claude/skills/<name>`. Note that a symlinked skill is live everywhere the
moment you save it, half-finished included.

## Conventions these skills enforce

- **Branch before every change.** Never commit to `main`; never merge (merges are manual,
  after review).
- **No `Co-Authored-By` trailer** on commits. Deliberate, and it overrides the default.
- **Filenames are permanent.** An item is `<NNN>_<slug>.md` from the moment it's filed and is
  never renamed. Status and dates live in the tracker table, so a file merged back from a
  worktree can't return as a second copy of itself under a different name.
- **The tracker is the single source of truth** for status and dates. Item files carry no
  status field — a copy is a second truth that drifts.
- **Real dates, from `date`.** Filed and resolved moments, both in `Month D, YYYY - HH:MM`.
- **Never pick the work yourself.** The user chooses which item to work.
- **TDD.** Every issue and feature file carries a red-green section, written at filing time.

## Layout

```
.claude-plugin/
├── plugin.json           # the plugin: name "he", source is the repo root
└── marketplace.json      # the marketplace: name "helium-skills"

skills/
├── ready-steady-begin/
│   ├── SKILL.md
│   └── references/
│       ├── issue-tracker-template.md      # copied into target repos verbatim
│       ├── features-tracker-template.md   # copied into target repos verbatim
│       ├── file-formats.md                # naming, numbering, file structure
│       ├── claude-md-guide.md             # house style: index-not-docs, hard rules
│       ├── codebase-audit.md              # what qualifies as a real defect
│       └── heliumstack.md                 # the default stack, offered not assumed
├── deploy/
│   ├── SKILL.md
│   └── references/deploy-recipe-template.md   # the shape of a project's deploy.md
├── review-branch/SKILL.md
├── add-issue/SKILL.md
├── add-feature/SKILL.md
├── fix-issues/SKILL.md
├── implement-features/SKILL.md
├── tracker-conventions/SKILL.md
├── project-language/SKILL.md
├── db-migration-guard/SKILL.md
└── api-contract-guard/SKILL.md

issues/  features/  project-language.md    # this repo's own tracked work
```

There is no skill list in `plugin.json` — skills are discovered from `skills/*/SKILL.md`, so
adding one is adding a directory. Check both manifests and every skill before pushing:

```bash
claude plugin validate .          # manifests
claude plugin validate ./skills   # every SKILL.md
```
