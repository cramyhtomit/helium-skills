# Deploy recipe template

Copy this into `deploy.md` at the repo root and fill it from the interview. Keep one section per
environment. Commands go in as literal, runnable commands — no placeholders that a tired person
has to interpret at 2am.

---

```markdown
# Deploy

How this project gets released. `/he:deploy` reads this file and follows it exactly, so anything
wrong here is wrong in production.

## Target — production

| | |
|---|---|
| Host | `<ssh alias or user@host>` |
| Compose directory | `<absolute path on the host>` |
| Image | `<registry/name>` |
| Tag scheme | `<e.g. git short sha, or v1.2.3 — never only `latest`>` |
| Secrets | `<path to the env file on the host — never the values>` |

## Build and publish

```bash
<build command>
<push command>
```

## Migrations

Runs **<before | after>** the app swap, by `<command>`.

<One line on why: whether a window exists where the old app runs against the new schema, and
whether that is safe. If the project doesn't do expand-contract, say that brief downtime is
expected.>

## Release

```bash
<the exact commands, in order>
```

## Health check

```bash
<a command that exits non-zero when the deploy is bad>
```

Wait `<N>` seconds after the release before running it. Passing looks like `<what>`.

## Rollback

Previous version comes from `<the last successful row of the deploy log, confirmed against the
host>`.

```bash
<the exact rollback commands>
```

Then re-run the health check to prove the rollback worked.

## Deploy log

| When | Environment | Version | Outcome |
|---|---|---|---|
```

---

## Notes on filling it in

- **The tag scheme is the whole recipe's load-bearing choice.** If every release is `latest`,
  there is no previous version to go back to and the rollback section is fiction. Raise this
  during the interview rather than writing down a rollback that cannot work.
- **The health check must fail on a bad deploy.** A check that hits `/` and accepts any response
  passes while the API is returning 500s. Prefer an endpoint that touches the database.
- **The deploy log is append-only** and the last successful row is the rollback target. Rows get
  added by `/he:deploy` after each run, including failed ones — a failed deploy that left no
  trace is the one that gets repeated.
- **Secrets are referenced, never copied.** The path to the env file on the host belongs here.
  Its contents do not, and neither does anything from it.
