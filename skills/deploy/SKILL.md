---
name: deploy
description: Record a project's deploy recipe in deploy.md the first time, then run it — release, health check, and roll back if the check fails. Use when the user wants to deploy, ship, release, push to production or staging, check what version is live, or roll back a bad release.
---

# Deploy

A deploy is outward-facing and expensive to undo, so this skill runs on a written recipe rather
than on improvisation. The recipe is `deploy.md` at the repo root: a human-readable file the user
owns, holding the commands, the health check, the rollback, and a log of what was released when.

```bash
ls deploy.md
```

Exists → go to **Run a deploy**. Missing → go to **Record the recipe**, and record it before you
deploy anything.

---

## Record the recipe

Interview one question at a time, and **verify every answer against the repo** before writing it
down. A recipe assembled from what the user remembers is how a deploy fails at 2am. Read
`docker-compose.yml`, the `Dockerfile`, any CI config, and `~/.ssh/config` for the host alias.

What you need by the end:

- **Target** — host, ssh user, the directory the compose file lives in, and which environments
  exist (production, staging). Each environment gets its own section.
- **Build and publish** — image name, registry, and the tag scheme. "How do you know which image
  is which?" is the question that matters; `latest` alone makes rollback impossible, so if that
  is the current answer, say so plainly and propose immutable tags.
- **Release** — the exact commands, in order.
- **Migrations** — whether Alembic runs before or after the app swap, and who runs it. This is a
  real decision, not a detail: a migration that removes something the running app still uses
  breaks the site during the window between the two. Expand-contract avoids the window; if the
  project doesn't do that, record that brief downtime is expected.
- **Health check** — a command that exits non-zero when the deploy is bad, plus how long to wait
  before believing it. "Open it and look" is not a health check; push for a real endpoint.
- **Rollback** — the command, and where the previous version number comes from.
- **Secrets** — where they live on the host. Record the path, never the values.

Write `deploy.md` following
[references/deploy-recipe-template.md](references/deploy-recipe-template.md), commit it on a
branch, and show it to the user. Only then offer to run it.

---

## Run a deploy

**1. Read `deploy.md` in full.** It is authoritative. If it disagrees with what you remember
about this project, it wins — or it is stale and needs fixing first.

**2. Preflight.** Stop and report rather than pushing through any of these:

- Working tree dirty, or unpushed commits.
- Not on the default branch. This workflow never auto-merges, so a feature branch is by
  definition unreviewed — deploying it ships something nobody approved. Ask before continuing.
- Tests failing. Run the project's test command; a red suite is a stop, not a warning.
- A tracker item still `In Progress` that touches what you're about to ship.

**3. Record what is live now.** Get the running version off the target before replacing it — the
deploy log's last row is a claim, the host is the fact. This value is the rollback target, and
capturing it after the swap is too late.

**4. Confirm.** Show the user the exact commands you are about to run, the version going out, and
the version you would roll back to. Wait for a yes. Never deploy on inference.

**5. Release**, following the recipe's steps in order. If a step fails, stop there and go to
step 7 — a half-applied deploy is the state rollback exists for.

**6. Verify health** with the recipe's check, after the recipe's wait. Report the actual output,
not a summary of it.

**7. On failure, roll back.** Run the recorded rollback against the version from step 3, then
re-run the health check to prove the rollback worked. Report both the failure and the recovery.
A rollback you described but did not execute leaves the site broken.

**8. Log it.** Append a row to the `## Deploy log` table in `deploy.md` — the moment from
`date "+%B %-d, %Y - %H:%M"`, the version, the environment, and the outcome including rollbacks.
Commit it. The log is what the next deploy reads to find its rollback target.

---

## After a bad deploy

File what went wrong as an issue with `/he:add-issue`, whether or not the rollback saved it. A
deploy failure that only exists in a chat log teaches nobody, and the same recipe will fail the
same way next month.

If the recipe itself was wrong, fixing `deploy.md` is part of that issue, not a separate errand.

$ARGUMENTS
