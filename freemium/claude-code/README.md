# Driving Claude Code

How to actually *use* an AI coding agent (Claude Code) so it produces code that matches your documented architecture instead of inventing its own. These are working habits, not theory.

The single most important idea: **your design docs are the source of truth, and you make the agent check its work against them.** A plan that "aligns with the documented app design/architecture" is the goal of almost every prompt.

## Contents

- [prompting.md](prompting.md) — how to write prompts: one bullet per intent, the plan-mode review loop, and the "interview me" move for unclear work.
- [CLAUDE.template.md](CLAUDE.template.md) — a **ready-to-copy `CLAUDE.md`** for your repo (point the agent at the docs, plan-then-align, interview when unclear). Rename to `CLAUDE.md`, fill in your paths.

## Using the CLAUDE.md template

[`CLAUDE.template.md`](CLAUDE.template.md) is the fastest way to make these habits automatic — `CLAUDE.md` is read by the agent on every session, so the rules apply without you typing them.

1. Copy it into your repo as `CLAUDE.md` (repo root, or one per app).
2. Replace its placeholders:
   - `<path/to/docs>` — where you put these docs in your repo (e.g. `docs/`, `architecture/`).
   - `<your-stack>` — your chosen stack folder (e.g. `typescript-nestjs`, `kotlin-xml`).
3. Delete any "Conventions to honor" bullet that doesn't apply, and delete the top comment.

> These are usage examples, not a manual of every flag. Adapt them to your own repo and your own design docs.
