---
name: review-revise-feature
description: Challenge and revise a filed feature plan, work through inline user comments, and return it for approval.
---

Read the project guidance and `features/__features_tracker.md`. Use the requested plan path
or feature number. If the user hasn't selected a plan, show the open features and ask them to
choose. Use the plan linked in the tracker.

1. **Read the full plan.** A line beginning with `**` followed by a space is a user comment on
   the text above it. Read the raw Markdown and skip code blocks. For older plans, add the
   same Legend as the feature template in
   [file-formats.md](../ready-steady-begin/references/file-formats.md).
2. **Challenge the plan.** Check every comment and the plan itself against relevant code,
   docs, glossary terms, and rules. Look for scope conflicts, missing cases, and gaps in the
   test strategy. For ambiguous or scope-changing feedback, explain the trade-off, give a
   recommendation, and leave the comment open until the user decides.
3. **Revise the plan.** Use its feature branch or branch before editing, following the
   project's rules. Apply clear feedback and verified corrections within scope. Remove each
   comment only after its decision is reflected in the plan. Keep the existing filename,
   filing date, and tracker entry. Limit edits to the selected plan document.
4. **Return the plan for approval.** Link the file, summarize the changes and open decisions,
   and ask the user to review it. Repeat when they add comments or answer open questions.
   Implementation starts via `implement-features` after the user approves the latest plan.
