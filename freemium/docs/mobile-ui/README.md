# Mobile UI docs

Conventions for the mobile frontend, organized as **one module per feature**. The same architecture is expressed for two mobile stacks — pick the one you're building on. The *principles* are shared; the *idioms* are tailored to each stack.

## Stacks

- [typescript-react-native/](typescript-react-native/README.md) — **TypeScript + React Native** (Expo). Component views, hooks, a TypeScript theme object, flex layout.
- [kotlin-xml/](kotlin-xml/README.md) — **Kotlin + XML** (native Android, View system). Fragments + ViewModels, XML layouts, resource-based design tokens, ViewBinding.

## What every stack covers

- **design-principles** — SOLID + architectural principles, in that stack's idiom.
- **component-conventions** — how a screen/component is authored.
- **file-conventions** — one artifact per file, where each kind lives, and naming.
