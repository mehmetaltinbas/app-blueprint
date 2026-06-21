# Prompting

How to write prompts for Claude Code so it does what you mean and stays inside the documented architecture. Three habits carry most of the weight: **bullet-per-intent**, the **plan-mode review loop**, and the **interview** move.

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

## Quick reference

| Situation | Move |
| --- | --- |
| Several things to do at once | One bullet per intent, each concrete |
| Any non-trivial change | Plan mode → "align with documented architecture" → accept |
| Goal not fully decided | "make me a detailed interview about this…" first |
| Accepting a prior suggestion | Quote it verbatim with `onto: "…"` |
| Reporting a bug | Give the symptom + a real id/file/sample |
