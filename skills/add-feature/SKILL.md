---
name: add-feature
description: Interview the user about a new feature, then write features/<NNN>_<slug>.md and register it in the tracker. Use when the user wants new functionality planned and filed rather than built right now.
---

# Add feature

You are creating a **new** feature plan file in `features/`. This is the producer side of the
pipeline — `/he:implement-features` later consumes what you write here. Do not implement anything
in this skill; you are only interviewing, planning, and filing.

If `features/__features_tracker.md` doesn't exist, this repo hasn't been set up yet — tell the
user to run `/he:ready-steady-begin` first, and stop.

## 1. Interview the user — relentlessly, one question at a time

Start from `$ARGUMENTS` (the user's initial feature idea — may be sparse or empty). Ask
clarifying questions **one at a time**, freeform, not as a fixed checklist. Keep going until
you could write an unambiguous plan without guessing — don't stop after one round if real
ambiguity remains. At minimum you need to know, by the end:

- **Purpose** — what problem this solves and for whom, in plain terms.
- **Scope** — what's explicitly in and explicitly out.
- **Approach** — the layout of the implementation (files/modules touched, rough sequence).
  Read the code to ground this; a plan that names the wrong files wastes the build run.
- **Test strategy** — what a red-green TDD pass looks like: what test(s) should fail first,
  what makes them pass, what's out of scope for tests.

Push back on vague answers instead of filling the gaps yourself. If an answer puts a hard rule
from `CLAUDE.md` at stake, surface that now, not after the file is written.

Do not write anything to disk during the interview.

## 2. Branch first

Once the interview gives you enough to write the plan, **branch off the current branch** (not
necessarily `main` — just get a rollback checkpoint before touching anything). Propose a
branch name derived from the feature title (e.g. `feature/<feature-slug>`) and confirm it with
the user before creating it.

## 3. Get the number and the date

Read the table in `features/__features_tracker.md` and take the highest `#` plus one,
zero-padded to three digits — that's `<NNN>`. Numbers are never reused; gaps are fine.

Then run this — do not type a date from memory, and never leave a placeholder:

```bash
date "+%B %-d, %Y - %H:%M"    # for "## Date Planned" and the tracker row
```

## 4. Write the plan file

Slug the feature title into `<feature-slug>` (kebab-case, matching existing filenames under
`features/` and `issues/`). Create `features/<NNN>_<feature-slug>.md`:

```markdown
# Feature: <Title>

## Date Planned
<Month D, YYYY - HH:MM>

## Purpose
<what problem this solves, for whom, why now>

## Plan
<the laid-out plan — what changes, where, in what order>

## How to Implement
<concrete steps: files/modules touched, sequence, any migrations or branch/schema concerns>

## TDD Approach (Red-Green)
1. <the failing test(s) to write first, and what they assert>
2. <the minimal change that turns them green>
3. <any refactor step, and what stays covered>
```

Keep it concrete. This file is what a future `/he:implement-features` run reads cold, without
this conversation's context — if it would have to guess at anything, it isn't finished.

Do not add a status field. The tracker owns status; a copy here is a second truth that drifts.

## 5. Register it in the tracker

Add a row to the table in `features/__features_tracker.md`. Leave the `Built` column empty — it
gets filled in when the feature actually ships:

```
| <NNN> | <Title> | <one-line description> | [<NNN>_<feature-slug>.md](<NNN>_<feature-slug>.md) | <Month D, YYYY - HH:MM> | | Planned |
```

## 6. Commit

Commit the new plan file and the tracker update together on the new branch. Describe what the
feature is in the commit message. **Do not add a co-author.**

## 7. Stop here

Do not begin implementing the feature. Tell the user the plan file and branch name, and that
running `/he:implement-features` later will pick it up.

$ARGUMENTS
