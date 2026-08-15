---
name: tracker-conventions
description: The in-repo issue/feature tracker workflow — branch before changing anything, file work as issues or features, never commit to main, no co-author trailer. Use automatically whenever working in a repo that contains issues/__issue_tracker.md or features/__features_tracker.md and the task involves fixing a bug, building a feature, or committing.
---

# Tracker conventions

This repo tracks its own issues and features in-repo, in `issues/` and `features/`. There is
no external tracker. If you are changing code here, these conventions apply whether or not the
user invoked a slash command.

## Check first

```bash
ls issues/__issue_tracker.md features/__features_tracker.md 2>/dev/null
```

If neither exists, this skill doesn't apply — the repo isn't set up for it. Stop here.

## The rules that always apply

1. **Branch before changing anything.** Never commit to `main`. Branch off the current branch
   to get a rollback checkpoint. Never merge branches — merges are done manually after review.
2. **Commit messages describe what was done.** **Never add a `Co-Authored-By` trailer.** This
   is a deliberate repo convention and it overrides the default habit of adding one.
3. **The tracker is the record.** If work is worth doing, it's worth a row. Substantial work
   done with no tracker entry is invisible to every future session.

## Routing

Match what the user is asking for to the right entry point rather than improvising:

| The user wants to… | Do this |
|---|---|
| Report something broken | `/add-issue` — interview, file it, don't fix it |
| Fix something already filed | `/fix-issues` — the tracker's instructions are authoritative |
| Plan new functionality | `/add-feature` — interview, plan it, don't build it |
| Build something already planned | `/implement-features` |

The producer/consumer split is deliberate: filing and doing are separate runs, so a plan gets
written while the problem is fresh and gets executed with a clean context later.

**Never pick an item from a tracker yourself.** Show the user the open rows and let them
choose.

## Small changes

Not everything needs a file. A typo fix, a one-line correction the user is watching you make,
or work that's already part of an in-progress item does not need its own issue.

The line worth holding: if it changes behavior, or if a future agent would be confused about
why it happened, it needs a tracker entry. When unsure, ask rather than assuming either way.

## Closing anything out

When you finish an item, the tracker's own "Instructions for agents" section governs — read
it, don't work from memory. The parts most often missed:

- Rename the file with its status prefix (`fixed_`/`amended_`/`wontfix_`,
  `built_`/`amended_`/`wontbuild_`) **and** a fresh timestamp from
  `date "+%Y-%m-%d_%H-%M"` — the resolution time replaces the filing time in the filename.
- Append a `## Resolution` section: what changed, why, and the date resolved in full
  `Month D, YYYY - HH:MM` form.
- Update the tracker row's **Status** and repoint its **Reference** link at the renamed file.

The rename and the tracker row must land together. A row pointing at a filename that no longer
exists is the most common way this workflow breaks.

Anything you discover that isn't the item you're working gets filed separately, not folded in
silently.
