# Driving Claude Code

How to actually *use* an AI coding agent (Claude Code) against this blueprint so it produces code that matches the documented architecture instead of inventing its own. These are working habits, not theory.

The single most important idea: **the docs in this repo are the source of truth, and you make the agent check its work against them.** A plan that "aligns with the documented app design/architecture" is the goal of almost every prompt.

## Contents

- [prompting.md](prompting.md) — how to write prompts: one bullet per intent, the plan-mode review loop, the "interview me" move, plus two guardrails — never let the agent decide alone, and end with a smoke-test checklist.
- [skills.md](skills.md) — usage examples for **skills** (reusable, named capabilities the agent can invoke).
- [commands.md](commands.md) — usage examples for **slash commands** (custom and built-in shortcuts), including `/smoke` and the standing decision guardrail.
- [CLAUDE.template.md](CLAUDE.template.md) — a **ready-to-copy `CLAUDE.md`** for your repo that encodes all of the above (point the agent at the docs, plan-then-align, never decide alone, end with a smoke test). Rename to `CLAUDE.md`, fill in your paths.

## Using the CLAUDE.md template

[`CLAUDE.template.md`](CLAUDE.template.md) is the fastest way to make every habit here automatic — `CLAUDE.md` is read by the agent on every session, so the rules apply without you typing them.

1. Copy it into your repo as `CLAUDE.md` (repo root, or one per app).
2. Replace its placeholders:
   - `<path/to/docs>` — where you put these docs in your repo (e.g. `docs/`, `architecture/`).
   - `<your-stack>` — your chosen stack folder (e.g. `typescript-nestjs`, `kotlin-xml`).
3. Delete any "Conventions to honor" bullet that doesn't apply to your stack, and delete the top comment.

That's it — the agent now plans against your docs, refuses to make consequential decisions alone, and ends with a smoke-test checklist by default.

> These are usage examples, not a manual of every flag. Adapt them to your own repo and your own design docs.
