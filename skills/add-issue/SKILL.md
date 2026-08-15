---
name: add-issue
description: Interview the user about a new issue, then write issues/<slug>_<timestamp>.md and register it in the tracker. Use when the user reports a bug, defect, regression, or something broken they want filed rather than fixed right now.
---

# Add issue

You are creating a **new** issue file in `issues/`. This is the producer side of the pipeline
— `/fix-issues` later consumes what you write here. Do not fix anything in this skill; you are
only interviewing, documenting, and filing.

If `issues/__issue_tracker.md` doesn't exist, this repo hasn't been set up yet — tell the user
to run `/ready-steady-begin` first, and stop.

## 1. Interview the user — relentlessly, one question at a time

Start from `$ARGUMENTS` (the user's initial issue report — may be sparse or empty, e.g. a
stack trace, a hunch, or a one-line complaint). Ask clarifying questions **one at a time**,
freeform, not as a fixed checklist. Keep going until you could write an unambiguous issue file
without guessing — don't stop after one round if real ambiguity remains. At minimum you need
to know, by the end:

- **Description** — what's actually wrong, in plain terms.
- **Impact** — who/what is affected, and how badly (correctness bug, security exposure, dev
  friction, silent data loss, etc.).
- **Details** — the specific files/lines/behavior involved. Verify these yourself by reading
  the code rather than taking the user's word for a line number — grep and read to confirm
  before writing them down. If what you find contradicts the report, say so during the
  interview; the issue may be different from the one the user thinks they have.
- **Recommended fix** — the shape of the fix, and whether it needs the user's judgment call
  before an agent should touch it (e.g. deleting something that might be run by hand).

Push back on vague answers instead of filling the gaps yourself. If an answer puts a hard rule
from `CLAUDE.md` at stake, surface that now, not after the file is written.

Do not write anything to disk during the interview.

## 2. Get the real timestamp

Run these — do not type a date from memory, and never leave a placeholder:

```bash
date "+%Y-%m-%d_%H-%M"        # <TS> for the filename
date "+%B %-d, %Y - %H:%M"    # for "## Date Reported" and the tracker row
```

**Hard rule:** the filename's `<TS>` and the `## Date Reported` line both carry the real
moment the file is being filed, right now. This is not optional.

## 3. Write the issue file

Slug the issue title into `<issue-slug>` (kebab-case, matching existing filenames under
`issues/` and `features/`). Create `issues/<issue-slug>_<TS>.md`:

```markdown
# Issue: <Title>

## Date Reported
<Month D, YYYY - HH:MM>

## Description
<what's actually wrong, in plain terms>

## Impact
<who/what is affected, and how badly>

## Details
<the specific files/lines/behavior involved, verified by reading the code>

## Recommended fix
<the shape of the fix>

**Discuss with the user before implementing:** <only include this line if the fix needs a
judgment call from the user before an agent should act — otherwise omit it>

**TDD approach:**
1. <the failing test(s) to write first, and what they assert>
2. <the minimal change that turns them green>
3. <any refactor step, and what stays covered>
```

Keep it concrete. This file is what a future `/fix-issues` run reads cold, without this
conversation's context — if it would have to guess at anything, it isn't finished.

## 4. Register it in the tracker

Add a row to the table in `issues/__issue_tracker.md`, using the same moment from step 2
(human-readable in the `Date` column, filename-safe in the reference link):

```
| <Month D, YYYY - HH:MM> | <Title> | <one-line description> | [<issue-slug>_<TS>.md](<issue-slug>_<TS>.md) | Pending |
```

## 5. Commit

Commit the new issue file and the tracker update together on the current branch. Describe what
the issue is in the commit message. **Do not add a co-author.**

## 6. Stop here

Do not begin fixing the issue. Tell the user the issue file name, and that running
`/fix-issues` later will pick it up.

$ARGUMENTS
