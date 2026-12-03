# Token Reference

Complete catalog of design tokens in `@accelint/design-foundation`.

## Token Architecture

**Three-tier system with fallback chain:**
1. **Semantic tokens** - Contextual names (e.g., `bg-surface-default`, `fg-primary-bold`) - **STRONGLY PREFERRED**
2. **Domain tokens** - Domain-specific values (e.g., `domain-brand`) - fallback for edge cases
3. **Primitive tokens** - Raw color values (e.g., `primitive-neutral-50`) - fallback for edge cases

```css
/* Primitive - building block */
--primitive-neutral-50: #ffffff;

/* Semantic - contextual usage, one declaration for both modes */
--bg-surface-default: light-dark(var(--primitive-neutral-100, #eff1f2), var(--primitive-neutral-900, #151517));
```

**Utility fallback chain:**
```css
/* bg-*, fg-*, icon-*, outline-* utilities check in order: */
--bg-value: --value(--bg-*, --domain-*, --primitive-*);
/* 1. Semantic token (--bg-surface-default) - use first
   2. Domain token (--domain-brand) - fallback
   3. Primitive token (--primitive-blue-500) - last resort */
```

**Strongly prefer semantic tokens** - Use `domain-*` and `primitive-*` only for rare cases where design exceeds the design system. Semantic tokens provide theming and consistency.

## Color Token Categories

### Background Tokens (`bg-*`)

Surface and interactive backgrounds. Verified against `src/tokens/themes.css`:

```
Surfaces
bg-surface-default        Page and card background
bg-surface-raised         Raised or elevated surface
bg-surface-overlay        Overlay surface (popovers, dialogs)
bg-surface-muted          De-emphasized surface

Interactive
bg-interactive-bold       Primary action (+ -hover, -pressed)
bg-interactive-muted      Secondary action (+ -hover, -pressed)
bg-interactive-disabled   Disabled control
bg-accent-primary-*       Accent action: bold, hover, pressed, muted

Status (each has bold, hover, pressed, muted)
bg-info-*                 Informational
bg-normal-*               Success / nominal
bg-advisory-*             Warning / caution
bg-serious-*              Serious
bg-critical-*             Error / danger
```

There is no `bg-surface-secondary`, `bg-surface-tertiary`, `bg-surface-inverse`, or `bg-surface-hover`. Use `bg-surface-raised` or `bg-surface-overlay` for elevation, and `bg-surface-muted` for de-emphasis.

### Foreground Tokens (`fg-*`)

Text and content colors:

```
fg-primary-bold           Primary text (headlines, body text)
fg-primary-muted          Subtle text (captions, metadata)
fg-inverse-bold           Text on bold or dark backgrounds
fg-inverse-muted          Subtle text on bold or dark backgrounds
fg-disabled               Disabled text
fg-hover, fg-pressed      Generic interactive text states
fg-accent-primary-*       Links and accent text: bold, hover, pressed
fg-{info|normal|advisory|serious|critical}-*   Status text: bold, hover, pressed
fg-a11y-on-accent         Accessible text on accent fills
fg-a11y-on-utility        Accessible text on utility fills
```

### Icon Tokens (`icon-*`)

`icon-*` utilities resolve the same token names as `fg-*` (`icon-primary-bold`, `icon-critical-bold`). There is no separate icon token set and no `icon-primary-default`.

```
icon-primary-bold         Primary icon emphasis
icon-primary-muted        Subtle icon color
icon-inverse-bold         Icon on bold or dark backgrounds
icon-accent-primary-bold  Interactive icon color
icon-critical-bold        Error or danger icon color
```

The `fg-*` utility also sets `--icon-color`, so an icon inside colored text inherits it.

### Outline Tokens (`outline-*`)

Outline colors:

```
outline-interactive       Interactive outlines (+ -hover, -pressed, -disabled)
outline-static            Static outlines (dividers, containers)
outline-accent-primary-*  Accent: bold, hover, pressed
outline-mono-bold         Neutral emphasis (+ -hover, -pressed)
outline-{info|normal|advisory|serious|critical}-*   Status: bold, hover, pressed
```

### Shadow Tokens (`shadow-*`)

Elevation shadows:

```
shadow-elevation-raised-muted      Subtle raised elevation (cards)
shadow-elevation-raised-bold       Prominent raised elevation
shadow-elevation-overlay-muted     Subtle overlay elevation (popovers)
shadow-elevation-overlay-bold      Prominent overlay elevation (modals)
```

## Typography Tokens

### Font Size Classes

```
text-body-xxs             Tiny body text
text-body-xs              Extra small body text
text-body-s               Small body text
text-body-m               Medium body text (default)
text-body-l               Large body text

text-header-xs            Extra small headers
text-header-s             Small headers
text-header-m             Medium headers
text-header-l             Large headers
text-header-xl            Extra large headers
text-header-xxl           Huge headers

text-button-xs            Extra small button text
text-button-s             Small button text
text-button-m             Medium button text
text-button-l             Large button text
```

Each size includes coordinated `font-size`, `line-height`, `letter-spacing`, and `font-weight`.

Font weight is set by each `text-*` size. There are no separate `font-regular` or `font-bold` tokens. Font families are `font-primary` (Roboto Flex) and `font-display` (Roboto Mono).

### Radius

`rounded-none` (0), `rounded-small` (2px), `rounded-medium` (4px), `rounded-large` (8px), `rounded-round` (80px).

## Usage Examples

### Semantic Token Selection

**Card component:**
```tsx
<div className="bg-surface-default outline-1 outline-interactive shadow-elevation-raised-muted">
  <h2 className="fg-primary-bold text-body-l">Heading</h2>
  <p className="fg-primary-bold text-body-m">Body text</p>
  <span className="fg-primary-muted text-body-s">Metadata</span>
</div>
```

**Button variants:**
```tsx
// Primary button
<button className="bg-interactive-bold fg-inverse-bold">
  Primary Action
</button>

// Secondary button
<button className="bg-interactive-muted fg-accent-primary-bold">
  Secondary Action
</button>

// Danger button
<button className="bg-critical-muted fg-inverse-bold">
  Delete
</button>
```

**Status messages:**
```tsx
<div className="bg-info-muted outline-1 outline-info-bold">
  <Icon className="icon-info-bold" />
  <span className="fg-primary-bold">Info message</span>
</div>
```

### Theme Adaptation

Semantic tokens are defined with CSS `light-dark()` and Foundation sets `color-scheme` from the active mode (Foundation 3.2+), so they follow the theme with no extra classes:

```tsx
// No manual theme handling needed
<div className="bg-surface-default fg-primary-bold">
  {/* Automatically light in light theme, dark in dark theme */}
</div>

// ❌ Don't do this
<div className={theme === 'dark' ? 'bg-gray-900 text-white' : 'bg-white text-black'}>
  {/* Manual theme handling breaks the system */}
</div>
```

## Token Lookup Pattern

**When choosing a token:**

1. **Identify element purpose** - Is this a surface, text, icon, or outline?
2. **Determine emphasis** - `bold` or `muted`?
3. **Consider state** - Default, `hover`, `pressed`, `disabled`?
4. **Check status** - `info`, `normal`, `advisory`, `serious`, `critical`?

Example: "I need text color for a de-emphasized caption"
→ Purpose: text (`fg-*`)
→ Emphasis: muted
→ Result: `fg-primary-muted`

Example: "I need the hover background for a primary action"
→ Purpose: background (`bg-*`)
→ State: hover on interactive bold
→ Result: `bg-interactive-bold-hover`
