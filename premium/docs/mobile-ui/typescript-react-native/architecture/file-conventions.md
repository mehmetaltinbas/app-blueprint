# File conventions

How small, reusable artifacts — screens, components, hooks, constants, utilities, types, enums — are split into files and where they live in the mobile source tree.

> "Hook" means a reusable unit of stateful logic. Filenames use a `<name>.<kind>` convention plus the TypeScript extension.

## Granularity

### Rule

**One artifact per file — and nothing else in the file.** Each file holds exactly one of: one screen, one component, one hook, one constant, one utility function, one type alias, one interface, one enum.

- screen file — one screen (`PascalCaseScreen.tsx`)
- component file — one component (`PascalCase.tsx`)
- `*.hook.ts` — one hook
- `*.constant.ts` — one constant
- `*.util.ts` — one utility function
- `*.type.ts` / `*.interface.ts` — one type / interface
- `*.enum.ts` — one enum

Related artifacts of one kind may be grouped under a sub-folder, each in its own file. No barrel/index re-export file.

### Why

- A search for the symbol lands on the file that owns it, not a 200-line aggregate.
- Renaming or moving one artifact doesn't disturb unrelated neighbors.
- No barrels keeps import paths explicit and avoids "import everything" churn.

## StyleSheet placement

### Rule

A component's styles live in the **same file**, defined once with `StyleSheet.create` referencing [design tokens](../design-system/design-tokens.md) — not inline on elements, and not in a separate stylesheet module. The component file still has exactly one *exported* artifact (the component); its `StyleSheet` is a private, non-exported detail.

### Why

- Colocated `StyleSheet.create` keeps styles next to the markup they describe while avoiding inline re-creation on every render.
- Referencing tokens (not raw values) keeps the component themeable.

## Placement

### Rule

Each kind of artifact lives in its own directory inside the feature that owns it; cross-feature artifacts live under `src/shared/` mirroring the same layout.

| Kind | Directory | Filename pattern |
| --- | --- | --- |
| Screen | `screens/` | `PascalCaseScreen.tsx` |
| Component | `components/` | `PascalCase.tsx` |
| Hook | `hooks/` | `use-<name>.hook.ts` |
| Constant | `constants/` | `<name>.constant.ts` |
| Utility | `utils/` | `<name>.util.ts` |
| Type / interface | `types/` | `<name>.type.ts` / `<name>.interface.ts` |
| Enum | `enums/` | `<name>.enum.ts` |

## Naming

- **Screens/components**: PascalCase filename matching the export; screens end in `Screen`.
- **Everything else**: kebab-case slug + the suffix (e.g. `use-payment-method.hook.ts`).
- Constants SCREAMING_SNAKE_CASE; types/interfaces/enums/components PascalCase; utils/hooks camelCase.

## Exceptions

- Localization/translation data tables are exempt — they are data tables, not modules (see [i18n.md](i18n.md)).
- A type meaningless without its sibling (a discriminator union used by exactly one interface) may share its file. When in doubt, split.
