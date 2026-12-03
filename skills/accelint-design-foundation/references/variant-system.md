# Variant System

Data-attribute variants for `@accelint/design-foundation`, defined as Tailwind `@custom-variant` rules in `src/variants/variants.css`. Use them through the `@variant` directive in CSS modules.

## How Variants Work

```css
/* Foundation definition */
@custom-variant color-info (&:where([data-color="info"]));
```

```css
/* Your CSS module: needs @reference and the PostCSS plugin */
@reference '@accelint/design-foundation/styles';

@layer components.l1 {
  .alert {
    @variant color-info {
      @apply bg-info-muted outline-info-bold;
    }
  }
}
```

```tsx
<div className={styles.alert} data-color="info" />
```

`@variant` applies the styles when the matching attribute is present. Do not write the attribute selector yourself. Variant order in `variants.css` affects specificity, and the package preserves it, so do not reorder definitions there.

## Attribute Variants

| Attribute | Values | Variant names |
|-----------|--------|---------------|
| `data-color` | `info`, `mono-muted`, `mono-bold`, `accent`, `advisory`, `normal`, `serious`, `critical` | `color-info`, `color-mono-muted`, `color-mono-bold`, `color-accent`, `color-advisory`, `color-normal`, `color-serious`, `color-critical` |
| `data-size` | `xsmall`, `small`, `medium`, `large`, `xlarge` | `size-xsmall` through `size-xlarge` |
| `data-layout` | `grid`, `stack`, `inline` | `layout-grid`, `layout-stack`, `layout-inline` |
| `data-orientation` | `horizontal`, `vertical` | `orientation-horizontal`, `orientation-vertical` |
| `data-elevation` | `raised`, `overlay` | `elevation-raised`, `elevation-overlay` |
| `data-placement` | `left`, `right`, `top`, `bottom` (a space-separated list also matches) | `placement-left` through `placement-bottom` |
| `data-extend` | same values as placement | `extend-left` through `extend-bottom` |
| `data-push` | same values as placement | `push-left` through `push-bottom` |
| `data-selection-mode` | `single`, `multiple` | `selection-single`, `selection-multiple` |
| `data-sort-direction` | `ascending`, `descending` | `sort-ascending`, `sort-descending` |
| `data-resizable-direction` | `left`, `right`, `both` | `resizable-left`, `resizable-right`, `resizable-both` |
| `data-type` | `literal`, `year`, `month`, `day` | `type-literal`, `type-year`, `type-month`, `type-day` |

Capability flags (presence only): `allows-removing`, `allows-sorting`, `allows-dragging`, `has-submenu`, `has-child-items`.

There is no `success`, `warning`, `danger`, `primary`, `secondary`, or `neutral` color value. Use the status colors instead: `normal` for success-style, `advisory` for warning-style, and `critical` for error-style.

## State Variants

These match both the React Aria data attribute and the native pseudo-class or attribute, so they work on DTK components and plain elements.

| Variant | Matches |
|---------|---------|
| `hover` | `[data-hovered]`, `:hover` |
| `focus` | `[data-focused]`, `:focus` |
| `focus-visible` | `[data-focus-visible]`, `:focus-visible` |
| `focus-within`, `focus-visible-within` | descendant focus |
| `pressed` | `[data-pressed]`, `:active` |
| `selected` | `[data-selected]`, `:checked` |
| `disabled`, `enabled` | `[disabled]`, `[data-disabled]` |
| `invalid`, `required`, `optional`, `read-only` | form state |
| `open`, `closed`, `expanded` | disclosure state |
| `entering`, `exiting` | transition state |
| `dragging`, `drop-target`, `resizing` | interaction state |
| `indeterminate`, `placeholder-shown`, `empty`, `pending`, `unavailable`, `current`, `visited` | content and status state |
| `selection-start`, `selection-end`, `outside-month`, `outside-visible-range`, `visible`, `viewable` | collection and calendar state |

There is no generic `data-state="active|loading|error"` attribute. Express loading with `pending`, selection with `selected`, and errors with `invalid` or `data-color="critical"`.

## Light and Dark

`light` and `dark` variants match `.light`/`.dark` classes and `[data-theme]` attributes on the element or an ancestor. Use them for color overrides in `@layer theme`, not for per-component theming. Semantic tokens already follow the active mode.

## Patterns

### Size and color

```css
@reference '@accelint/design-foundation/styles';

@layer components.l1 {
  .badge {
    @apply px-s py-xxs text-body-s;

    @variant size-large {
      @apply px-m py-xs text-body-m;
    }

    @variant color-critical {
      @apply bg-critical-muted fg-critical-bold;
    }
  }
}
```

### State

```css
@layer components.l1 {
  .row {
    @apply bg-surface-default;

    @variant hover {
      @apply bg-surface-raised;
    }

    @variant selected {
      @apply bg-interactive-muted;
    }

    @variant disabled {
      @apply fg-disabled;
    }
  }
}
```

### Passing attributes

```tsx
import { clsx } from '@accelint/design-foundation/lib/utils';
import styles from './badge.module.css';

export function Badge({ color = 'info', size = 'medium', isPending, className, children }) {
  return (
    <span
      className={clsx(styles.badge, className)}
      data-color={color}
      data-size={size}
      data-pending={isPending || undefined}
    >
      {children}
    </span>
  );
}
```

Boolean flags are present or absent, so pass `undefined`, not `false`. A `data-pending="false"` attribute still matches `[data-pending]`.

## When No Variant Fits

Do not add an attribute selector or an arbitrary variant. Use a conditional class through `clsx`, or propose a shared variant to the Foundation package.

## Anti-Patterns

```css
/* Wrong: attribute selector */
.badge[data-size="large"] { @apply p-m; }

/* Wrong: arbitrary variant */
.badge { @apply hover:[&>svg]:opacity-50; }

/* Wrong: no color-success variant exists */
.badge { @variant color-success { @apply bg-normal-muted; } }
```
