# Driving Claude Code

How to actually *use* an AI coding agent (Claude Code) against this blueprint so it produces code that matches the documented architecture instead of inventing its own. These are working habits, not theory.

The single most important idea: **the docs in this repo are the source of truth, and you make the agent check its work against them.** A plan that "aligns with the documented app design/architecture" is the goal of almost every prompt.

## Contents

- [prompting.md](prompting.md) — how to write prompts: one bullet per intent, the plan-mode review loop, and the "interview me" move for unclear work.
- [skills.md](skills.md) — usage examples for **skills** (reusable, named capabilities the agent can invoke).
- [commands.md](commands.md) — usage examples for **slash commands** (custom and built-in shortcuts).

> These are usage examples, not a manual of every flag. Adapt them to your own repo and your own design docs.
