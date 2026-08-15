---
name: fix-issues
description: Work an issue from issues/__issue_tracker.md — pick it with the user, fix it, then append a Resolution section and update the tracker row. Use when the user wants to work on, fix, or resolve a filed issue.
---

# Fix issues

Read `issues/__issue_tracker.md` in full — it is both the index and the instructions for how
to work an issue in this repo. It is authoritative; this skill only routes you to it.

Follow its "Instructions for agents working an issue" section exactly, in order:

1. Show the user the list of `Pending`/`In Progress` issues from the tracker table (title plus
   one-line description is enough) and ask which one to work on. **Do not pick one yourself.**
2. Once chosen, read that issue's full `.md` file before doing anything else. If it carries a
   `**Discuss with the user before implementing:**` line, settle that question before you
   touch any code.
3. Follow the rest of the tracker's instructions — branch first, fix, append a `## Resolution`
   section to the issue file, update the tracker row's status and `Resolved` date, commit with
   no co-author.

If the user's message already names an issue, skip the list and go straight to reading that
issue's file.

If `issues/__issue_tracker.md` doesn't exist, this repo hasn't been set up yet — tell the user
to run `/he:ready-steady-begin` first, and stop.

## Closing out

- **The issue file keeps its name.** `<NNN>_<slug>.md` is permanent — assigned at filing, never
  renamed. Everything that changes on resolution changes in the tracker table.
- **The `## Resolution` section and the tracker row land in the same commit.** A row still
  reading `Pending` next to a file that describes its own fix is how the tracker starts lying to
  the next agent. Get the moment from `date "+%B %-d, %Y - %H:%M"` and write it in both places.
- **Pick the status honestly.** `Fixed` means code changed. If the code turned out to be right
  and the docs, tests, or comments were stale, that's `Amended`. If it's a deliberate no, that's
  `Won't Fix` with the reasoning written down.

Anything you discover along the way that isn't this issue gets filed as its own issue, not
folded in silently. Note the spin-off in the `## Resolution` section.

$ARGUMENTS
