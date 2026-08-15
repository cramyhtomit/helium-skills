# Issue Tracker

This file is the index for every issue tracked in this `issues/` directory. It exists because
there is no external issue tracker for this repo — this file **is** the tracker.

**This table is the single source of truth for an issue's status and dates.** The issue files
themselves never carry a status. If the two ever disagree, this table wins.

## Instructions for agents working an issue

1. **Ask the user which issue to work on before starting.** Don't pick one from the table
   yourself — show the list (or a summary of it) and wait for the user to choose.
2. Read the full `.md` file for the chosen issue for details. If it carries a
   `**Discuss with the user before implementing:**` line, settle that question before touching
   any code.
3. Before working an issue, branch off the current branch — do not work directly on it.
4. Do the fix or amendment described in the issue.
5. **Never rename an issue file.** Its `<NNN>_<slug>.md` name is permanent, assigned when the
   issue was filed. Status lives in this table, not in the filename.
6. At the **bottom of the issue file**, append a `## Resolution` section with:
   - What was changed (files/lines touched).
   - Why (one or two sentences).
   - `**Resolved:**` followed by the full `Month D, YYYY - HH:MM` — get it from
     `date "+%B %-d, %Y - %H:%M"`, never from memory.
   - Any follow-ups spun off into new issues, by number.
7. Update this tracker's table row: set **Status**, and fill in the **Resolved** column with the
   same moment. The **Reference** link needs no change — the file never moved.
8. Do not edit an issue file you are not actively resolving.
9. Once done, commit the work with details of what was done in the commit message. Do not add
   a co-author.

## Numbering

New issues take the highest `#` in the table plus one, zero-padded to three digits. Never reuse
a number, even if an issue is deleted — gaps are fine.

If two branches allocate the same number, this table will conflict on merge. Bump the issue that
merges **second** to the next free number, renaming its file and fixing its row together.

## Status values

- `Pending` — not started.
- `In Progress` — being worked on right now.
- `Fixed` — resolved via a code change.
- `Amended` — resolved via a docs/test correction (e.g. a stale docstring corrected to match
  intentional code behavior).
- `Won't Fix` — deliberately not resolved; the reason is written in the file's `## Resolution`.

---

## Issues

| # | Title | Description | Reference | Reported | Resolved | Status |
|---|---|---|---|---|---|---|

---

## Notes

- (none yet)
