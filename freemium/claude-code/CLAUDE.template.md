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

## Plan first, then align with the docs

For anything non-trivial, work in **plan mode**. After you produce a plan, **re-read the relevant docs and revise the plan to align with them** before writing code. Do not start editing until the plan matches the documented conventions.

## Interview me when it's unclear

For complex or under-specified work, **interview me first**: produce a detailed list of the decisions I need to make (data shapes, edge cases, naming, trade-offs), wait for my answers, then plan.

## Conventions to honor (from the docs)

- **Feature-first** structure; one module per feature.
- **One artifact per file**; follow the file/naming conventions in the docs.
- Service methods return the shared **response envelope** (`ResponseBase`).
- **No hardcoded** configurable values — read from config.
