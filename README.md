# app-blueprint

Architecture and design docs for AI-assisted code generation — a stack-tailored set of conventions that make AI coding agents (and teammates) produce consistent, idiomatic code across your backend and frontend(s). **Topology-agnostic**: the rules hold whether your apps live in one monorepo, in separate repos, or as a single combined app. Packaged in two editions.

## Editions

### Full edition — [`premium/`](premium/)

- [docs/api](premium/docs/api/README.md) — backend conventions (`apps/api`) for eight stacks (TypeScript + NestJS / Express / Next.js, Python + FastAPI, Java + Spring Boot, PHP + Laravel, Go + Gin, C# + ASP.NET Core): architecture, patterns, model/file/code conventions, testing.
- [docs/web-ui](premium/docs/web-ui/README.md) — web frontend conventions (`apps/web-ui`): principles, component/file conventions, the design system, responsiveness.
- [docs/mobile-ui](premium/docs/mobile-ui/README.md) — mobile frontend conventions (`apps/mobile-ui`) for five stacks (React Native, Kotlin/XML, Kotlin/Compose, Swift/SwiftUI, Flutter): the same principles in native-mobile idioms.
- [docs/shared](premium/docs/shared/README.md) — the shared module: the API-contract single source and other cross-app artifacts.
- [claude-code](premium/claude-code/README.md) — driving the agent: prompting habits, skills, and a copy-paste `CLAUDE.md`.

### Free edition — [`freemium/`](freemium/)

- [docs](freemium/docs/README.md) — foundational principles and file/code conventions (API in six stacks: NestJS, Express, Next.js, FastAPI, Spring Boot, Laravel; plus web & mobile UI).
- [claude-code](freemium/claude-code/README.md) — the core prompting habits.

## What the blueprint covers

The conventions are **independent of your repository topology** — they hold whether your apps live in one monorepo, in separate repos, or as a single combined app. For concreteness the docs use a common **(optional)** monorepo layout: each deployable app under `apps/`, with cross-app code in one `shared/` module.

```
apps/
  api/         backend — one module per feature (NestJS / Express / Spring Boot / Laravel)
  web-ui/      web frontend — component-based UI (Tailwind)
  mobile-ui/   mobile frontend — native or cross-platform (React Native, Compose, SwiftUI, Flutter, …)
shared/        cross-app code: the API contract (DTOs), enums, types, constants, utils
```

- **`apps/*`** are independent deployables that never import each other; anything two apps both need moves into `shared/`.
- **`shared/`** is the single source of truth for the **API contract** — define it once, consume it everywhere, so server and clients can't drift. Not using a monorepo? Host the contract as a published package or generated clients instead; the *one-definition* rule is what matters, not the folder layout.

> **Choosing a topology:** [docs/shared/topology.md](premium/docs/shared/topology.md) lays out four options — monorepo, separate repos + published package, separate repos + codegen, or a single combined app — with a decision table. The rest of the blueprint is identical across all four.

## Single source of truth

The whole blueprint is built around *one authoritative place per concern*, so nothing is defined twice and nothing can drift (links point to the full edition):

| Concern | Single source |
| --- | --- |
| API request/response contracts | `shared/` DTOs (see [docs/shared](premium/docs/shared/README.md)) |
| Cross-app enums, types, constants | `shared/` |
| Service response envelope | `ResponseBase` (per stack — see [api](premium/docs/api/README.md)) |
| Data access | the data-access seam (per stack — see [api](premium/docs/api/README.md)) |
| Visual values (color, spacing, type, z-index) | design tokens — web ([web-ui](premium/docs/web-ui/design-system/design-tokens.md)), mobile (per stack — see [mobile-ui](premium/docs/mobile-ui/README.md)) |
| Theme | the token value sets — web ([web-ui](premium/docs/web-ui/design-system/theming.md)), mobile ([mobile-ui](premium/docs/mobile-ui/README.md)) |
| User-facing copy | i18n keys — web ([web-ui](premium/docs/web-ui/architecture/i18n.md)), mobile ([mobile-ui](premium/docs/mobile-ui/README.md)) |

Each docs folder's `README.md` carries its own **Placeholders** legend (slots you replace with real names) and **Document structure** convention — read it first.
