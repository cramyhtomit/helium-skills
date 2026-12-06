# helium-skills

A workflow for working on a codebase with Codex or Claude Code. Issues and features are
tracked as Markdown files in the project repository.

## The idea

Filing work and doing work are separate runs.

```
ready-steady-begin  → project instructions, glossary, and trackers
add-issue           → issue file → fix-issues
add-feature         → plan file → review-revise-feature → approve → implement-features
review-branch       → merge by hand → deploy
```

The producer interviews you while the problem is fresh and writes a file concrete enough to
be executed cold. The consumer picks it up later with a clean context. The file in between is
the handoff — which is why the producers refuse to start work, and the consumers refuse to
pick an item without asking you.

Each tracker file carries its own "Instructions for agents" section. That's deliberate: the
instructions live *in the repo being worked*, so they travel with it and apply even to an
agent that never loaded any of these skills.

## Skills

Select the skill with `$` in Codex or use the plugin slash command in Claude Code.

| Codex skill | Claude Code command | Does |
|---|---|---|
| `$ready-steady-begin` | `/he:ready-steady-begin` | Sets up project instructions, a glossary, and trackers. Run once per project. |
| `$add-issue` | `/he:add-issue` | Verifies and files a bug report. |
| `$fix-issues` | `/he:fix-issues` | Fixes the issue you select and updates the tracker. |
| `$add-feature` | `/he:add-feature` | Challenges your idea one decision at a time and files the plan after you confirm the recap. |
| `$review-revise-feature` | `/he:review-revise-feature` | Works through inline comments and returns the revised plan for approval. |
| `$implement-features` | `/he:implement-features` | Builds the selected plan once comments are resolved and you approve it. |
| `$review-branch` | `/he:review-branch` | Reviews the branch against the work item and gives a merge-or-block verdict. |
| `$deploy` | `/he:deploy` | Records and runs the project's deploy and rollback recipe. |

To comment on a plan, add a line such as `** Can we reuse the existing export?`
under the relevant text. Run `review-revise-feature` with the feature number after each
round of comments. When you're happy with it, invoke `implement-features` and say
“I approve the latest plan for feature 002. Build it.”

**Agent-invoked** — fires on its own:

| Skill | Fires when |
|---|---|
| `tracker-conventions` | Working in any repo containing the trackers. Enforces branch-first, no-co-author, and file-it-before-doing-it even when you didn't type a command. |
| `project-language` | A domain term is being defined, or a vague word is doing too many jobs. Keeps `project-language.md` sharp. |
| `db-migration-guard` | An Alembic revision is being written, edited, or run, or a model column changes. Blocks editing applied revisions, unread autogenerate output, fake downgrades, and one-shot destructive changes. |
| `api-contract-guard` | A FastAPI route, request/response model, status code, or auth requirement changes. Finds the web and mobile callers first, and holds the line that a shipped mobile app cannot be force-updated. |

## Install

### Codex

```bash
codex plugin marketplace add cramyhtomit/helium-skills
codex plugin add he@helium-skills
```

Open Codex in the project you want to work on. Type `$` and select the Helium skill.

### Claude Code

```
/plugin marketplace add cramyhtomit/helium-skills
/plugin install he@helium-skills
```

Run `ready-steady-begin` in a project that needs Helium's trackers.

**Testing a local checkout?** Run `codex plugin marketplace add /path/to/helium-skills`
and install `he@helium-skills`, or launch Claude Code with
`claude --plugin-dir /path/to/helium-skills`.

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
.codex-plugin/plugin.json          # Codex manifest
.agents/plugins/marketplace.json  # Codex marketplace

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
├── review-revise-feature/SKILL.md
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
