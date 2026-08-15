# Issue Tracker

This file is the index for every issue tracked in this `issues/` directory. It exists because
there is no external issue tracker for this repo — this file **is** the tracker.

## Instructions for agents working an issue

1. **Ask the user which issue to work on before starting.** Don't pick one from the table
   yourself — show the list (or a summary of it) and wait for the user to choose.
2. Read the full `.md` file for the chosen issue for details.
3. Do the fix or amendment described in the issue.
4. When an issue is resolved (fixed, or amended/documented per its own resolution), **rename
   the issue file** to `<status>_<original_file_name>.md`, where `<status>` is one of:
   - `fixed_` — the underlying code/config was changed to resolve the issue.
   - `amended_` — the issue was resolved by updating docs/tests/comments rather than code
     (e.g. a stale docstring corrected to match intentional code behavior).
   - `wontfix_` — deliberately not doing this; explain why in the appended section.

   **Rule, not a suggestion:** the file's `_<YYYY-MM-DD_HH-MM>` timestamp suffix must also be
   updated at this rename to the resolution date/time — i.e. the final filename is
   `<status>_<issue-slug>_<YYYY-MM-DD_HH-MM>.md` where the timestamp is now *now* (replacing
   the original reported timestamp). This is safe because the file's own `## Date Reported`
   section already preserves the original date, and the new `## Resolution` section's date
   covers the rest.
5. At the **bottom of the renamed file**, append a `## Resolution` section with:
   - What was changed (files/lines touched).
   - Why (one or two sentences).
   - Date resolved, and any follow-ups spun out into new issue files. "Date resolved" must be
     the full `Month D, YYYY - HH:MM` format (date alone is not enough) — matching
     `## Date Reported`'s format.
6. Update this tracker file's table: change the **Status** column and fix the **Reference**
   link to point at the renamed file.
7. Do not rename or edit an issue file you are not actively resolving.
8. Before working an issue, branch off the current branch — do not work directly on it.
9. Once done, commit the work with details of what was done in the commit message. Do not add
   a co-author.

## Status values

- `Pending` — not started.
- `In Progress` — being worked on right now.
- `Fixed` — resolved via a code change (file renamed `fixed_*.md`).
- `Amended` — resolved via a docs/test correction (file renamed `amended_*.md`).
- `Won't Fix` — deliberately not resolved (file renamed `wontfix_*.md`).

---

## Issues

| Date | Title | Description | Reference | Status |
|---|---|---|---|---|

---

## Notes

- (none yet)
