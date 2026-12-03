---
name: accelint-design-foundation
description: Use when styling components with @accelint/design-foundation or @accelint/design-toolkit (DTK), including "style this", "theme this component", "add colors", "add spacing", "CSS modules", "@variant", "@reference", "light/dark mode", "ThemeProvider", "classNames override", animation or transition tokens, setting up design foundation or the Tailwind PostCSS plugin, "undefined variable" or "@variant not found" build errors, migrating from vanilla Tailwind, or migrating Design System (DS), Vanilla Extract, or MUI code to DTK. Not for @accelint/map-toolkit APIs.
license: Apache-2.0
metadata:
  author: accelint
  version: "2.0.0"
---

# Accelint Design Foundation

Opinionated Tailwind 4 conventions for `@accelint/design-foundation` and `@accelint/design-toolkit` (DTK). Standard Tailwind knowledge is assumed. This skill covers where Accelint differs.

## Scope and Version Check

1. Read the project's `package.json` or lockfile for `@accelint/design-foundation`, `@accelint/design-toolkit`, and `@accelint/postcss-tailwind-css-modules` versions.
2. Compare against the floors in [references/compatibility.md](references/compatibility.md). Below a floor, use the legacy note there instead of the guidance here.
3. When the installed version is newer than the verified baseline in that file, check the package CHANGELOG before trusting any token, variant, or slot name below.

**In scope:** styling, tokens, theming, CSS modules, variants, animation, DTK style overrides, and DS to DTK migration.

**Out of scope:** `@accelint/map-toolkit` (MapTK) APIs and DTK component behavior (for example `Table` state props). MapTK only touches styling in two ways: map chrome uses the same tokens, and Foundation TypeScript tokens are deck.gl RGBA arrays (alpha 0 to 255) since 3.0.0, while CSS variables are unaffected.

## NEVER Do When Styling with Design Foundation

- **NEVER use numeric spacing classes as first choice** - Prefer the semantic scale (`p-xxs`, `gap-m`, `m-l`). Numeric classes map 1:1 to pixels (`--spacing: 1px`, so `p-4` is 4px, not 16px) and are only for non-conforming designs.
- **NEVER hand-roll theme switching** - No `dark:bg-gray-900` or `theme === 'dark' ? ... : ...` class logic. Semantic color tokens resolve through CSS `light-dark()` and `color-scheme`, so one class works in both themes.
- **NEVER use borders to size or outline elements** - Use `outline-*`. Borders add to element dimensions; outlines do not.
- **NEVER use arbitrary Tailwind variants or values** - No `hover:[&>svg]:opacity-50` or `gap-[13px]`. Use the defined variants (see [references/variant-system.md](references/variant-system.md)), theme tokens, or `clsx` with conditional classes.
- **NEVER write unlayered component CSS** - Every rule in a CSS module goes inside `@layer components.l1` through `components.l5`. Unlayered rules beat all layered styles and cause specificity fights.
- **NEVER reach for `primitive-*` or `domain-*` tokens first** - Use semantic tokens (`bg-surface-default`, `fg-primary-bold`). Primitive and domain fallbacks are for designs that genuinely exceed the system.
- **NEVER style reusable components with inline Tailwind** - Component styles belong in CSS modules. Inline utilities are for one-off, app-level tweaks.
- **NEVER use more than one `@apply` per rule** - Group classes into one `@apply` so Tailwind IDE tooling can sort and lint them.
- **NEVER use attribute selectors for variants in CSS modules** - Use `@variant size-small { ... }`, not `.button[data-size="small"] { ... }`.
- **NEVER hard-code animation durations or easings** - Use `--animation-duration-*` and `--animation-easing-*` tokens (Foundation 3.1+), and wrap motion in `motion-safe:`.
- **NEVER use Tailwind's default theme values as if they were Foundation tokens** - Foundation resets the default color, font, radius, shadow, spacing, and text themes. Use the defined tokens and verify unusual utilities against the installed package.
- **NEVER omit `@reference` in a CSS module** - Without it, tokens and `@variant` blocks are undefined.
- **NEVER skip the PostCSS plugin** - `@accelint/postcss-tailwind-css-modules` is required for named `group/`, `peer/`, and `@variant` selectors in CSS modules.
- **NEVER import `clsx` from `clsx` directly** - Import from `@accelint/design-foundation/lib/utils`. It is the same function re-exported as the single entry point, so behavior can change in one place.
- **Do not casually override non-color theme tokens** - Project theme overrides conventionally go in `@layer theme`; color overrides are the supported customization path, while spacing, type, radius, and shadow overrides are discouraged because DTK components are built against them.
- **NEVER add new Vanilla Extract styles to a project that uses DTK** - New code uses Tailwind and CSS modules. See the migration guide for retiring existing ones.
- **NEVER pass a string to DTK `classNames` on DTK 12+** - It is an object keyed by slot name. Slot names are component-specific, so read the component's types.
- **NEVER use `lib/vite`, `lib/webpack`, or `lib/css` for new setups** - They are deprecated in favor of the PostCSS plugin.

