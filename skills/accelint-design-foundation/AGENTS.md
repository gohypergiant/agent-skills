# Accelint Design Foundation

> **Note:**
> This document is mainly for agents and LLMs styling with `@accelint/design-foundation` or `@accelint/design-toolkit` (DTK). Guidance is optimized for automation and consistency.

---

## Abstract

Quick reference for Accelint's opinionated Tailwind 4 implementation: tokens, spacing, variants, layers, theming, and animation. Each section links to a reference with full detail. Standard Tailwind and CSS knowledge is assumed.

Exact package versions live only in [references/compatibility.md](references/compatibility.md). Check it before applying version-gated guidance.

---

## How to Use This Guide

1. **Start here**: scan for the relevant token or pattern.
2. **Load references as needed**: open a detailed file only when implementing.
3. **Verify names against source** when a token, variant, or slot is not listed here.

---

## Quick Reference

- [1.1 Color Tokens](#11-color-tokens)
- [1.2 Spacing Scale](#12-spacing-scale)
- [1.3 Variant System](#13-variant-system)
- [1.4 CSS Layer Structure](#14-css-layer-structure)
- [1.5 Typography and Shadows](#15-typography-and-shadows)
- [1.6 Theming](#16-theming)
- [1.7 Animation](#17-animation)
- [2. Key Patterns](#2-key-patterns)
- [3. Migration](#3-migration)

---

## 1. Core Token System

### 1.1 Color Tokens

Semantic tokens resolve through CSS `light-dark()`, so they follow the active mode with no extra classes. Never use raw Tailwind colors or manual theme logic.

```
bg-*       Backgrounds. Surfaces: surface-default, surface-muted, surface-raised, surface-overlay.
           Others: interactive-*, accent-primary-*, info-*, advisory-*, normal-*, serious-*, critical-* (bold, hover, pressed, muted)
fg-*       Text: primary-bold, primary-muted, inverse-bold, inverse-muted, disabled, accent-primary-*, status-*
icon-*     Icons. Resolves the same names as fg-* (icon-primary-bold)
outline-*  Outlines: interactive (+hover, pressed, disabled), static, accent-primary-*, mono-bold-*, status-*
shadow-*   Elevation: elevation-raised-muted, elevation-raised-bold, elevation-overlay-muted, elevation-overlay-bold
```

**Common patterns:**
```tsx
// Card
bg-surface-default outline-1 outline-interactive shadow-elevation-raised-muted

// Primary action
bg-interactive-bold fg-inverse-bold

// Link
fg-accent-primary-bold

// Alert
bg-info-muted outline-1 outline-info-bold
```

[View token catalog](references/token-reference.md)

### 1.2 Spacing Scale

Eight named steps plus `none`, fixed in pixels. Semantic names are preferred for consistency.

| Step | `xxs` | `xs` | `s` | `m` | `l` | `xl` | `xxl` | `oversized` |
|------|-------|------|-----|-----|-----|------|-------|-------------|
| px | 2 | 4 | 8 | 12 | 16 | 24 | 40 | 80 |

Classes: `p-m`, `px-s`, `m-l`, `gap-xs`, `space-y-m`, `size-l`. Numeric classes are 1:1 pixels (`--spacing: 1px`, so `p-1` is 1px). Use them only for non-conforming designs.

[View spacing details](references/spacing-scale.md)

### 1.3 Variant System

Data-attribute variants are defined in Foundation and used through `@variant` in CSS modules.

```tsx
data-color="info|mono-muted|mono-bold|accent|advisory|normal|serious|critical"
data-size="xsmall|small|medium|large|xlarge"
data-layout="grid|stack|inline"
data-orientation="horizontal|vertical"
data-elevation="raised|overlay"
data-placement | data-extend | data-push = "left|right|top|bottom"
data-selection-mode="single|multiple"
```

State variants map React Aria and native states: `hover`, `focus`, `focus-visible`, `pressed`, `selected`, `disabled`, `enabled`, `invalid`, `required`, `open`, `closed`, `expanded`, `entering`, `exiting`, `dragging`, `pending`, `empty`, and others. There is no generic `data-state` attribute and no `success`, `warning`, `danger`, `primary`, or `secondary` color value.

[View variant catalog](references/variant-system.md)

### 1.4 CSS Layer Structure

```
@layer theme, base, components, components.l1, components.l2, components.l3, components.l4, components.l5, utilities;
```

Higher numbers win. Put a component in the layer matching its composition depth: leaf components in `l1`, wrappers of `l1` components in `l2`, and so on. Variants and states stay in the component's own layer via `@variant`.

### 1.5 Typography and Shadows

```
text-body-{xxs|xs|s|m|l}        text-header-{xs|s|m|l|xl|xxl}        text-button-{xs|s|m|l}
shadow-elevation-{raised|overlay}-{muted|bold}
```

Each text size sets font size, weight, letter spacing, and line height together.

### 1.6 Theming

- Tokens use `light-dark()` and Foundation sets `color-scheme` on `*` through the `light` and `dark` variants.
- DTK's `ThemeProvider` (`@accelint/design-toolkit/providers/theme-provider`) sets `color-scheme` and the `dark`/`light` class on `<html>`.
- Custom themes override color tokens only, inside `@layer theme`.

### 1.7 Animation

Tokens: `--animation-duration-{instant|fast|normal|slow}` (0, 80, 160, 320 ms) and `--animation-easing-{standard|decelerate|accelerate}`. Built-in utilities: `animate-fade-enter`, `animate-fade-exit`. Wrap in `motion-safe:`.

---

## 2. Key Patterns

### Outline vs Border

Use outlines. They do not change element dimensions. Use borders only when the edge must take layout space.

```tsx
// Correct
<button className="outline-2 outline-interactive px-m py-xs" />

// Wrong
<button className="border-2 border-blue-500 px-m py-xs" />
```

### Automatic Theming

```tsx
// Correct
<div className="bg-surface-default fg-primary-bold" />

// Wrong
<div className={theme === 'dark' ? 'bg-gray-900 text-white' : 'bg-white text-black'} />
```

### Semantic Before Primitive

Use semantic tokens in components. `domain-*` and `primitive-*` are an escape hatch for designs that exceed the system, not a default.

### Overriding DTK Components

`className` styles the root. `classNames` is an object keyed by slot (DTK 12+). Slot names are component-specific.

```tsx
<Dialog classNames={{ overlay: styles.overlay, dialog: styles.dialog }} />
```

### Conditional Classes

```tsx
import { clsx } from '@accelint/design-foundation/lib/utils';
```

---

## 3. Migration

### From vanilla Tailwind

| Vanilla Tailwind | Design Foundation |
|------------------|-------------------|
| `bg-gray-100` | `bg-surface-default` |
| `text-gray-900` | `fg-primary-bold` |
| `p-4` (16px) | `p-l` |
| `gap-2` (8px) | `gap-s` |
| `border-2 border-gray-300` | `outline-2 outline-interactive` |
| `dark:bg-gray-900` | Remove, tokens adapt |

Pixel-equivalent mapping: vanilla `p-4` is 16px, so use `p-l`. Do not map by position in the scale.

### From Design System (DS) to DTK

Use the strangler pattern: add DTK next to DS, stop adding Vanilla Extract styles, replace components feature by feature, then remove DS. Token mappings and the full process are in the migration guide.

[View migration guide](references/migration-guide.md)
