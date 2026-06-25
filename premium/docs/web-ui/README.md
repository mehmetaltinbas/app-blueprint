# Web UI docs

Conventions for the **web** frontend (`apps/web-ui`) — a **component-based UI** organized as **one module per feature**. The docs are **framework-agnostic** — the rules apply whether components are written in React, Vue, Svelte, or Angular. "Component" means a UI unit; "hook" means a reusable unit of stateful logic (a hook, composable, or store). Styling examples use **Tailwind CSS**, which is itself framework-agnostic.

The mobile frontend has its own tailored set — see [mobile-ui](../mobile-ui/README.md). Same principles, native-mobile idioms.

For the (optional) cross-app contract and repository layout, see the [root README](../../../README.md) and [shared/README.md](../shared/README.md).

The docs are split into three buckets:

- **Architecture** — how the UI code is shaped: principles and conventions for components, files, shared building blocks, and copy.
- **Design system** — the single source for visual values: design tokens and theming.
- **Patterns** — concrete, reusable layout solutions.

Read a doc before suggesting structural changes in its area.

## Placeholders

Examples use **slots in angle brackets** that you replace with real names from your codebase. A slot is never a real identifier — it marks where one of yours goes. The casing of the slot tells you the casing of the replacement.

| Slot | Replace with | Example replacement |
| --- | --- | --- |
| `<feature>` | a feature folder | `billing`, `auth` |
| `<Component>` | a component | `CountrySelect` |
| `<hook>` / `use<Name>` | a hook (composable/store) | `usePaymentMethod` |
| `<model>` / `<Model>` | a data model/entity, as field vs type | `paymentMethod` / `PaymentMethod` |
| `<name>` / `<Name>` / `<NAME>` | a generic identifier (kebab file / PascalCase type / SCREAMING constant) | `billing-address` / `BillingAddress` / `EMPTY_ADDRESS` |
| `<token>` | a design token | `--color-surface` |

**Fixed, non-slot names** are only framework primitives you don't own — framework hooks, Tailwind utility classes, CSS properties.

> When extending these docs, keep this convention: anything you'd name yourself is a `<slot>`; only framework primitives appear fixed.

## Document structure

Convention docs in these folders follow a standard skeleton so they read consistently and are easy to extend. When adding or editing a doc, keep to it:

1. **Title + one-paragraph intro** — what the doc covers and when to read it.
2. One **`## <Topic>`** section per rule the doc establishes. Inside each, in this order (omit a part only when it genuinely doesn't apply):
   - **`### Rule`** — the convention itself, stated imperatively.
   - **`### Why`** — the reasoning; what breaks without it.
   - **`### How to apply`** — concrete steps or a code/markup example.
   - **`### Exceptions`** — where the rule legitimately doesn't hold.

Short single-rule docs may use the four `###` headings directly under the title without a `## <Topic>` wrapper. Principle/overview docs (e.g. [design-principles.md](architecture/design-principles.md)) are lists by nature and don't use this skeleton.

## Architecture

- [design-principles.md](architecture/design-principles.md) — SOLID and architectural principles for component-based UIs.
- [project-structure.md](architecture/project-structure.md) — Feature-first source tree: one self-contained folder per feature under `src/features/`, plus a single `src/shared/` for app-wide building blocks.
- [component-conventions.md](architecture/component-conventions.md) — How an individual component is authored: one return statement, no hardcoded values, and when to extract logic out of a component.
- [file-conventions.md](architecture/file-conventions.md) — One artifact per file (and nothing else in the file), where each kind of artifact lives, and naming.
- [shared-module-usage.md](architecture/shared-module-usage.md) — Reuse the shared building blocks instead of hand-rolling; revise the shared artifact when new behavior helps every consumer.
- [i18n.md](architecture/i18n.md) — User-facing copy comes from i18n keys, never literals; English is the default locale, extensible on request.

## Design system

- [design-tokens.md](design-system/design-tokens.md) — Tokens as the single source for every visual value (color, spacing, type, radius, shadow, motion), plus the one-breakpoint-source rule and the z-index scale.
- [theming.md](design-system/theming.md) — A theme is a set of token values; the app ships one default theme, extensible on request without touching components.

## Patterns

- [responsiveness.md](patterns/responsiveness.md) — Mobile-first, Tailwind breakpoints, fluid sizing, and breakpoint-driven layout shifts.

## Testing

- [testing.md](testing.md) — minimal, critical-operations-only UI testing (one e2e per critical flow + a few unit tests).