## Before Styling a Component, Ask

### Theme compatibility
- **Does this work in both modes?** Semantic tokens adapt automatically. Raw colors never do.
- **Is the project wrapped in the theme provider?** DTK's `ThemeProvider` sets `color-scheme` and the `dark`/`light` class on `<html>` after hydration. Without it, or an equivalent manual mode class, CSS tokens resolve using the browser's default color scheme.

### Token selection
1. **Purpose:** surface (`bg-*`), text (`fg-*`), icon (`icon-*`), outline (`outline-*`), shadow, or type.
2. **Emphasis:** `bold` or `muted` (for example `fg-primary-bold`, `fg-primary-muted`).
3. **State:** `hover`, `pressed`, `disabled` suffixes exist for interactive tokens (for example `bg-interactive-bold-hover`).
4. **Status:** `info`, `advisory`, `normal`, `serious`, `critical`, plus `accent-primary`, `mono-*`, and `interactive`.

`icon-*` utilities resolve the same names as `fg-*`: use `icon-primary-bold`, not a separate icon token set.

If a token name is not in [references/token-reference.md](references/token-reference.md), it probably does not exist. Check `packages/design-foundation/src/tokens/themes.css` in standard-toolkit before inventing one.

### Variants and overrides
- **Can a defined variant express this?** `data-color="info"` plus `@variant color-info`. Valid color values are `info`, `mono-muted`, `mono-bold`, `accent`, `advisory`, `normal`, `serious`, `critical`.
- **Am I overriding a DTK component?** Use `className` for the root and the `classNames` object for named slots. Do not write global CSS against DTK internals.

### Layout
- **Do I need the edge to take layout space?** Outlines never do. Use borders only when the edge must participate in layout (table cells). The bare `outline` utility sets `outline-offset: -1px` to draw inside the box.

## Setup

**Required for any project using Foundation or DTK.**

### 1. PostCSS

```javascript
// postcss.config.mjs
export default {
  plugins: {
    '@tailwindcss/postcss': {},
    '@accelint/postcss-tailwind-css-modules': {},
  },
};
```

### 2. Root stylesheet

```css
/* globals.css: import first in the root layout */
@import '@accelint/design-foundation/styles';
```

DTK 12 does not export a `./styles` subpath (it still exports component and provider subpaths). Import the Foundation stylesheet. DTK 12 ships component styles in CSS modules, so `@source` is optional and harmless rather than a required setup step. If a custom scanning setup needs it, add a path that matches the installed package layout. If older docs say `@import '@accelint/design-toolkit/styles'`, trust the package exports.

Color-only theme overrides go in `@layer theme`:

```css
@layer theme {
  :root {
    @variant light { --bg-surface-default: #fff; }
    @variant dark { --bg-surface-default: #0b0d10; }
  }
}
```

### 3. CSS modules

Every `.module.css` file starts with the reference:

```css
@reference '@accelint/design-foundation/styles';
```

This is what every DTK component and the newest consumer apps use. A `#globals` alias (`package.json` `imports`) is optional, for projects that keep a custom entrypoint; point it at a file that itself imports the foundation stylesheet.

### 4. Theme provider (DTK apps)

```tsx
'use client';

import { ThemeProvider } from '@accelint/design-toolkit/providers/theme-provider';

<ThemeProvider defaultMode="dark">{children}</ThemeProvider>
```

`defaultMode` is `'dark'` or `'light'` and defaults to `'dark'`. `onChange` fires on mode change. `overrides` changes the token object exposed by `useTheme().tokens`; it does not write CSS variables for utility classes. The context exposes `mode`, `tokens`, and `toggleMode(mode)`. The provider applies the HTML class and `color-scheme` after hydration; without it or an equivalent manual mode class, CSS tokens resolve using the browser's default color scheme.

Setup details and a verification checklist are in [references/setup.md](references/setup.md).

## Progressive Disclosure

**MANDATORY loading triggers:**

