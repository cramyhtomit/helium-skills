---
name: ready-steady-begin
description: Bootstrap a repository for the issue/feature tracker workflow — scan the codebase, write CLAUDE.md, and create issues/ and features/ with their trackers. Use when starting a new project, adopting an existing handwritten codebase, or when the user says "ready steady begin", "set this repo up", or "initialize this project".
---

# Ready, Steady, Begin

Set a repository up so the rest of the workflow (`/he:add-issue`, `/he:fix-issues`, `/he:add-feature`,
`/he:implement-features`) has somewhere to write. You produce four things:

1. `CLAUDE.md` — project memory, written as an index.
2. `project-language.md` — the glossary of this project's own nouns.
3. `issues/` — with `__issue_tracker.md`.
4. `features/` — with `__features_tracker.md`.

This runs **once** per repository. Everything after it is incremental.

---

## 1. Preflight — do not clobber

Before writing anything, establish where you are and what already exists:

```bash
pwd && ls -la
git rev-parse --is-inside-work-tree 2>/dev/null || echo "NOT A GIT REPO"
ls CLAUDE.md project-language.md issues features 2>/dev/null
```

- **Not a git repo?** Stop and ask whether to `git init`. The whole workflow branches before
  every change; without git, nothing downstream works.
- **`CLAUDE.md` already exists?** Do not overwrite it. Read it, and treat step 5 as *amending*
  it — add any missing sections, leave existing content alone unless the user asks otherwise.
- **`issues/` or `features/` already exists?** This repo is already set up. Report what's
  there and ask what the user actually wants before touching anything.
- **On the default branch?** Branch first (`setup/tracker-workflow` or similar) so the whole
  bootstrap is one reviewable, revertable change.

## 2. Classify the repo — the two paths diverge here

Count what's actually there (source files, not config):

- **Greenfield** — empty, or scaffolding only (a README, a `package.json`, a license). There
  is nothing to audit. Skip steps 3 and 8; the trackers start empty.
- **Existing codebase** — real, handwritten source. This is the interesting case: the code
  carries knowledge nobody has written down, and it carries problems nobody has filed. Steps
  3 and 8 exist for this path.

State which path you're on before continuing, so the user can correct you.

## 3. Scan (existing codebase only)

Read the code before describing it. You are looking for what a new agent would need on day
one and would otherwise get wrong:

- **Shape** — languages, entry points, directory responsibilities, where the layers sit.
- **Commands** — how to install, run, test, lint, migrate. Verify these from
  `package.json`/`pyproject.toml`/`Makefile`/CI config rather than guessing.
- **Domain vocabulary** — the nouns the codebase keeps using. Getting these wrong at the
  wrong level of granularity is a real bug, so they belong in `CLAUDE.md`.
- **Hard rules** — the constraints that are destructive or silently wrong to violate: soft
  deletes that must never become hard deletes, columns that must never be upserted on,
  migrations that must never be edited, generated columns that must never be seeded. Find
  these by reading, not by assuming. They are the highest-value thing in the whole file.
- **Conventions** — naming, error handling, test layout, commit style.

Ask the user about anything you inferred but couldn't confirm. Do not invent a hard rule.

## 4. Settle the stack

An agent that guesses the stack writes plausible code that doesn't run here, so pin it down
before writing `CLAUDE.md`.

- **Existing codebase** — you already read `package.json`, `pyproject.toml`,
  `docker-compose.yml`, and the CI config in step 3. State what you found and let the user
  correct it. Do not propose anything; this project already chose.
- **Greenfield** — there is nothing to detect, so offer
  [references/heliumstack.md](references/heliumstack.md) as a starting point and ask which
  layers apply. Taking half of it is a normal answer.

Either way you need the **test command per layer**, and the install/run/migrate commands. Run
them if there is anything to run — a command recorded and never executed is the first thing to
be wrong.

## 5. Write CLAUDE.md

Invoke the built-in `init` skill (via the Skill tool, `skill: "init"`) to generate the
baseline `CLAUDE.md` from the codebase.

Then bring it up to house style — the baseline is a starting point, not the deliverable. See
[references/claude-md-guide.md](references/claude-md-guide.md) for the required shape:
index-not-documentation framing, the user-preference section, and numbered hard rules
including the git workflow.

Keep it short. `CLAUDE.md` is loaded into every session in this repo; anything that isn't
worth paying for on every single turn belongs in a linked file instead.

Link `project-language.md` from it in one line rather than inlining the glossary.

## 6. Write project-language.md

Invoke the `project-language` skill and follow its format. Seed the glossary from the domain
vocabulary found in step 3 — the nouns the code keeps using, not general programming concepts.

On a greenfield repo there is nothing to seed from, so interview instead: ask what this project
is about and what its two or three central nouns are. A file with three sharp terms is a real
start; a file with none is a file nobody will remember to create later.

**Walk the user through every term before moving on.** This draft was written by reading code,
not by knowing the business, so some of it will be subtly wrong. Their corrections are the
whole value of this step.

## 7. Create the trackers

Make both directories and copy the templates in verbatim:

```bash
mkdir -p issues features
```

- `issues/__issue_tracker.md` ← [references/issue-tracker-template.md](references/issue-tracker-template.md)
- `features/__features_tracker.md` ← [references/features-tracker-template.md](references/features-tracker-template.md)

Copy them **unchanged**. These files are not documentation about the workflow — they *are*
the workflow. `/he:fix-issues` and `/he:implement-features` are deliberately thin because they just
read the tracker and follow its "Instructions for agents" section, so anything you trim here
silently stops happening later. Both templates ship with an empty table and a `Notes` section;
leave those in place.

The one thing worth adding, in an existing codebase: if the repo has a convention the
instructions would otherwise contradict — a required PR flow, a protected branch, a commit
trailer — note it under `Notes` rather than editing the numbered instructions.

## 8. Seed the issue tracker from the scan (existing codebase only)

An adopted codebase already has issues — they just haven't been filed. Sweep for them, then
file the real ones.

Work through [references/codebase-audit.md](references/codebase-audit.md), which lists what
to look for and what disqualifies a finding.

Two hard constraints:

- **Verify every finding by reading the code.** Grep to a line number, open it, confirm the
  behavior. A tracker seeded with plausible-sounding fiction is worse than an empty one,
  because the next agent trusts it.
- **Show the user the candidate list and let them cut it before you write any files.** Do not
  file twenty issues unilaterally.

For each approved finding, write an issue file exactly as `/he:add-issue` would — same sections,
same naming, same tracker row (see [references/file-formats.md](references/file-formats.md)).
Number them `001`, `002`, … in the order you file them. A single sweep shares one filing date
across all its files; that's expected and makes the bootstrap batch obvious later.

Features are **not** seeded. Nothing is planned yet on day one.

## 9. Commit and report

Commit the whole bootstrap together on the branch from step 1. Describe what was set up.
**Do not add a co-author** — this workflow's commits carry no `Co-Authored-By` trailer.

Then tell the user, concretely:

- Which path you took, and what you created.
- The hard rules you extracted, so they can correct any you got wrong — this is the part most
  worth their attention.
- The stack and test commands you recorded, and which of them you actually ran.
- The terms in `project-language.md`, if you didn't already walk them through it.
- How many issues you filed, if any.
- What to run next: `/he:add-issue` or `/he:add-feature` to file work, `/he:fix-issues` or
  `/he:implement-features` to work it.

$ARGUMENTS
