# File conventions

How files are organized in a Next.js App Router backend. There are **two zones**: framework **routing files** under `app/` (whose names Next.js dictates), and your **library code** under `src/` (where the one-artifact-per-file rule applies).

## Routing files live under `app/`, thin

### Rule

`app/` holds only the framework's special files — `route.ts` (API handlers), `page.tsx`, `layout.tsx`, `server actions`. These stay **thin**: parse input, call a service, return a response. No business logic, no data access inline.

```
app/
  api/<route>/route.ts      # handler → delegates to src/features/<feature>/services
  <feature>/page.tsx        # page → renders components, calls services/actions
```

### Why

- Next.js resolves routes by file name and location; that's the one place those names belong.
- Keeping handlers thin means the testable logic lives in plain functions, not in framework-bound files.

## Library code: one artifact per file

### Rule

Everything that isn't a routing file lives under `src/features/<feature>/` (and `src/shared/` for cross-feature code), **one export per file**:

- `*.util.ts` — one utility function
- `*.constant.ts` — one constant
- `*.type.ts` / `*.interface.ts` — one type / interface
- `*.enum.ts` — one enum
- `<feature>.service.ts` — the feature's service functions (its data/business logic)
- `PascalCase.tsx` — one component

No barrel `index.ts`. Group related artifacts of one kind under a sub-folder, each in its own file.

### How to apply

```
src/features/<feature>/
  <feature>.service.ts         # exported service functions
  utils/<name>.util.ts
  constants/<name>.constant.ts
  enums/<enum>.enum.ts
  types/<name>.interface.ts
  components/<Component>.tsx
```

## Imports

### Rule

Use the absolute `@/` path alias, never deep `../../`. Configure it in `tsconfig` `paths`.

```ts
// ✅
import { <fn> } from '@/features/<feature>/<feature>.service';
// ❌
import { <fn> } from '../../features/<feature>/<feature>.service';
```

## Naming

- Library files: kebab-case slug + suffix (`<name>.util.ts`); components PascalCase (`<Component>.tsx`).
- Constants SCREAMING_SNAKE_CASE; types/interfaces/enums PascalCase; functions camelCase.

## Exceptions

- `app/`'s framework files keep the names Next.js requires — they are exempt from the suffix scheme.
- A type meaningless without its sibling may share a file. When in doubt, split.
