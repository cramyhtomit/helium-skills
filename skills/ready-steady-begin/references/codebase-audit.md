# Initial codebase audit

Run once, when adopting an existing handwritten codebase. The goal is a short list of **real,
verified** problems worth filing as issues — not a lint report, and not a wish list.

## What qualifies

A finding earns an issue file only if you can name the file and line, describe what goes
wrong, and say who it hurts. Search these categories:

- **Correctness** — logic that is wrong for some real input. Off-by-one, a guard that fails
  open, a comparison that misses a case, a race between a check and the action it guards.
- **Silent failure** — errors swallowed by a bare `except`/`catch`, a fallback that hides a
  misconfiguration, a code path that logs nothing and returns a default. These are worth more
  than they look: they're bugs that will never report themselves.
- **Security** — secrets in the repo or in defaults, services bound to every interface,
  missing transport security on something carrying real credentials, unescaped input reaching
  a query or template, missing standard response headers.
- **Data** — unbounded growth with no retention policy, PII written somewhere it shouldn't
  persist, deletes with no recovery path.
- **Performance** — work repeated per-request that should happen per-run, an index defeated
  by a function wrapped around the indexed column, an N+1, a bundle that ships everything to
  paint one screen.
- **Drift** — a docstring, comment, or test that contradicts the code. Resolve which side is
  right *in the issue*; often the code is correct and the docs are stale, which makes this an
  `amended_` issue rather than a `fixed_` one.
- **Duplication** — near-identical modules that must now be maintained in parallel. Quantify
  it (how many files, how many lines, how similar) or leave it out.
- **Test coverage** — file this only where the *consequence* is high: auth, permissions,
  state invariants, money, data writes. "Coverage is low" on its own is not an issue.
- **Dead code** — verify with a repo-wide grep that nothing references it. Split into
  "provably unreferenced" and "needs a human to confirm nothing calls this by hand" — the
  second kind needs the `**Discuss with the user before implementing:**` line.

## What does not qualify

- Anything you have not opened and read. No exceptions — verify to a line number.
- Style, formatting, or naming that a linter or formatter owns.
- "Consider migrating to <framework>." That's a feature, and not one you propose unprompted.
- Speculation about load or scale nobody has hit.
- Deliberate design choices you happen to disagree with. If the code is consistent about it,
  it's a decision, not a defect — ask before filing.

## Method

1. Read broadly first — entry points, config, auth, data access, error handling. Depth over
   breadth beats a shallow pass over every file.
2. Grep for the usual tells: bare exception handlers, `TODO`/`FIXME`/`XXX`, hardcoded
   credentials and default passwords, `0.0.0.0`, string-built queries, disabled TLS or
   certificate checks, commented-out blocks.
3. Confirm each candidate by opening it. Discard anything that doesn't survive.
4. Note relationships between findings. Two issues touching the same logic should say so — a
   `## Notes` entry at the bottom of the tracker ("read both before starting either; one may
   supersede the other") is exactly what that section is for.
5. Check recent git history before filing. A finding may already be fixed on a branch or in a
   commit newer than the code you read.

## Presenting it

Show the user a numbered list — title plus one line each, grouped by category, most serious
first. Ask which to file. Expect to be cut down; that's the point of asking.

Then write each approved finding as a full issue file per
[file-formats.md](file-formats.md), and add its tracker row. Every file in the sweep shares
one timestamp.
