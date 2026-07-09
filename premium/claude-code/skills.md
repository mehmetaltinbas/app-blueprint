# Skills

A **skill** is a named, reusable capability you hand the agent — a packaged set of instructions (and sometimes scripts) it loads on demand and follows. Skills live in `.claude/skills/<name>/` in your repo (or come bundled) and run two ways: **invoke by name** (`/<name>`), or let the agent **trigger it automatically** from the skill's description when your request matches. Use skills to make a repeatable procedure one word — or zero — instead of a paragraph you retype.

## When to make a skill

### Rule

Turn the *same* multi-step instruction into a skill when it recurs — "check this against our architecture", "interview me before you build", "give me a smoke test". One-off asks stay as prompts; recurring procedures become skills.

### Why

- A skill captures the procedure once, so every run is consistent — no drift between how you described it last week and this week.
- It keeps your prompts short — or empty: with a sharp description, the agent triggers the skill itself.
- It's shareable — everyone on the repo (and the agent) uses the same procedure.

## The three skills for this blueprint

These package the habits from [prompting.md](prompting.md) so you don't retype them — and, with a sharp description, they trigger automatically at the right moment.

### The `align` skill

Instructions along the lines of: *"read the relevant docs under `<path/to/docs>` and check the current plan or diff against them — module ownership, file conventions, the response envelope, design tokens, the shared contract — then report each violation with the doc it breaks and the fix."* This is the [plan-mode review loop](prompting.md#the-plan-mode-review-loop) as a skill: invoke `/align` after a plan, or let it trigger when you say "align this with the documented architecture".

### The `interview` skill

*"Before implementing, interview me in detail about every decision the task needs — data shapes, edge cases, naming, trade-offs, scope — and wait for my answers."* The ["interview me" move](prompting.md#interview-me-for-unclear-work) as a skill. Triggers on an under-specified task, or when you say "ask me questions first".

### The `smoke` skill

*"After an implementation, produce a short, high-level smoke-test checklist — the handful of things to click, run, or hit to confirm it works end to end. Not a detailed QA script."* The [end-with-a-smoke-test habit](prompting.md#end-with-a-smoke-test-checklist) as a skill. Triggers when work finishes, or when you ask how to verify it.

## A standing rule belongs in `CLAUDE.md`, not a skill

Some rules should hold on *every* prompt without you invoking anything — put those in `CLAUDE.md` (the file the agent always reads), not a skill. The key one for this blueprint:

```md
Never make a consequential decision (architecture, data model, public
contract, scope, security, UX) unilaterally. When you hit one, stop, list the
options with trade-offs, and ask me — don't pick a default and continue.
```

See [Never let the agent decide alone](prompting.md#never-let-the-agent-decide-alone). The [`CLAUDE.template.md`](CLAUDE.template.md) already includes this.

## Built-in / bundled skills you'll also use

- A **commit-message** skill — generates messages in your repo's style.
- A **run / verify** skill — launches the app or verifies a change actually works, the way this project does it.
- A **code-review** skill — reviews the current diff at a chosen depth (e.g. `/code-review high`).

## Writing your own skill

A skill is a folder with a markdown file describing *when* to use it and *what* to do:

```
.claude/skills/<name>/
  SKILL.md          # name, description (when to trigger), and the ordered steps
  (optional scripts/assets the steps reference)
```

Keep the **description** sharp — it's what decides whether the skill triggers for a given request. Keep the **steps** explicit and ordered, the same Rule → Why → How voice as the convention docs in this repo.

> Rule of thumb: if you've explained the same procedure to the agent twice, make it a skill the third time.
