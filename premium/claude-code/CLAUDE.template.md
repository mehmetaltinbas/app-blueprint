<!--
  CLAUDE.template.md — copy this into your repo as `CLAUDE.md` (repo root, or per-app).
  Claude Code reads CLAUDE.md automatically every session, so these rules apply to every
  prompt without you retyping them.

  Before using, replace these placeholders, then delete this comment:
    <path/to/docs>   where you put the App Blueprint docs in your repo (e.g. `docs/`, `architecture/`)
    <your-stack>     your chosen stack folder (e.g. `typescript-nestjs`, `php-laravel`, `kotlin-xml`)
  Then delete any bullet under "Conventions to honor" that doesn't apply to your stack.
-->

# Project rules for Claude Code

## Source of truth

The architecture & design conventions in `<path/to/docs>` are the source of truth for how this codebase is built. **The rules in this file are a condensed checklist — the full rationale, code examples, and exceptions live in those docs.** Before changing structure (or whenever a rule below is unclear), open the relevant doc and match it instead of inventing a new pattern.

Key entry points — read these for the deeper "why" and "how to apply":
- Backend conventions: `<path/to/docs>/api/<your-stack>/`
- Frontend conventions: `<path/to/docs>/web-ui/` and/or `<path/to/docs>/mobile-ui/<your-stack>/`
- The shared API contract / single sources of truth: `<path/to/docs>/shared/`

## Plan first, then align with the docs

For anything non-trivial, work in **plan mode**. After you produce a plan, **re-read the relevant docs and revise the plan to align with them** before writing code. Call out which doc each step satisfies. Do not start editing until the plan matches the documented conventions.

## Never make consequential decisions alone

Implementation details (names, where a helper lives, how to wire a loop) are yours to decide. But a **consequential decision** — anything that shapes the architecture, the data model, the public API/contract, scope, money, security, or UX — is **mine** to make.

When you hit one: **stop, list the options with their trade-offs, and ask me.** Do not pick a default and continue. If you're unsure whether a decision is consequential, treat it as if it is and ask.

For complex or under-specified work, **interview me first**: produce a detailed list of the decisions I need to make (data shapes, edge cases, naming, trade-offs), wait for my answers, then plan.

## Finish with a smoke-test checklist

At the end of an implementation, give me a **short, high-level smoke-test checklist** — the handful of things to click, run, or hit to confirm it works end to end. Critical happy path first, then the one or two edge cases most likely to break. Keep it high level, not a detailed QA script.

## Conventions to honor (from the docs)

- **Feature-first** structure; one module/package per feature.
- **One artifact per file**; the file/naming conventions in `<path/to/docs>/.../file-conventions.md`.
- Service methods return the shared **response envelope** (`ResponseBase`).
- **No hardcoded** currencies/locales/URLs/secrets — read from config.
- Reuse the **shared module** instead of hand-rolling; if shared behavior is missing, extend the shared artifact.
- The **API contract** has one home — never redefine a request/response shape in an app.

> Each rule above is condensed. Open the matching doc under `<path/to/docs>` for its full why, examples, and exceptions before applying it.
