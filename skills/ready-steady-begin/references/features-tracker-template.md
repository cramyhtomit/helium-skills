# Features Tracker

This file is the index for every feature planned or worked on in this `features/` directory.
It exists because there is no external feature/roadmap tracker for this repo — this file
**is** the tracker.

## Instructions for agents working a feature

1. **Ask the user which feature to work on before starting.** Don't pick one from the table
   yourself — show the list (or a summary of it) and wait for the user to choose.
2. Read the full `.md` file for the chosen feature for details.
3. Do the implementation described in the feature.
4. When a feature is resolved (built, or amended/documented per its own resolution), **rename
   the feature file** to `<status>_<original_file_name>.md`, where `<status>` is one of:
   - `built_` — the feature was implemented in code.
   - `amended_` — the feature was resolved by updating docs/plan rather than shipping code
     (e.g. scoped down, merged into another feature, or superseded).
   - `wontbuild_` — deliberately not doing this; explain why in the appended section.

   **Rule, not a suggestion:** the file's `_<YYYY-MM-DD_HH-MM>` timestamp suffix must also be
   updated at this rename to the resolution date/time — i.e. the final filename is
   `<status>_plan_<feature-slug>_<YYYY-MM-DD_HH-MM>.md` where the timestamp is now *now*
   (replacing the original planned timestamp). This is safe because the file's own
   `## Date Planned` section already preserves the original date, and the new `## Resolution`
   section's date covers the rest.
5. At the **bottom of the renamed file**, append a `## Resolution` section with:
   - What was changed (files/lines touched).
   - Why (one or two sentences).
   - Date resolved, and any follow-ups spun out into new feature files. "Date resolved" must
     be the full `Month D, YYYY - HH:MM` format (date alone is not enough) — matching
     `## Date Planned`'s format.
6. Update this tracker file's table: change the **Status** column and fix the **Reference**
   link to point at the renamed file.
7. Do not rename or edit a feature file you are not actively resolving.
8. Before working a feature, branch off the current branch — do not work directly on it.
9. Once done, commit the work with details of what was done in the commit message. Do not add
   a co-author.

## Status values

- `Planned` — not started.
- `In Progress` — being worked on right now.
- `Built` — resolved via a code change (file renamed `built_*.md`).
- `Amended` — resolved via a docs/plan correction (file renamed `amended_*.md`).
- `Won't Build` — deliberately not resolved (file renamed `wontbuild_*.md`).

---

## Features

| Date | Title | Description | Reference | Status |
|---|---|---|---|---|

---

## Notes

- (none yet)
