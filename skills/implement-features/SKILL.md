---
name: implement-features
description: Work a feature from features/__features_tracker.md — pick it with the user, build it, then rename the file, append a Resolution section, and update the tracker. Use when the user wants to build, implement, or ship a planned feature.
---

# Implement features

Read `features/__features_tracker.md` in full — it is both the index and the instructions for
how to work a feature in this repo. It is authoritative; this skill only routes you to it.

Follow its "Instructions for agents working a feature" section exactly, in order:

1. Show the user the list of `Planned`/`In Progress` features from the tracker table (title
   plus one-line description is enough) and ask which one to work on. **Do not pick one
   yourself.**
2. Once chosen, read that feature's full `.md` file before doing anything else. Follow its
   `## TDD Approach (Red-Green)` section as written — the failing test comes first.
3. Follow the rest of the tracker's instructions — branch first, build, rename the file on
   resolution (with a fresh timestamp), append a `## Resolution` section, update the tracker
   table's status and reference link, commit with no co-author.

If the user's message already names a feature, skip the list and go straight to reading that
feature's file.

If `features/__features_tracker.md` doesn't exist, this repo hasn't been set up yet — tell the
user to run `/ready-steady-begin` first, and stop.

## When the plan turns out to be wrong

Plans are written before the code is explored, so some don't survive contact. When the plan
and the codebase disagree, stop and raise it rather than quietly building something else —
the plan file is the record of what was agreed. If the user redirects, update the plan file to
match what was actually built before closing it out.

Watch for collisions with features built in parallel since this plan was written. Two plans
touching the same module can each be individually correct and still break each other on
merge; check what has landed since the `## Date Planned` timestamp.

## Closing out

Two failure modes are worth guarding against specifically, because both leave the tracker
lying to the next agent:

- **The rename and the tracker row must move together.** A row pointing at a filename that no
  longer exists is the most common way this workflow breaks. Get the resolution timestamp from
  `date "+%Y-%m-%d_%H-%M"`, and use the matching `date "+%B %-d, %Y - %H:%M"` inside the
  `## Resolution` section.
- **Pick the prefix honestly.** `built_` means it shipped. If it was scoped down into another
  feature, merged, or superseded, that's `amended_` with an explanation. If it's a deliberate
  no, that's `wontbuild_`.

Scope discovered along the way gets filed as its own feature or issue, not folded in silently.
Note the spin-off in the `## Resolution` section.

$ARGUMENTS
