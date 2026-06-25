# Mobile UI docs

Conventions for the mobile frontend (`apps/mobile-ui`), organized as **one module per feature**. The same architecture is expressed for five mobile stacks — pick the one you're building on. The *principles* are shared; the *idioms* are tailored to each stack.

For the web frontend, see [web-ui](../web-ui/README.md). For the repo-wide layout and cross-app `shared/` module, see the [root README](../../../README.md) and [shared/README.md](../shared/README.md).

## Stacks

- [typescript-react-native/](typescript-react-native/README.md) — **TypeScript + React Native** (Expo). Component views, a TypeScript theme object, flex layout, `useWindowDimensions`, a JS navigator stack.
- [kotlin-xml/](kotlin-xml/README.md) — **Kotlin + XML** (native Android, View system). Fragments/Activities + ViewModels, XML layouts, resource-based design tokens (`colors.xml`/`dimens.xml`/`themes.xml`), ConstraintLayout, DayNight theming.
- [kotlin-compose/](kotlin-compose/README.md) — **Kotlin + Jetpack Compose** (modern Android). `@Composable` screens + ViewModel `StateFlow`, state hoisting, `MaterialTheme` tokens, `WindowSizeClass` responsiveness, Hilt DI.
- [swift-swiftui/](swift-swiftui/README.md) — **Swift + SwiftUI** (iOS native). SwiftUI views + MVVM `ObservableObject` view models, `NavigationStack`, a Swift token theme via `@Environment`, Dynamic Type.
- [dart-flutter/](dart-flutter/README.md) — **Dart + Flutter** (cross-platform). Widgets + Riverpod state, `ThemeData` tokens, `LayoutBuilder`/`MediaQuery` responsiveness, `.arb` i18n.

## What every stack covers

- **Architecture** — design principles, feature-first project structure, screen/component conventions, file conventions, shared-module usage, i18n.
- **Design system** — design tokens (the single source for visual values) and theming (default theme, extensible).
- **Patterns** — adaptive layout across screen sizes, orientations, densities, and configuration changes.
