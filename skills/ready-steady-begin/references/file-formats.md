# File formats and naming

The single source of truth for how issue and feature files are named, numbered, and structured.
`add-issue`, `add-feature`, and `ready-steady-begin`'s seeding step all write files that must
match this exactly, because `fix-issues` and `implement-features` read them cold.

## Naming — a number, and it never changes

| | Issue | Feature |
|---|---|---|
| Path | `issues/<NNN>_<slug>.md` | `features/<NNN>_<slug>.md` |
| Example | `issues/001_login-token-expires-early.md` | `features/002_csv-export.md` |

`<NNN>` is a zero-padded sequence number. `<slug>` is kebab-case, derived from the title.

**The filename is permanent.** It is assigned once, when the item is filed, and is never
renamed — not on resolution, not ever. Status and dates live in the tracker table, so a file
that gets merged from a worktree cannot come back as a second copy of itself under a new name.

Allocate `<NNN>` by reading the **tracker table** and taking the highest number plus one. Issues
and features number independently — both start at `001`. Never reuse a number, even if an item
is deleted; gaps are fine and are cheaper than ambiguity.

### When two branches grab the same number

Two worktrees filing at the same time will both allocate `003`. Git makes this loud: the tracker
table conflicts on merge. Resolve it by bumping the item that merges **second** to the next free
number — rename its file and fix its row in the same commit. Never leave two items sharing a
number.

## Dates — get them from the system, never from memory

Dates live in the tracker row and in the file's own date section. Run the command; do not type a
date from context, and never leave a placeholder:

```bash
date "+%B %-d, %Y - %H:%M"    # August 15, 2026 - 09:11
```

Two moments get recorded per item: when it was **filed**, and when it was **resolved**. Both are
columns in the tracker.

## Issue file

```markdown
# Issue: <Title>

## Date Reported
<Month D, YYYY - HH:MM>

## Description
<what's actually wrong, in plain terms>

## Impact
<who or what is affected, and how badly>

## Details
<specific files/lines/behavior, verified by reading the code>

## Recommended fix
<the shape of the fix>

**Discuss with the user before implementing:** <only when the fix needs a judgment call
before an agent should act — otherwise omit this line entirely>

**TDD approach:**
1. <the failing test(s) to write first, and what they assert>
2. <the minimal change that turns them green>
3. <any refactor step, and what stays covered>
```

## Feature file

```markdown
# Feature: <Title>

## Date Planned
<Month D, YYYY - HH:MM>

## Purpose
<what problem this solves, for whom, why now>

## Legend
Start a new line with `**` followed by a space to leave a user comment below the relevant text.
Example `** Can we reuse the existing export?`

## Plan
<what changes, where, in what order>

## How to Implement
<files/modules touched, sequence, any migration or schema concerns>

## TDD Approach (Red-Green)
1. <the failing test(s) to write first, and what they assert>
2. <the minimal change that turns them green>
3. <any refactor step, and what stays covered>
```

Neither file carries a status field. The tracker owns status; a copy in the file is a second
truth that drifts.

## Tracker rows

Issues — appended to the table in `issues/__issue_tracker.md`:

```
| <NNN> | <Title> | <one-line description> | [<NNN>_<slug>.md](<NNN>_<slug>.md) | <Month D, YYYY - HH:MM> | | Pending |
```

Features — appended to the table in `features/__features_tracker.md`:

```
| <NNN> | <Title> | <one-line description> | [<NNN>_<slug>.md](<NNN>_<slug>.md) | <Month D, YYYY - HH:MM> | | Planned |
```

The second date column stays empty until the item is resolved. On resolution, fill it in and
change **Status** — the **Reference** link never needs touching, because the file never moved.

## On resolution

Append a `## Resolution` section to the bottom of the file:

```markdown
## Resolution
<what changed — files and lines touched>
<why, in a sentence or two>

**Resolved:** <Month D, YYYY - HH:MM>
**Spun off:** <any new issues/features filed along the way, by number — or omit this line>
```

Then update the tracker row's status and resolved-date columns. The file keeps its name.

## The test every file must pass

A future agent reads this file cold, in a fresh session, with none of the conversation that
produced it. If it has to guess at anything, the file isn't finished.
