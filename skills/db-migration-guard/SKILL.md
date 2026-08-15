---
name: db-migration-guard
description: Rules for safe Alembic schema changes — never edit an applied revision, treat autogenerate output as a draft, make downgrades real, and split destructive changes. Use automatically when creating, editing, or running an Alembic revision, when a file under migrations/versions changes, or when a model column is added, renamed, dropped, or retyped.
---

# Database migration guard

A migration is the one kind of change that can destroy data that no test covers and no revert
brings back. These rules apply whenever schema is changing, whether or not a slash command was
typed.

```bash
alembic current      # what the database has actually applied
alembic heads        # what the code expects
```

Run both before writing anything. If they disagree, understand why before adding to the pile.

## 1. An applied revision is history

Once a revision has run anywhere — production, staging, a teammate's machine, CI — it is no
longer yours to change. Editing it means databases that already ran the old version silently
diverge from ones that run the new, and nothing reports it.

**Fix forward with a new revision.** The only revision safe to edit is one you generated in this
session that has run nowhere.

## 2. Autogenerate writes a draft, not a migration

`--autogenerate` compares models to the database and guesses. Read every generated line and
expect to edit it. What it routinely gets wrong:

- **Renames look like drop + add.** That is not a rename, that is deleting a column and its data
  and creating an empty one beside it. Replace with `alter_column(..., new_column_name=...)`.
- **Server defaults and computed columns** are frequently missed or invented.
- **Type changes** come out as a bare `alter_column` with no thought given to whether existing
  rows survive the conversion.
- **Constraint and index names** get auto-generated names that differ from what is on the
  database, producing a downgrade that cannot find what it wants to drop.
- **Anything outside the metadata Alembic was told about** — other schemas, tables managed
  elsewhere — shows up as a drop. Never let a migration drop a table you did not add.

Never run a generated revision the same moment you generate it. Read it, edit it, then run it.

## 3. The downgrade must actually reverse

A `downgrade()` body of `pass` is a lie the file tells the next person. Write the real reversal.

When the change genuinely cannot be reversed — a dropped column's data is gone — say so in the
revision's docstring and raise in `downgrade()` with that reason. An honest refusal is safe; an
empty body that appears to succeed is not.

## 4. Destructive changes are three revisions, not one

Dropping a column, dropping a table, adding a `NOT NULL` column, or narrowing a type will fail or
lose data on a live database. Expand and contract instead:

1. **Expand** — add the new thing, nullable, alongside the old. Deploy.
2. **Backfill** — populate it, in its own revision, in batches if the table is large.
3. **Contract** — enforce the constraint and drop the old thing, only once nothing reads it.

Each step deploys separately. Collapsing them into one revision is what takes the site down
during the window where the running app and the new schema disagree.

Before any drop, prove nothing uses it: grep the API, the web client, and the mobile client for
the column name, not just the model.

## 5. One head, always

Two branches that each cut a revision produce two heads, and `alembic upgrade head` then fails or
picks one. Fix it by re-pointing the later revision's `down_revision` at the other, then checking
the two revisions do not touch the same object. `alembic merge` papers over the conflict without
resolving it — use it only when the branches are genuinely independent.

## 6. MySQL does not roll DDL back

Most MySQL DDL commits implicitly and cannot be undone by a failed transaction. A revision that
does four things and fails on the third leaves the first two applied and the version table
unmoved — so the next `upgrade` tries to redo them and fails differently.

**Keep each revision to one logical change.** On a large table, check whether the operation locks
it, and say so in the item's plan; "it ran fine locally" says nothing about a table with ten
million rows.

## 7. The revision is the record

Never fix a schema by hand on the server. A manual `ALTER` that no revision describes makes every
future migration a guess, and the divergence surfaces months later as a migration that fails only
in production.

If someone already did it, write the revision that matches reality and mark it applied
deliberately — do not pretend it never happened.
