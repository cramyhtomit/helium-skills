---
name: implement-features
description: Work a feature from features/__features_tracker.md — pick it with the user, build it, then append a Resolution section and update the tracker row. Use when the user wants to build, implement, or ship a planned feature.
---

# Implement features

Read `features/__features_tracker.md` in full — it is both the index and the instructions for
how to work a feature in this repo. It is authoritative; this skill only routes you to it.

Follow its "Instructions for agents working a feature" section exactly, in order:

1. Show the user the list of `Planned`/`In Progress` features from the tracker table (title
   plus one-line description is enough) and ask which one to work on. **Do not pick one
   yourself.**
2. Once chosen, read the feature's full `.md` file. For plans with a `## Legend` defining user
   comments, check for unresolved lines beginning with `**` followed by a space outside code
   blocks. If any remain, direct the user to `review-revise-feature` and stop. Before branching
   or building, get explicit approval of the latest plan. The user can give approval in the
   same message that requests implementation. Older plans without this Legend follow the
   existing tracker workflow.
3. Follow the rest of the tracker's instructions — branch first, follow the plan's red-green
   test approach, build, append a `## Resolution`
   section to the feature file, update the tracker row's status and `Built` date, commit with no
   co-author.

If the user's message already names a feature, skip the list and go straight to reading that
feature's file.

If `features/__features_tracker.md` doesn't exist, this repo hasn't been set up yet — tell the
user to run the `ready-steady-begin` skill first, and stop.

## When the plan turns out to be wrong

Plans are written before the code is explored, so some don't survive contact. When the plan
and the codebase disagree, stop and raise it rather than quietly building something else —
the plan file is the record of what was agreed. If the user redirects, update the plan file to
match what was actually built before closing it out.

Watch for collisions with features built in parallel since this plan was written. Two plans
touching the same module can each be individually correct and still break each other on
merge; check what has landed since the `## Date Planned` timestamp.

## Closing out

- **The feature file keeps its name.** `<NNN>_<slug>.md` is permanent — assigned at filing,
  never renamed. Everything that changes on resolution changes in the tracker table.
- **The `## Resolution` section and the tracker row land in the same commit.** A row still
  reading `Planned` next to a file that describes its own shipped implementation is how the
  tracker starts lying to the next agent. Get the moment from `date "+%B %-d, %Y - %H:%M"` and
  write it in both places.
- **Pick the status honestly.** `Built` means it shipped. If it was scoped down into another
  feature, merged, or superseded, that's `Amended` with an explanation. If it's a deliberate no,
  that's `Won't Build`.

Scope discovered along the way gets filed as its own feature or issue, not folded in silently.
Note the spin-off in the `## Resolution` section.
