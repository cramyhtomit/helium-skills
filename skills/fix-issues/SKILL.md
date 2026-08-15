---
name: fix-issues
description: Work an issue from issues/__issue_tracker.md — pick it with the user, fix it, then rename the file, append a Resolution section, and update the tracker. Use when the user wants to work on, fix, or resolve a filed issue.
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
3. Follow the rest of the tracker's instructions — branch first, fix, rename the file on
   resolution (with a fresh timestamp), append a `## Resolution` section, update the tracker
   table's status and reference link, commit with no co-author.

If the user's message already names an issue, skip the list and go straight to reading that
issue's file.

If `issues/__issue_tracker.md` doesn't exist, this repo hasn't been set up yet — tell the user
to run `/ready-steady-begin` first, and stop.

## Closing out

Two failure modes are worth guarding against specifically, because both leave the tracker
lying to the next agent:

- **The rename and the tracker row must move together.** A row pointing at a filename that no
  longer exists is the most common way this workflow breaks. Get the resolution timestamp from
  `date "+%Y-%m-%d_%H-%M"`, and use the matching `date "+%B %-d, %Y - %H:%M"` inside the
  `## Resolution` section.
- **Pick the prefix honestly.** `fixed_` means code changed. If the code turned out to be
  right and the docs, tests, or comments were stale, that's `amended_`. If it's a deliberate
  no, that's `wontfix_` with the reasoning written down.

Anything you discover along the way that isn't this issue gets filed as its own issue, not
folded in silently. Note the spin-off in the `## Resolution` section.

$ARGUMENTS
