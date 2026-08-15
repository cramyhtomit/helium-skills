# HeliumStack

A named default stack, so `/he:ready-steady-begin` can open the stack question with a concrete
proposal instead of interviewing from zero.

**It is a suggestion, never an assumption.** Offer it, let the user take it, replace it, or
take half of it. Whatever they actually confirm is what gets written into their `CLAUDE.md` —
not this page.

## The stack

| Layer | Choice | Test runner |
|---|---|---|
| Mobile | React Native + Expo | Jest + React Native Testing Library |
| Web | React + Vite, single-page app | Vitest |
| API | FastAPI | pytest |
| Database | MySQL, schema changed only through Alembic revisions | pytest against a real MySQL |
| Runtime | Docker + compose | — |
| Hosting | Self-managed VPS | — |
| Deploy | `ssh` + `docker compose pull && docker compose up -d` | — |

## What each layer implies

Detail worth capturing in the project's `CLAUDE.md`, because an agent that guesses these wrong
writes plausible code that doesn't run here.

- **Expo** — the app on someone's phone is a version you cannot force-update. That single fact
  drives the API's compatibility rules; see the `api-contract-guard` skill.
- **Vite SPA** — ships from the same deploy as the API, so web and API can change together in
  one commit. Mobile cannot. Do not let the web case set the rule for both.
- **FastAPI** — the Pydantic response models *are* the public contract. Changing one is an API
  change even when no route signature moved.
- **MySQL + Alembic** — every schema change is a revision, and MySQL does not roll DDL back on
  failure. See the `db-migration-guard` skill for what that costs.
- **Docker compose** — the deployable unit is an image tag, which means the rollback is also an
  image tag. Record the one currently running before replacing it.
- **VPS over `ssh`** — there is no platform doing health checks or automatic rollback for you.
  Both belong in the project's `deploy.md`, written by hand. GitHub Actions is wanted here and
  not yet built; until it is, deploys are a person running `/he:deploy`.

## Using this in the interview

1. **Existing codebase** — do not offer this at all. Detect the real stack by reading
   `package.json`, `pyproject.toml`, `docker-compose.yml`, and the CI config, then confirm what
   you found. A project that already made these choices does not need a proposal.
2. **Greenfield** — show the table and ask which layers apply. A repo that is API-only takes
   three rows and ignores the rest.
3. **Confirm the test commands by running them**, once anything exists to run. A test command
   recorded from this page and never executed is the first thing to be wrong.
4. Write the confirmed answers into the project's `CLAUDE.md`, as its own choices. Do not link
   back to this file — it belongs to the plugin, not to their repo.
