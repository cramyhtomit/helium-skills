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
| Report something broken | `add-issue` — interview, file it, don't fix it |
| Fix something already filed | `fix-issues` — the tracker's instructions are authoritative |
| Plan new functionality | `add-feature` — interview, plan it, don't build it |
| Review or respond to comments on a filed plan | `review-revise-feature` |
| Build something already planned | `implement-features` |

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

- **The file keeps its name.** `<NNN>_<slug>.md` is permanent. Never rename an item file to
  mark it done — that is what the tracker's status column is for, and a renamed file merged
  from a worktree comes back as a second copy of itself.
- Append a `## Resolution` section: what changed, why, and `**Resolved:**` with the full
  `Month D, YYYY - HH:MM` from `date "+%B %-d, %Y - %H:%M"`.
- Update the tracker row's **Status** and its resolved-date column with the same moment.

The `## Resolution` section and the tracker row must land in the same commit. A row still
reading `Pending` beside a file that describes its own fix is how the tracker starts lying.

Anything you discover that isn't the item you're working gets filed separately, not folded in
silently.
