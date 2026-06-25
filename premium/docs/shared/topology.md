# Repository topology

These conventions are **topology-agnostic** — feature-first structure, the `ResponseBase` envelope, file conventions, design tokens, i18n, and the rest hold no matter how your repositories are arranged. The only thing topology changes is **where the shared API contract lives and how each app consumes it**. This doc helps you pick.

> The one hard rule, in every option: the contract (request/response shapes, shared enums) has **exactly one definition**, consumed by the backend and every client. Pick the hosting that delivers that for your setup. See [README.md](README.md) for the contract rule itself.

## Option 1 — Monorepo + shared package (default)

### When

One team, apps in the same language, you want atomic cross-app changes. The simplest case, and what the examples in these docs assume.

### How

Every deployable app sits under `apps/`; the contract and other cross-app code sit in one `shared/` package that apps import directly.

```
apps/{api, web-ui, mobile-ui}/   # import from shared/
shared/                          # the contract, imported at build time
```

A change to an endpoint's DTO and every caller lands in **one commit/PR**; the type checker flags every affected app at once.

### Trade-offs

- ➕ Atomic changes, no version skew, one CI, easiest refactors.
- ➖ All apps share a repo and (usually) a language/toolchain; large orgs may outgrow it.

## Option 2 — Separate repos + published shared package

### When

Apps live in their own repos (separate teams or release cadences), but share a language (e.g. all TypeScript, or JVM).

### How

The contract is published as a **versioned package** (npm / Maven / Composer / NuGet …) from its own repo or a `shared` repo. Each app depends on a pinned version.

```
contract-repo  → publishes @org/contract@1.4.0
api-repo        → depends on @org/contract@1.4.0
web-ui-repo     → depends on @org/contract@1.4.0
```

### Trade-offs

- ➕ Independent deploys; clear versioning; teams stay decoupled.
- ➖ Version skew is possible (an app on an old contract version); a contract change is a publish + N bumps, not one commit. Treat the contract as semver-stable.

## Option 3 — Separate repos + generated clients (codegen)

### When

**Polyglot** stacks — e.g. a Java/Spring backend and a TypeScript frontend — where no shared source package is possible.

### How

The contract is defined once as a **language-neutral schema** — OpenAPI, protobuf/gRPC, or similar — in one place. Each client is **generated** from that schema in its own language; the backend serves/validates against the same schema.

```
contract.openapi.yaml   # the one definition
  → generate TS types/client for web-ui & mobile-ui
  → generate/validate server stubs for api
```

### Trade-offs

- ➕ Works across any languages; the schema is the single source even when code can't be shared.
- ➖ A codegen step in each build; the schema (not hand-written types) is now the thing you must keep authoritative.

## Option 4 — Single combined app

### When

One deployable does both server and UI — a full-stack framework app (Next.js, Nuxt, Laravel + Blade, Rails, Spring + server-side views).

### How

There is **no cross-app boundary**, so there's no separate contract to host — request/response types are just shared modules inside the one app. The `shared/` concern collapses into the app's own `src/shared/`.

### Trade-offs

- ➕ Simplest of all; nothing to publish or generate.
- ➖ You lose the clean server/client seam; if you later split out a mobile app, you'll graduate to Option 1–3.

## Choosing

| Your situation | Pick |
| --- | --- |
| One team, same language, want atomic changes | **Option 1 — Monorepo** |
| Separate repos/teams, same language | **Option 2 — Published package** |
| Different languages across apps | **Option 3 — Codegen** |
| One full-stack app, no separate client | **Option 4 — Single app** |

Whatever you pick, the rest of the blueprint is unchanged — only the **How to apply** in [README.md](README.md) (where the contract physically lives) differs.
