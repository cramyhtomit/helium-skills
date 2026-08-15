# File formats and naming

The single source of truth for how issue and feature files are named, timestamped, and
structured. `/add-issue`, `/add-feature`, and `/ready-steady-begin`'s seeding step all write
files that must match this exactly, because `/fix-issues` and `/implement-features` read them
cold.

## Timestamps — get them from the system, never from memory

Every file carries the real moment it was filed, in two places and two formats. Run the
commands; do not type a date from context, and never leave a placeholder:

```bash
date "+%Y-%m-%d_%H-%M"        # 2026-08-15_09-11  → filename suffix
date "+%B %-d, %Y - %H:%M"    # August 15, 2026 - 09:11  → the "## Date ..." section
```

The same moment appears in the filename, in the file's date section, and in the tracker row.

## Naming

| Stage | Issue | Feature |
|---|---|---|
| Filed | `<slug>_<TS>.md` | `plan_<slug>_<TS>.md` |
| Resolved | `<status>_<slug>_<TS'>.md` | `<status>_plan_<slug>_<TS'>.md` |

`<slug>` is kebab-case, derived from the title. `<TS>` is the filing time. `<TS'>` is the
**resolution** time — on resolution the timestamp is replaced, not kept. That is safe because
the file's own date section preserves the original, and the appended `## Resolution` section
carries the new one.

Status prefixes:

- Issues — `fixed_` (code changed), `amended_` (docs/tests corrected instead), `wontfix_`.
- Features — `built_` (shipped), `amended_` (scoped down, merged, superseded), `wontbuild_`.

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

## Status
Planned

## Plan
<what changes, where, in what order>

## How to Implement
<files/modules touched, sequence, any migration or schema concerns>

## TDD Approach (Red-Green)
1. <the failing test(s) to write first, and what they assert>
2. <the minimal change that turns them green>
3. <any refactor step, and what stays covered>
```

## Tracker rows

Issues — appended to the table in `issues/__issue_tracker.md`:

```
| <Month D, YYYY - HH:MM> | <Title> | <one-line description> | [<slug>_<TS>.md](<slug>_<TS>.md) | Pending |
```

Features — appended to the table in `features/__features_tracker.md`:

```
| <Month D, YYYY - HH:MM> | <Title> | <one-line description> | [plan_<slug>_<TS>.md](plan_<slug>_<TS>.md) | Planned |
```

On resolution, update that row's **Status** and repoint its **Reference** link at the renamed
file. A tracker row pointing at a filename that no longer exists is the most common way this
workflow breaks.

## The test every file must pass

A future agent reads this file cold, in a fresh session, with none of the conversation that
produced it. If it has to guess at anything, the file isn't finished.
