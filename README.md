# app-blueprint

Architecture and design docs for AI-assisted code generation — a **monorepo blueprint** for building an application as a set of apps that share one source of truth. Packaged in two editions.

## Editions

### Full edition — [`premium/`](premium/)

- [docs/api](premium/docs/api/README.md) — backend conventions (`apps/api`): architecture, patterns, model/file/code conventions, testing.
- [docs/web-ui](premium/docs/web-ui/README.md) — web frontend conventions (`apps/web-ui`): principles, component/file conventions, the design system, responsiveness.
- [docs/mobile-ui](premium/docs/mobile-ui/README.md) — mobile frontend conventions (`apps/mobile-ui`, React Native): the same principles in native-mobile idioms (theme object, flex layout, navigation).
- [docs/shared](premium/docs/shared/README.md) — the shared module: the API-contract single source and other cross-app artifacts.
- [claude-code](premium/claude-code/README.md) — driving the agent: prompting habits, skills, and slash commands.

### Free edition — [`freemium/`](freemium/)

- [docs](freemium/docs/README.md) — foundational principles and file/code conventions (API in three stacks: NestJS, Next.js, FastAPI; plus UI).
- [claude-code](freemium/claude-code/README.md) — the core prompting habits.

## What the blueprint covers

One repository, with every deployable app under `apps/` and all cross-app code in a single `shared/` module:

```
apps/
  api/         backend — TypeScript + NestJS, one module per feature
  web-ui/      web frontend — component-based UI, styled with Tailwind CSS
  mobile-ui/   mobile frontend — component-based (React Native), consumes the same shared contracts
shared/        cross-app code: DTOs/contracts, enums, types, constants, pure utils
```

- **`apps/*`** are independent deployables. They never import each other; anything two apps both need moves down into `shared/`.
- **`shared/`** is the single source of truth for everything that crosses an app boundary — most importantly the **API contract** (request/response DTOs) that the backend serves and every client app calls. Define it once here, import it everywhere; the apps can never drift.

## Single source of truth

The whole blueprint is built around *one authoritative place per concern*, so nothing is defined twice and nothing can drift (links point to the full edition):

| Concern | Single source |
| --- | --- |
| API request/response contracts | `shared/` DTOs (see [docs/shared](premium/docs/shared/README.md)) |
| Cross-app enums, types, constants | `shared/` |
| Service response envelope | `ResponseBase` (see [code-conventions.md](premium/docs/api/architecture/code-conventions.md#responsebase)) |
| Data access | the `DB_MODELS_SYMBOL` provider (see [database-provider.md](premium/docs/api/architecture/database-provider.md)) |
| Visual values (color, spacing, type, z-index) | design tokens — web ([design-tokens.md](premium/docs/web-ui/design-system/design-tokens.md)), mobile ([design-tokens.md](premium/docs/mobile-ui/design-system/design-tokens.md)) |
| Theme | the token value sets (web [theming.md](premium/docs/web-ui/design-system/theming.md), mobile [theming.md](premium/docs/mobile-ui/design-system/theming.md)) |
| User-facing copy | i18n keys (web [i18n.md](premium/docs/web-ui/architecture/i18n.md), mobile [i18n.md](premium/docs/mobile-ui/architecture/i18n.md)) |

Each docs folder's `README.md` carries its own **Placeholders** legend (slots you replace with real names) and **Document structure** convention — read it first.
