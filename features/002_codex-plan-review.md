# Feature: Codex support and feature plan review

## Date Planned
December 6, 2026 - 11:10

## Purpose
Use the same Helium workflows in Codex and Claude Code and give users a chance to
challenge, comment on, and approve feature plans before implementation.

## Plan
Keep one copy of each workflow under `skills/`. Update feature filing and implementation
and add a review skill that works through inline comments.

## How to Implement
Add Codex plugin and marketplace manifests pointing at the shared skills. Keep Helium's
existing tracker and filenames. Make bootstrap write project instructions that both
clients can follow. Require explicit confirmation before filing and explicit approval
before implementing a plan with the comment Legend.

## TDD Approach (Red-Green)
1. Verify the previous tree lacks a Codex marketplace and a plan review skill.
2. Install the updated plugin in isolated Codex settings and check that the three
   workflows are packaged. Validate the Claude Code manifests and skills.
3. Check that the feature tracker instructions and plan template agree about comments
   and approval. Review the branch before merging.
