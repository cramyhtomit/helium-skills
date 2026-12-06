# CLAUDE.md

Project memory for this repo. **This file is an index, not the documentation.** Each section
is a short summary plus a pointer to where the full explanation lives. Read the summary; open
the linked file only when the work actually touches that area.

## What this repo is

A plugin for Codex and Claude Code with reusable skills that carry one developer through a
normal software development life cycle: file the work, plan it, build it test-first, review it,
ship it. The skills are the product. Nothing here is application code.

The pipeline (producer skills file work, consumer skills do it) is drawn in
[README.md](README.md). Read that before changing any skill.

## User Preference:
Explain things in plain, simple English. Avoid jargon-dense sentences. When you use a
technical term (predicate, idempotent, closure, etc.), define it in a few plain words right
after using it, or just use the plain phrase instead of the term. Assume junior-dev level —
spell things out rather than compressing everything into dense technical sentences.

## Layout

```
skills/<name>/SKILL.md          one skill each; frontmatter name + description
skills/<name>/references/       detail loaded only when that skill needs it
.claude-plugin/                 plugin.json + marketplace.json
issues/ features/               this repo's own tracked work
project-language.md             this repo's glossary
```

[project-language.md](project-language.md) defines this project's own nouns — *item*, *tracker*,
*producer*, *consumer*, *guard*. Read it before arguing about what to call something.

`skills/ready-steady-begin/references/` holds the shared source of truth for the whole
workflow — file naming, timestamps, the two tracker templates, the CLAUDE.md house style, and
the audit checklist. Other skills point at it rather than restating it.

## Distribution

Published from `cramyhtomit/helium-skills` as a marketplace named **`helium-skills`** holding
one plugin named **`he`**:

```
/plugin marketplace add cramyhtomit/helium-skills
/plugin install he@helium-skills
```

Claude Code invokes skills as `/he:add-issue`, `/he:fix-issues`, and so on. Codex loads the
same skill bodies through its own marketplace and uses the `$` selector. See
[installation](README.md#install). Auto-firing skills
(`tracker-conventions` and the two guards) are never typed — they load themselves from their
`description`.

`marketplace.json` sets the plugin's `source` to `./`, so the repo root *is* the plugin. Adding
a skill means adding `skills/<name>/SKILL.md` and nothing else — there is no manifest list to
keep in sync, deliberately. Validate before pushing:

```bash
claude plugin validate .          # manifests
claude plugin validate ./skills   # every SKILL.md
```

`validate` warns that a root `CLAUDE.md` is not shipped as plugin context. That is correct and
expected: this file is *this repo's* memory, not something installers should receive.

During development the skills are also symlinked into `~/.claude/skills/`, which is why hard
rule 1 exists. Symlinked skills carry **no** `he:` prefix — the same skill is `/he:add-issue`
installed and `/add-issue` symlinked. Skill bodies refer to skills by name so both
clients can use the same instructions.

```bash
for s in skills/*/; do ln -sfn "$PWD/$s" ~/.claude/skills/; done
```

## Hard rules

Violating these is destructive or silently wrong — the damage is a bad workflow shipped into
every repo, not a failed build.

1. **These skills are live while you edit them.** The symlinks above mean a half-finished
   `SKILL.md` is immediately active in every project on this machine. Finish an edit in one
   pass, or work on a branch and only symlink what is done.
2. **Branch before changing anything. Never commit to `main`. Never merge.** Merges happen by
   hand after review. This repo dogfoods its own workflow, so `tracker-conventions` applies
   here too.
3. **Never add a `Co-Authored-By` trailer** to a commit. Deliberate, and it overrides the
   default habit.
4. **An item file is never renamed.** It is `<NNN>_<slug>.md` from filing onwards, and status
   and dates live only in the tracker table. Renaming on resolution is what produced duplicate
   files when a worktree branch was merged back. Dates come from `date`, never from memory. See
   [references/file-formats.md](skills/ready-steady-begin/references/file-formats.md).
5. **The two tracker templates are the workflow, not documentation about it.**
   `issue-tracker-template.md` and `features-tracker-template.md` are copied verbatim into
   every bootstrapped repo, and `/he:fix-issues` and `/he:implement-features` are thin routers
   that just obey whatever those files say. Trimming a line there silently stops that step
   happening in every repo bootstrapped afterwards.
6. **Producers never do the work; consumers never pick the work.** `/he:add-issue` and
   `/he:add-feature` file and stop. `/he:fix-issues` and `/he:implement-features` show the open
   rows and wait for the user to choose. The split is the point: work gets planned while the
   problem is fresh and executed later with a clean context.
7. **Verify before filing.** An issue or a plan that names a wrong file or an imagined line
   number is worse than none, because the next agent trusts it. Grep to the line, open it,
   confirm.

## Writing skills

Load the `writing-for-agents` skill before creating or editing a `SKILL.md`. The house rules
that matter most here:

- The `description` is the trigger. It decides whether the skill fires at all, so it names what
  the skill does *and* the situations that should reach it.
- Keep `SKILL.md` short. Push detail into `references/` and link to it, so it loads only when
  that branch is taken.
- One meaning, one place. If two skills need the same rule, one file owns it and the other
  points at it.

## HeliumStack

The named default stack these skills assume when a project doesn't say otherwise. It exists so
`/he:ready-steady-begin` can offer a starting point instead of interviewing from zero, and so it
can grow into a set of stack templates later.

| Layer | Choice |
|---|---|
| Mobile | React Native + Expo — tested with Jest / React Native Testing Library |
| Web | React + Vite SPA — tested with Vitest |
| API | FastAPI — tested with pytest |
| Database | MySQL, schema changed through Alembic revisions |
| Runtime | Docker / compose |
| Hosting | Self-managed VPS |
| Deploy | `ssh` + `docker compose pull && up -d` today; GitHub Actions is wanted, not built |

**`/he:ready-steady-begin` still interviews the target project about its stack.** HeliumStack is
the suggested answer, never the assumed one — the confirmed answers get written into that
project's own `CLAUDE.md`.

The table above is the index. What each layer implies, and how to use it in the interview, live
in [references/heliumstack.md](skills/ready-steady-begin/references/heliumstack.md) — keep that
detail there, not here.

## Testing stance

Backend work is test-first, always: a failing pytest before the fix or the feature. Frontend
work has real runners (Vitest, Jest/RNTL) and should use them, but where a change is genuinely
visual the item carries an honest verification plan instead of a pretend test.

## Not built yet

The skills cover the whole loop — bootstrap → file → work → review → deploy — and the
plugin is installable. Remaining work is tracked in this repo's own `features/` and `issues/`
rather than listed here, so this section does not have to be kept in sync with a tracker that
already exists.

The one gap worth naming in the index, because it shapes how `/he:deploy` is written: **deploys
are manual.** `/he:deploy` runs a recorded recipe from a laptop. GitHub Actions is wanted and not
built, which is why the recipe file carries its own deploy log instead of reading one from CI.
