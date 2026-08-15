---
name: review-branch
description: Review a branch before it is merged — check the diff against the issue or feature it claims to close, check the tracker conventions held, and give a merge-or-block verdict. Use when the user wants a branch reviewed, a pre-merge check, or asks whether work is ready to merge.
---

# Review branch

Nothing in this workflow auto-merges, so this is the gate. You produce a verdict, not a merge.

The thing that makes this review different from a generic one: the branch claims to close a
tracker item, and that item is a **written plan agreed before the work started**. Reviewing the
diff against the plan is the first job. Reviewing the code is the second.

## 1. Establish the diff

```bash
git branch --show-current
BASE=$(git merge-base main HEAD)     # or the real default branch
git log --format='%h %s' $BASE..HEAD
git diff --stat $BASE...HEAD
```

Read the actual diff, not just the stat. If a PR exists (`gh pr view`), read its description too
— but the tracker item outranks it.

## 2. Review against the item

Find the issue or feature this branch closes: the branch name, the commits, and the tracker rows
touched in the diff all point at it. Read that file in full, then answer:

- **Did what landed match the plan?** Divergence is not automatically wrong — plans are written
  before the code is explored. Divergence that was never written back into the item file *is*
  wrong, because the item is the record.
- **Did the scope hold?** Changes unrelated to the item should have been filed separately. Look
  for the spin-off items; if the diff does work that no item covers, that is a finding.
- **Was the TDD approach followed?** The item carries a red-green section written at filing time.
  Commit order shows whether it happened:

  ```bash
  git log --reverse --format='%h %s' $BASE..HEAD --name-only
  ```

  A test file first appearing in the same commit as the code it covers means the test was written
  alongside, not before. On backend work that is a blocker; on visual frontend work, check the
  item's verification plan was honest instead.

- **Do the tests actually pass?** Run them. A branch is not reviewable on inspection alone.

## 3. Check the conventions held

Mechanical, and each one has burned this workflow before:

```bash
git log $BASE..HEAD --format='%b' | grep -i 'co-authored-by'   # must find nothing
git diff --name-status $BASE...HEAD | grep '^R'                # item files must never be renamed
```

- **No `Co-Authored-By` trailer** on any commit.
- **No item file renamed.** `<NNN>_<slug>.md` is permanent. A rename here is what returns as a
  duplicate file after the merge.
- **Numbers are unique.** If the branch filed a new item, check its number does not collide with
  one added to the default branch since. This is the merge conflict that silently resolves wrong.
- **The `## Resolution` section and the tracker row landed in the same commit**, agreeing with
  each other on status and on the resolved date.
- **Dates are real** — `Month D, YYYY - HH:MM`, not a placeholder and not a plausible guess.
- **Nothing was committed directly to the default branch.**

## 4. Review the code

For what counts as a real defect rather than a preference, use the same catalogue the bootstrap
audit uses: [`../ready-steady-begin/references/codebase-audit.md`](../ready-steady-begin/references/codebase-audit.md).
Same bar applies — name the file and line, say what goes wrong and who it hurts, or leave it out.

What a diff review looks for that a whole-codebase sweep does not:

- **What this change breaks elsewhere.** Follow the callers of anything whose signature, return
  shape, or nullability moved. API and schema changes have their own guards — `api-contract-guard`
  and `db-migration-guard` — and their rules apply here.
- **Behaviour that changed without a test changing.** Either the change is untested or it was not
  the behaviour change it looks like. Both are worth asking about.
- **Debug leftovers** — commented-out blocks, stray logging, a hardcoded local URL, a skipped
  test, a `TODO` added by this branch.
- **Secrets and config** newly committed, including in fixtures and `.env.example`.

## 5. Verdict

State one of two things plainly:

- **Ready to merge** — and then give the user the merge command to run. **Do not run it.** Merges
  are manual after review; that is the whole reason this skill exists.
- **Blocked** — with a numbered list, most serious first, each naming a file and line.

Findings that are real but not blocking do not belong in the verdict paragraph where they will be
lost. File them with `/he:add-issue` so they survive the merge.

Fix nothing on your own initiative. Show the list, let the user pick what to fix now, and fix
only that.

$ARGUMENTS
