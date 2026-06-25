# Commands

A **slash command** is a shortcut you type to trigger an action — built-in ones the tool ships with, and custom ones you define for your repo. Custom commands live as markdown files in `.claude/commands/<name>.md`; the file body is the prompt the command expands into. Use commands to turn a prompt you run constantly into a single token.

## Skill vs. command

- A **command** is a saved *prompt* — text that expands and runs. Great for "the thing I always type."
- A **skill** is a packaged *capability* with its own trigger conditions and steps. Great for "the procedure we always follow."

They overlap; when in doubt, start with a command (it's just a markdown file) and graduate to a skill if it grows steps and conditions.

## Usage examples

### A command that runs the review loop

Create `.claude/commands/align.md`:

```md
Review the current plan or diff against the documented architecture in
`api/`, `ui/`, and `shared/`. For each rule it breaks, name the doc and the
fix. Cover: module-model ownership, file conventions, the ResponseBase
envelope, injection-token Symbols, design tokens, and the shared API contract.
```

Then, in plan mode, after the agent proposes a plan:

```
/align
```

This is the [plan-mode review loop](prompting.md#the-plan-mode-review-loop) as one keystroke.

### A command that opens an interview

Create `.claude/commands/interview.md`:

```md
Before doing anything, make me a detailed interview about this task covering
every decision I need to make: data shapes, edge cases, naming, and trade-offs.
Ask one numbered question at a time's worth of bullets; wait for my answers.
```

Then:

```
/interview add saved-payment-methods to checkout
```

### A command for the smoke-test checklist

Create `.claude/commands/smoke.md`:

```md
The implementation is done. Give me a SHORT, high-level smoke-test checklist —
the handful of things to click, run, or hit to confirm it works end to end.
Keep it to quick "does it work?" checks, not detailed test cases or QA scripts.
List the critical happy path first, then the one or two edge cases most likely
to break.
```

Then, after the agent finishes building:

```
/smoke
```

This is the ["end with a smoke-test checklist" habit](prompting.md#end-with-a-smoke-test-checklist) as one keystroke. To run it automatically on every implementation, put the same instruction in `CLAUDE.md` instead of (or as well as) the command.

### A standing guardrail, not a command

Some rules should hold on *every* prompt without you typing anything — put those in `CLAUDE.md`, the file the agent always reads, rather than a slash command. The key one for this blueprint:

```md
Never make a consequential decision (architecture, data model, public
contract, scope, security, UX) unilaterally. When you hit one, stop and list
the options with trade-offs and ask me — do not pick a default and continue.
```

See [Never let the agent decide alone](prompting.md#never-let-the-agent-decide-alone).

### Built-in commands you'll reach for

- **Plan mode** — propose changes without editing, so you can review and run the alignment loop first. (Toggle it on, describe the work, review the plan.)
- A **review** command — review the current diff for bugs and cleanups.
- A **commit** command — stage and write a commit message in your repo's style.

## Writing your own command

```
.claude/commands/<name>.md     # the body is the prompt the command runs
```

- Name it after the verb you'd type (`/align`, `/interview`, `/ship`).
- Keep the body a clear instruction — the same crisp, imperative voice the convention docs in this repo use.
- Parameterize by just typing arguments after the command; reference them in the body as the task at hand.

> Rule of thumb: a prompt you've typed three times is a command. A procedure with conditions and several steps is a [skill](skills.md).