- **First-time setup, or "undefined variable" / "@variant not found" errors:** load [references/setup.md](references/setup.md). Do not load the token or variant references yet.
- **Unsure which token to use:** load [references/token-reference.md](references/token-reference.md).
- **Writing or debugging `@variant` blocks or `data-*` attributes:** load [references/variant-system.md](references/variant-system.md).
- **Spacing questions or numeric fallbacks:** load [references/spacing-scale.md](references/spacing-scale.md).
- **Converting vanilla Tailwind, or moving DS, Vanilla Extract, or MUI code to DTK:** load [references/migration-guide.md](references/migration-guide.md).
- **Any build, theming, or override symptom:** load [references/troubleshooting.md](references/troubleshooting.md).
- **Version questions or upgrades:** load [references/compatibility.md](references/compatibility.md).
- **Quick lookup of tokens and patterns:** load [AGENTS.md](AGENTS.md).

## Styling Patterns

### CSS modules with layers

```css
@reference '@accelint/design-foundation/styles';

@layer components.l1 {
  .card {
    @apply bg-surface-default outline-1 outline-interactive shadow-elevation-raised-muted p-m;
  }

  .title {
    @apply fg-primary-bold text-header-s;
  }

  .meta {
    @apply fg-primary-muted text-body-s;
  }
}
```

### Layers

The cascade order is declared by Foundation: `theme, base, components, components.l1 ... components.l5, utilities`. Higher numbers win.

The package declares `components.l1` through `components.l5` in cascade order. DTK source primarily uses `l1` and `l2`, with limited `l3` usage; use a higher layer when a local composition needs to outrank a lower-layer component, and verify the package's current examples before assigning semantics to `l4` or `l5`. Keep variant and state styling inside the component's layer through `@variant`.

### Variants

```css
@layer components.l1 {
  .button {
    @apply px-m py-xs;

    @variant color-critical {
      @apply outline-critical-bold fg-critical-bold;
    }

    @variant size-large {
      @apply px-l py-s;
    }

    @variant hover {
      @apply bg-interactive-bold-hover;
    }

    @variant disabled {
      @apply fg-disabled;
    }
  }
}
```

```tsx
<button className={styles.button} data-color="critical" data-size="large">
```

React Aria state attributes (`data-hovered`, `data-pressed`, `data-focused`, `data-selected`, `data-disabled`, and others) are already mapped to the `hover`, `pressed`, `focus`, `selected`, and `disabled` variants. Do not invent a generic `data-state` attribute.

### Conditional classes

```tsx
import { clsx } from '@accelint/design-foundation/lib/utils';

<div className={clsx(styles.row, { [styles.active]: isActive }, className)} />
```

### Animation

```css
@layer components.l1 {
  .panel {
    @apply motion-safe:animate-fade-enter;
    transition: opacity var(--animation-duration-fast) var(--animation-easing-standard);
  }
}
```

Duration tokens: `instant` (0ms), `fast` (80ms), `normal` (160ms), `slow` (320ms). Easing tokens: `standard`, `decelerate` (entering), `accelerate` (exiting). `animate-fade-enter` and `animate-fade-exit` are built in. Many DTK components already animate (Accordion, Button, ComboboxField, Dialog, Drawer, Menu, Notice, Popover, Sidenav, Switch, Tooltip), so do not add a second animation on top.

### Overriding DTK components

```tsx
// Root element
<Button className="mb-l">Action</Button>

// Named slots (DTK 12+: object, not string). Slot keys vary per component.
<Dialog classNames={{ overlay: styles.overlay, dialog: styles.dialog }}>
```

Prefer CSS module classes in slot values for anything beyond a one-line tweak.

## Common Issues

Symptoms and fixes (missing `@reference`, `@variant` not recognized, `group-hover/` not working, tokens as raw values, DTK classes not generated, wrong colors in one mode, string `classNames` type errors) are in [references/troubleshooting.md](references/troubleshooting.md).

## Important Notes

- **Tailwind defaults are removed.** Colors, fonts, radii, shadows, spacing, and text sizes all start from `initial`.
- **Semantic tokens are CSS variables** (`var(--bg-surface-default)`) built with `light-dark()`, usable in custom CSS when no utility exists.
- **The spacing scale is fixed pixels:** `xxs` 2, `xs` 4, `s` 8, `m` 12, `l` 16, `xl` 24, `xxl` 40, `oversized` 80, plus `none`. It is semantic by name, not context-adaptive.
- **Light and dark variants** (`@variant light`, `@variant dark`) match the `.light`/`.dark` class or `data-theme` attribute. They are for color overrides, not for per-component theme logic.
- **DTK components are React Aria Components.** Work with their state attributes and slots instead of fighting them.
- **Setup is not optional.** The PostCSS plugin and `@reference` are required, not conveniences.
