---
name: add-feature
description: Challenge a new feature idea with the user, then file the confirmed plan in the feature tracker.
---

# Add feature

Use the user's request to interview, plan, and file a new feature in `features/`.

If `features/__features_tracker.md` is missing, direct the user to the `ready-steady-begin`
skill. Read the tracker and project guidance in `AGENTS.md` or `CLAUDE.md`.

## 1. Challenge the idea before filing

Read the relevant code, docs, and `project-language.md` when present. Verify facts yourself.
Even if the idea sounds complete, raise a concrete challenge grounded in the project. Probe a
failure case, a simpler approach, or a conflict with an existing rule, term, or workflow.

Ask one decision at a time. Explain the trade-off, give your recommendation, and wait for the
answer before asking what depends on it. Push back on vague answers with specific examples.
Settle the goal and users, what is in and out of scope, the implementation and edge cases,
and what the first failing test should prove.

Recap the proposal in chat and ask explicitly whether it is ready to file. Wait for the
user's confirmation in a separate reply. If the proposal changes, resolve the affected
decisions and confirm the new recap. Keep the interview read-only until then.

## 2. Branch first

Include a branch name derived from the feature title in the recap. After confirmation, branch
off the current branch before writing, or reuse the feature branch if it already exists.

## 3. Get the number and the date

Read the table in `features/__features_tracker.md` and take the highest `#` plus one,
zero-padded to three digits — that's `<NNN>`. Numbers are never reused; gaps are fine.

Then run this — do not type a date from memory, and never leave a placeholder:

```bash
date "+%B %-d, %Y - %H:%M"    # for "## Date Planned" and the tracker row
```

## 4. Write the plan file

Slug the feature title into `<feature-slug>` (kebab-case, matching existing filenames under
`features/` and `issues/`). Create `features/<NNN>_<feature-slug>.md`:

```markdown
# Feature: <Title>

## Date Planned
<Month D, YYYY - HH:MM>

## Purpose
<what problem this solves, for whom, why now>

## Legend
Start a new line with `**` followed by a space to leave a user comment below the relevant text.
Example `** Can we reuse the existing export?`

## Plan
<the laid-out plan — what changes, where, in what order>

## How to Implement
<concrete steps: files/modules touched, sequence, any migrations or branch/schema concerns>

## TDD Approach (Red-Green)
1. <the failing test(s) to write first, and what they assert>
2. <the minimal change that turns them green>
3. <any refactor step, and what stays covered>
```

Define agreed new or disputed terms in the plan and link the glossary where relevant. For
consequential decisions, record the alternative considered and why the chosen approach won.
Write enough detail for the implementation skill to pick up the plan in a fresh session.

Do not add a status field. The tracker owns status; a copy here is a second truth that drifts.

## 5. Register it in the tracker

Add a row to the table in `features/__features_tracker.md`. Leave the `Built` column empty — it
gets filled in when the feature actually ships:

```
| <NNN> | <Title> | <one-line description> | [<NNN>_<feature-slug>.md](<NNN>_<feature-slug>.md) | <Month D, YYYY - HH:MM> | | Planned |
```

## 6. Commit

Commit the new plan file and the tracker update together on the new branch. Describe what the
feature is in the commit message. **Do not add a co-author.**

## 7. Stop here

Share the plan file and branch. Point the user to the comment format in the Legend and the
`review-revise-feature` skill. After they approve the latest plan, they can invoke
`implement-features`.
