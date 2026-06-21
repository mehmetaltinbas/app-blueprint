# Theming

A **theme** is a complete set of values for the [design tokens](design-tokens.md). Because components reference tokens and never raw values, the entire look of the app is swappable by changing which set of token values is active — without touching a single component.

> The app ships with **one default theme** initially. Additional themes (e.g. a dark theme, a high-contrast theme, a per-brand theme) are added **on the developer's request** for the specific app they're building. Nothing below assumes more than the default theme exists.

## The default theme

### Rule

The default theme is the baseline set of token values, declared on `:root`. Until another theme is added, these `:root` values *are* the app's theme, and every component already consumes them through tokens (see [design-tokens.md](design-tokens.md)).

```css
:root {
    --color-surface: #FFFFFF;
    --color-text-primary: #111111;
    --color-accent: #9B1B30;
    /* …one entry per token… */
}
```

### Why

- Theming is **free by default**: because the default theme is just the token values, adding a second theme later requires no component changes — only a second set of values.
- There is always exactly one source for "what does this token resolve to right now."

## Adding a theme (on request)

When a developer needs more than the default theme for their app:

### How to apply

1. **Define an override** — a block that re-declares the *themeable* token values, scoped to a selector or attribute on the root element:

   ```css
   [data-theme="<theme>"] {
       --color-surface: #111111;
       --color-text-primary: #F5F5F5;
       /* …only the tokens this theme changes… */
   }
   ```

2. **Add a switch** — hold the active theme in the central store, persist it (e.g. `localStorage`), and reflect it on the root element (set `data-theme` / a class). Switching = changing that one attribute; the CSS cascade does the rest because everything references tokens.

3. **Prevent the flash** — apply the persisted theme synchronously **before** the app mounts, via an inline script, so users never see the default theme flash before their chosen one:

   ```js
   (function () {
       var t = localStorage.getItem('theme');
       if (t) document.documentElement.setAttribute('data-theme', t);
   })();
   ```

4. **No component changes.** A theme adds values, never markup. If a theme seems to require a component to branch on the active theme, that's a signal a missing token should carry the difference instead.

### Why

- Keeping themes as pure token-value sets means the component tree stays theme-unaware — the single biggest reason theming stays maintainable as themes multiply.

## Computed values that can't be tokens

A value that is **computed from data** (e.g. a score colour interpolated between two hues) can't live in a static token set. Such a utility should take the active theme as a parameter and adjust for contrast (e.g. clamp lightness to a readable minimum on dark themes). The component reads the active theme from the store and passes it in.
