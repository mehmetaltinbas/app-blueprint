# Skills

A **skill** is a named, reusable capability you can hand the agent — a packaged set of instructions (and sometimes scripts) that it loads on demand and follows. Skills live in `.claude/skills/<name>/` in your repo (or come bundled with plugins) and are invoked by name. Use them to make a repeatable workflow one word instead of a paragraph you re-type every time.

## When to use a skill vs. a prompt

### Rule

Reach for a skill when the *same* multi-step instruction recurs — "review the diff the way we review", "set up the app the way this project sets up", "write a commit message our way". One-off asks stay as prompts; recurring procedures become skills.

### Why

- A skill captures the procedure once, so every run is consistent — no drift between how you described it last week and this week.
- It keeps your prompts short: invoke the skill instead of re-explaining the steps.
- It's shareable — everyone on the repo (and the agent) uses the same procedure.

## Usage examples

### Invoke a skill by name

```
/code-review high
```

Runs the project's review skill at the given effort. The agent loads the skill's instructions and follows them, rather than improvising a review.

### A project skill that encodes *these* docs

A high-value skill for this blueprint is one that **enforces the documented conventions**. For example, a `align-architecture` skill whose instructions are: "read the relevant docs under `api/`, `ui/`, and `shared/`, then check the current diff against module-ownership, file-conventions, the response envelope, design tokens, and the shared-contract rules; report each violation with the doc it breaks."

```
/align-architecture
```

This is the plan-mode review loop from [prompting.md](prompting.md), packaged so you don't retype it.

### Built-in / bundled skills you'll use

- A **commit-message** skill — generates messages in your repo's style.
- A **run / verify** skill — launches the app or verifies a change actually works, the way this project does it.
- A **code-review** skill — reviews the current diff at a chosen depth.

## Writing your own skill (sketch)

A skill is a folder with a markdown file describing *when* to use it and *what* to do:

```
.claude/skills/<name>/
  SKILL.md          # name, description (when to trigger), and the steps to follow
  (optional scripts/assets the steps reference)
```

Keep the **description** sharp — it's what decides whether the skill triggers for a given request. Keep the **steps** explicit and ordered, the same way the convention docs in this repo are written (Rule → Why → How).

> Rule of thumb: if you've explained the same procedure to the agent twice, make it a skill the third time.
