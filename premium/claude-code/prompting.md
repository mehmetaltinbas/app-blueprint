# Prompting

How to write prompts for Claude Code so it does what you mean and stays inside the documented architecture. Three habits carry most of the weight — **bullet-per-intent**, the **plan-mode review loop**, and the **interview** move — plus two guardrails: **never let the agent decide alone**, and **end with a smoke-test checklist**.

## One bullet per thing you want done

### The habit

Write a bullet point for every distinct thing you want the agent to do — a fix, a question, a feature, a follow-up — in the same message. Each bullet is concrete and self-contained: it names the symptom, the file or id, or quotes the exact prior suggestion you're accepting.

### Why

- The agent can work through a list deterministically instead of guessing which of several intentions to prioritize.
- Concrete bullets (real ids, exact quotes, observed symptoms) remove ambiguity — the agent doesn't have to reverse-engineer what you saw.
- Mixed asks (a feature + a bug + a question) stay separated, so answers don't blur together.

### Example

A real multi-intent message — note each bullet is a different *kind* of ask (accept a proposal, debug, fix a visual bug), each pinned to specifics:

```
- onto: "If you'd rather the textarea hide the token and show a removable
  thumbnail chip strip instead — a truer 'attachment' UI" — yes please implement it
- why are there 2 images uploading to storage even though I uploaded 1?
  sample: e21349f5-...-...webp and e21349f5-..._thumb.webp
- the image I uploaded to the editor takes 1 full row with no text beside it,
  but it isn't centered in there. it should be centered
```

What makes these good: the first **quotes the exact prior suggestion** it's accepting; the second **gives concrete sample filenames** so the agent can trace the duplicate; the third **describes the observed vs. expected state** precisely.

## The plan-mode review loop

### The habit

For anything non-trivial, prompt in **plan mode** first. After the agent produces a plan, don't accept it yet — send one line:

```
ensure this plan aligns with documented app design/architecture
```

The agent re-reads the design/architecture docs and returns a **revised plan**. Read the revision, confirm it's right, *then* accept edits.

### Why

- The first plan reflects the agent's defaults; the revision pass forces it to reconcile with *your* documented conventions (module ownership, file conventions, response envelopes, design tokens, the shared contract, …).
- You catch architectural drift **before** any code is written, when it's free to fix — not in review after twenty files changed.
- It turns the docs in this repo into an active gate, not shelfware.

### How to apply

1. Enter plan mode and describe the work (bullets, per above).
2. Read the plan.
3. Reply: `ensure this plan aligns with documented app design/architecture`.
4. Read the revised plan end to end. If it still misses something, point at the specific doc/rule.
5. Accept edits only once the plan is right.

## "Interview me" for unclear work

### The habit

When the task is complex and you don't yet know all the decisions — or you're not sure *you* have thought of them — ask the agent to interview you:

```
make me a detailed interview about this for the decisions that I need to make
```

### Why

- It surfaces the decisions you'd otherwise discover halfway through implementation (and have to redo).
- The agent often knows the *shape* of the decision space better than a blank prompt does — it asks about edge cases, data shapes, and trade-offs you hadn't framed.
- You end up with a crisp spec to feed back into plan mode, instead of a vague prompt that produces a vague result.

### How to apply

1. Describe the rough goal and ask for the detailed interview.
2. Answer the questions (bullets again).
3. Feed your answers into the plan-mode review loop above.

## Never let the agent decide alone

### The guardrail

The agent works through *implementation* decisions on its own — variable names, where a helper lives, how to wire a loop. But a **consequential decision** — anything that shapes the architecture, the data model, the public API/contract, scope, money, security, or UX — is **yours to make**. The agent must **stop and interview you** when it hits one, not pick a default and move on.

The "interview me" move above is for when *you* already know it's unclear. This guardrail is the standing rule that makes the *agent* surface the forks *you* might not have spotted.

### Why

- A silent default on a consequential fork is the most expensive kind of rework — it's woven through many files before you notice.
- The agent is good at *finding* the decision points; it's not the one who should *resolve* them. Keep the judgment with the person who owns the product.

### How to apply

- State it up front (and in `CLAUDE.md` so it's standing): *"Never make a consequential decision unilaterally — list the options with trade-offs and ask me first."*
- In the plan-mode review, scan the plan for **silent assumptions** ("it picked X without asking") and push back: *"you assumed X — give me the options instead."*
- When the agent does ask, answer in bullets, then feed it back through the plan-mode loop.

## End with a smoke-test checklist

### The habit

After an implementation lands, have the agent produce a **short, high-level smoke-test checklist** — the handful of things to click, run, or hit to confirm the change actually works end to end. **Not** detailed test cases or step-by-step QA scripts; a quick "does it work?" list you can run in a minute.

### Why

- The fastest way to catch a broken happy-path before you move on, without writing (or reading) a full test plan.
- Keeping it high-level means you'll actually run it; a 30-step script gets skipped.

### How to apply

- Ask at the end: *"give me a short smoke-test checklist for what you just built — high level, not detailed."* Or run [`/smoke`](commands.md#a-command-for-the-smoke-test-checklist).
- To make it automatic, add the same instruction to `CLAUDE.md` so every implementation ends with the checklist.

## Quick reference

| Situation | Move |
| --- | --- |
| Several things to do at once | One bullet per intent, each concrete |
| Any non-trivial change | Plan mode → "align with documented architecture" → accept |
| Goal not fully decided | "make me a detailed interview about this…" first |
| A consequential decision appears | Stop and interview — never let the agent decide alone |
| Just finished an implementation | Ask for a short smoke-test checklist (`/smoke`) |
| Accepting a prior suggestion | Quote it verbatim with `onto: "…"` |
| Reporting a bug | Give the symptom + a real id/file/sample |
