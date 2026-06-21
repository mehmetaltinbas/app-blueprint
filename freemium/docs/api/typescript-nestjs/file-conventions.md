# File conventions

How small, reusable artifacts — constants, utility functions, types, interfaces, enums — are split into files and where they live in `src/`. These apply to anything that isn't a service, controller, model, DTO, or strategy.

## Granularity

### Rule

**One export per file.** Each file holds exactly one of: one constant, one utility function, one type alias, one interface, one enum.

- `*.constant.ts` — one constant
- `*.util.ts` — one utility function
- `*.type.ts` — one type alias
- `*.interface.ts` — one interface
- `*.enum.ts` — one enum

Related artifacts of the same kind may be grouped under a sub-folder, each in its own file. No barrel `index.ts`.

### Why

- A grep for the symbol lands on the file that owns it, not on a 200-line aggregate.
- Renaming or moving one artifact doesn't touch unrelated neighbors.
- No barrels keeps import paths explicit and avoids "import everything" churn.

### Counter-example

```ts
// BAD: <module>.util.ts holding two unrelated utils
export function <fnA>(input: <In>): <Out> { /* … */ }
export function <fnB>(a: number, b: number): number { /* … */ }
```

Split into `utils/<fn-a>.util.ts` and `utils/<fn-b>.util.ts`.

## Placement

### Rule

Each kind of artifact lives in its own directory inside the owning module. Never declare them as class properties (`private readonly`) on a service.

| Kind | Directory | Filename suffix |
| --- | --- | --- |
| Constant | `constants/` | `.constant.ts` |
| Utility function | `utils/` | `.util.ts` |
| Type alias | `types/` | `.type.ts` |
| Interface | `types/` | `.interface.ts` |
| Enum | `enums/` | `.enum.ts` |

```
src/<module>/
  constants/<name>.constant.ts
  utils/<name>.util.ts
  enums/<enum>.enum.ts
  types/<name>.interface.ts
  <module>.service.ts
  <module>.module.ts
```

## Naming

- Filename is kebab-case + the suffix (e.g. `<name>.constant.ts`). The slug describes the export's *identity*, not its kind.
- Constants in SCREAMING_SNAKE_CASE; types/interfaces/enums in PascalCase; utils in camelCase.

## Exceptions

- DTOs, models, services, controllers, modules, strategies are primary domain artifacts with their own conventions.
- A type meaningless without its sibling (a discriminator union used by exactly one interface) may share its file. When in doubt, split.
