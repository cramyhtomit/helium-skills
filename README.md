# claude-skills

A workflow for working a codebase with Claude Code — whether it's a brand-new project or a
handwritten one being adopted. Issues and features are tracked **in the repo itself**, as
markdown files, with no external tracker.

## The idea

Filing work and doing work are separate runs.

```
/ready-steady-begin      ← once per repo: CLAUDE.md, issues/, features/

  /add-issue    ──────►  issues/<slug>_<TS>.md    ──────►  /fix-issues
  /add-feature  ──────►  features/plan_<slug>_<TS>.md ──►  /implement-features
     (producer)              (the record)                    (consumer)
```

The producer interviews you while the problem is fresh and writes a file concrete enough to
be executed cold. The consumer picks it up later with a clean context. The file in between is
the handoff — which is why the producers refuse to start work, and the consumers refuse to
pick an item without asking you.

Each tracker file carries its own "Instructions for agents" section. That's deliberate: the
instructions live *in the repo being worked*, so they travel with it and apply even to an
agent that never loaded any of these skills.

## Skills

**User-invoked** — type the slash command:

| Command | Does |
|---|---|
| `/ready-steady-begin` | Bootstraps a repo: scans it, writes `CLAUDE.md` via `/init`, creates `issues/` and `features/` with trackers. On an existing codebase, also audits it and offers to file what it finds. Run once. |
| `/add-issue` | Interviews you about a bug, verifies it against the code, files it. Does not fix it. |
| `/fix-issues` | Shows open issues, you pick one, it fixes and closes it out. |
| `/add-feature` | Interviews you about a feature, branches, files the plan. Does not build it. |
| `/implement-features` | Shows planned features, you pick one, it builds and closes it out. |

**Agent-invoked** — fires on its own:

| Skill | Fires when |
|---|---|
| `tracker-conventions` | Working in any repo containing the trackers. Enforces branch-first, no-co-author, and file-it-before-doing-it even when you didn't type a command. |

## Install

Symlinked into `~/.claude/skills/`, so they're available in every project and edits here take
effect immediately:

```bash
mkdir -p ~/.claude/skills
for s in skills/*/; do ln -sfn "$PWD/$s" ~/.claude/skills/; done
```

To remove: `rm ~/.claude/skills/<name>`.

## Conventions these skills enforce

- **Branch before every change.** Never commit to `main`; never merge (merges are manual,
  after review).
- **No `Co-Authored-By` trailer** on commits. Deliberate, and it overrides the default.
- **Real timestamps, from `date`.** Every file carries the moment it was filed, in the
  filename (`YYYY-MM-DD_HH-MM`) and in its date section (`Month D, YYYY - HH:MM`).
- **Rename on resolution.** A resolved file gains a status prefix (`fixed_`, `amended_`,
  `wontfix_` / `built_`, `amended_`, `wontbuild_`) and its timestamp is replaced with the
  resolution time. The tracker row's status and link move with it.
- **Never pick the work yourself.** The user chooses which item to work.
- **TDD.** Every issue and feature file carries a red-green section, written at filing time.

## Layout

```
skills/
├── ready-steady-begin/
│   ├── SKILL.md
│   └── references/
│       ├── issue-tracker-template.md      # copied into target repos verbatim
│       ├── features-tracker-template.md   # copied into target repos verbatim
│       ├── file-formats.md                # naming, timestamps, file structure
│       ├── claude-md-guide.md             # house style: index-not-docs, hard rules
│       └── codebase-audit.md              # what qualifies as a seeded issue
├── add-issue/SKILL.md
├── add-feature/SKILL.md
├── fix-issues/SKILL.md
├── implement-features/SKILL.md
└── tracker-conventions/SKILL.md

reference command/    # the original .claude/commands these were derived from
```
