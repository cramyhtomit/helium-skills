# Feature: GitHub Actions deploy

## Date Planned
August 15, 2026 - 11:11

## Purpose

`/he:deploy` today runs a recorded recipe from a laptop over `ssh`. That means a deploy only
happens when someone is at a machine with the right key, the health check only runs if that
person waits for it, and the deploy log in `deploy.md` is only accurate if they remember to
commit it.

Moving the release to GitHub Actions makes the recipe run the same way every time, from a
merge rather than from a person. `/he:deploy` stops being the thing that deploys and becomes
the thing that records the recipe, watches the run, and owns the rollback.

## Plan

The recipe stays the source of truth — this is a change of *who runs it*, not *what runs*. The
same commands live in one place and are executed either by a person or by a workflow.

1. Extend `skills/deploy/references/deploy-recipe-template.md` with a `## CI` section: which
   workflow releases this project, which secrets it needs, and what triggers it.
2. Add a workflow template the skill can write into a target project —
   `.github/workflows/deploy.yml` — that builds the image, pushes it, runs migrations, releases,
   and runs the recipe's health check as a real job step that fails the run.
3. Split `/he:deploy` at the point where it currently runs commands:
   - **No CI configured** → today's behaviour, unchanged.
   - **CI configured** → confirm, push or dispatch, follow the run with `gh run watch`, report
     the outcome, and roll back from the laptop if the workflow failed after the swap.
4. Rollback stays runnable by hand. A rollback that requires CI to be healthy is not a rollback.
5. The deploy log keeps working: the workflow appends its row, or `/he:deploy` reconciles the
   log against the run history when it next executes.

## How to Implement

- `skills/deploy/references/deploy-recipe-template.md` — add the `## CI` section and a note on
  where secrets live (GitHub environment secrets, never the repo).
- `skills/deploy/references/deploy-workflow-template.yml` — new file, the workflow written into
  target projects.
- `skills/deploy/SKILL.md` — add the branch on whether CI is configured. Keep the file short;
  the CI path is a reference, not more inline steps.
- `skills/ready-steady-begin/references/heliumstack.md` — update the Deploy row once this is real.
- `CLAUDE.md` — the "Not built yet" note about manual deploys comes out.

Open question for the interview when this is built: whether the workflow deploys on merge to the
default branch automatically, or on an explicit tag. Automatic-on-merge conflicts with this
workflow's stance that nothing happens without the user choosing it.

## TDD Approach (Red-Green)

This is a skill change, so there is no unit test to write. The honest verification plan:

1. **Red** — in a scratch repository with a compose file and no CI, run `/he:deploy` and confirm
   it takes the existing laptop path and does not mention a workflow.
2. **Green** — add the generated `deploy.yml` and its secrets, run `/he:deploy` again, and
   confirm it detects CI, asks before dispatching, watches the run, and reports the real result.
3. **Rollback** — make the health check fail deliberately, and confirm the rollback runs from the
   laptop and that a row lands in the deploy log recording both the failure and the recovery.
