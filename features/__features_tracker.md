# Features Tracker

This file is the index for every feature planned or worked on in this `features/` directory.
It exists because there is no external feature/roadmap tracker for this repo — this file
**is** the tracker.

**This table is the single source of truth for a feature's status and dates.** The feature files
themselves never carry a status. If the two ever disagree, this table wins.

## Instructions for agents working a feature

1. **Ask the user which feature to work on before starting.** Don't pick one from the table
   yourself — show the list (or a summary of it) and wait for the user to choose.
2. Read the full `.md` file for the chosen feature for details.
   If its Legend defines user comments, resolve them through `review-revise-feature`
   and get the user's explicit approval of the latest plan before implementation.
3. Before working a feature, branch off the current branch — do not work directly on it.
4. Do the implementation described in the feature, following its `## TDD Approach (Red-Green)`
   section as written — the failing test comes first.
5. **Never rename a feature file.** Its `<NNN>_<slug>.md` name is permanent, assigned when the
   feature was filed. Status lives in this table, not in the filename.
6. At the **bottom of the feature file**, append a `## Resolution` section with:
   - What was changed (files/lines touched).
   - Why (one or two sentences).
   - `**Resolved:**` followed by the full `Month D, YYYY - HH:MM` — get it from
     `date "+%B %-d, %Y - %H:%M"`, never from memory.
   - Any follow-ups spun off into new features or issues, by number.
7. Update this tracker's table row: set **Status**, and fill in the **Built** column with the
   same moment. The **Reference** link needs no change — the file never moved.
8. Limit edits to the selected feature while reviewing or implementing it.
9. Once done, commit the work with details of what was done in the commit message. Do not add
   a co-author.

## Numbering

New features take the highest `#` in the table plus one, zero-padded to three digits. Never
reuse a number, even if a feature is deleted — gaps are fine.

If two branches allocate the same number, this table will conflict on merge. Bump the feature
that merges **second** to the next free number, renaming its file and fixing its row together.

## Status values

- `Planned` — not started.
- `In Progress` — being worked on right now.
- `Built` — shipped as a code change.
- `Amended` — resolved without shipping it as planned (scoped down, merged into another
  feature, or superseded); the file's `## Resolution` says which.
- `Won't Build` — deliberately not doing this; the reason is written in the file's
  `## Resolution`.

---

## Features

| # | Title | Description | Reference | Planned | Built | Status |
|---|---|---|---|---|---|---|
| 001 | GitHub Actions deploy | Move the release from a laptop over ssh to a workflow, keeping `deploy.md` as the source of truth and rollback runnable by hand | [001_github-actions-deploy.md](001_github-actions-deploy.md) | August 15, 2026 - 11:11 | | Planned |
| 002 | Codex support and feature plan review | Share the Helium workflows across Codex and Claude Code and add inline plan review and approval | [002_codex-plan-review.md](002_codex-plan-review.md) | December 6, 2026 - 11:10 | | In Progress |

---

## Notes

- (none yet)
