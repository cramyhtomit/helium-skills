# CLAUDE.md house style

The built-in `/init` produces a competent description of the codebase. That's the raw
material, not the deliverable. Rework it into the shape below.

## The governing idea: index, not documentation

`CLAUDE.md` is loaded into **every** session in this repo. Every line is paid for on every
turn, whether or not it's relevant to the task at hand. So the file's job is to make an agent
*correct and oriented*, then point elsewhere for depth.

Anything longer than a paragraph moves into `project_architecture/` (or `docs/`) and gets
linked. The rule of thumb: if an agent only needs it when the work actually touches that area,
it does not belong inline.

Open with the framing so future agents maintain it that way:

```markdown
# CLAUDE.md

Project memory for this repo. **This file is an index, not the documentation.** Each section
below is a one-paragraph summary plus a link into `project_architecture/`, where the full
explanation lives. Read the summary; open the linked file only when the work actually touches
that area.
```

## Required sections

### User Preference

Carry this forward verbatim unless the user changes it:

```markdown
## User Preference:
Explain things in plain, simple English. Avoid jargon-dense sentences. When you use a
technical term (predicate, idempotent, closure, etc.), define it in a few plain words right
after using it, or just use the plain phrase instead of the term. Assume junior-dev level —
spell things out rather than compressing everything into dense technical sentences.
```

### Hard rules

The highest-value section in the file, and the one `/init` will never produce on its own.

A hard rule is a constraint where **violating it is destructive or silently wrong** — the
damage isn't a failed build, it's corrupted data or a bug nobody notices for weeks. Not style
preferences, not "prefer X over Y". If breaking it produces a loud error, it isn't a hard
rule; the error already teaches the lesson.

Number them, state each as an imperative, and give just enough *why* to make the rule stick:

```markdown
## Hard rules

Violating these is destructive or silently wrong.

1. **Before doing any change:**
   - Always branch off `main` before making changes — never commit directly to `main`.
   - Never merge branches — merging is done manually after review.
   - Commit only to the current feature branch; write commit messages describing what the
     branch does. Do not add a co-author.
2. **Never hard-delete** from `<tables>`; read paths must filter `is_deleted = 0`.
3. **Never edit migration `001`.** Add a new numbered file.
```

Rule 1 is the git workflow and is **not optional** — the rest of this skill set assumes it.
Every other rule comes from the codebase and must be verified by reading it. Real examples of
the kind of thing worth finding: a column that's `GENERATED` and must never be seeded by an
`UPDATE`; an upsert key that's mutable and must never be matched on; a cursor that must never
advance on a run with any failure; a value where `NULL` and `0` mean genuinely different
things and must not be collapsed.

Where a rule has a subtle second half, say so explicitly — the half that's easy to miss is
where the bug lives.

### Domain glossary

The nouns the codebase uses, and their hierarchy. Joining or grouping at the wrong level of
that hierarchy is a real bug, which is why this earns space in an index file.

### Architecture and commands

One paragraph per area: what each directory is responsible for, and why the separations exist.
Then the verified commands — install, run, test, lint, migrate. Verify each against
`package.json` / `pyproject.toml` / `Makefile` / CI config. An unverified command in
`CLAUDE.md` gets run by an agent and fails confusingly.

## Finally

Add a pointer to the workflow itself, so an agent landing in the repo finds it:

```markdown
## Issues and features

Tracked in-repo, not in an external tracker. See `issues/__issue_tracker.md` and
`features/__features_tracker.md` — each tracker's "Instructions for agents" section is
authoritative for how to work an item.
```
