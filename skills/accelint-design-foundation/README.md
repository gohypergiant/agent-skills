# Accelint Design Foundation

Agent skill for styling with `@accelint/design-foundation` and `@accelint/design-toolkit` packages. Provides expert knowledge of opinionated Tailwind conventions including semantic tokens, custom spacing scale, outline-based borders, @variant system, and CSS module patterns.

## Installation

**npm**
```bash
npx skills add https://github.com/gohypergiant/agent-skills --skill accelint-design-foundation
```

**pnpm**
```bash
pnpm dlx skills add https://github.com/gohypergiant/agent-skills --skill accelint-design-foundation
```

## Usage

This skill automatically activates when working with components that use `@accelint/design-foundation` or `@accelint/design-toolkit`.

**Example prompts that trigger the skill:**

```
Style this Button component using Design Foundation tokens
Add styling to this card with the design system
Theme this component for light and dark mode
Update the spacing in this component to use the semantic scale
Set up the theme provider and light/dark mode for DTK
Migrate this Vanilla Extract component to DTK
```

## What's Included

- **SKILL.md** - Core patterns, anti-patterns, and styling workflows
- **AGENTS.md** - Quick reference for tokens, spacing, and variants
- **references/** - Detailed catalogs and guides:
  - `setup.md` - PostCSS, root stylesheet, `@reference`, theme provider
  - `token-reference.md` - Token catalog with examples
  - `variant-system.md` - `@variant` system and the defined variants
  - `spacing-scale.md` - Fixed spacing scale and numeric fallback
  - `migration-guide.md` - Vanilla Tailwind and DS to DTK migration
  - `troubleshooting.md` - Build, theming, and override symptoms
  - `compatibility.md` - Verified versions, version floors, upgrade notes
- **assets/** - `example-component.tsx` and `example-component.module.css` showing correct patterns
- **CHANGELOG.md** - Version history with rationale

## Key Concepts

### CSS Modules First
Component styles belong in CSS modules (`.module.css`), not inline className props. Inline Tailwind classes should only be used for minor one-off overrides.

### Semantic Tokens
Use semantic tokens like `bg-surface-default` and `fg-primary-bold` instead of raw Tailwind colors. Semantic tokens automatically adapt to light/dark themes.

### Semantic Spacing
Use the eight-step semantic scale (`xxs` → `xs` → `s` → `m` → `l` → `xl` → `xxl` → `oversized`, fixed at 2, 4, 8, 12, 16, 24, 40, and 80 pixels) instead of numeric Tailwind spacing. Numeric classes are 1:1 pixels here, so `p-4` is 4px.

### Outlines Over Borders
Prefer `outline` classes over `border` classes. Outlines don't affect element dimensions, preventing layout shifts.

### @variant System
Use `@variant` directive blocks in CSS modules for conditional styling based on data attributes.

## Examples

### Basic Card Component

**Card.tsx**
```typescript
import styles from './Card.module.css';

export function Card({ children, size = 'medium' }) {
  return (
    <div className={styles.card} data-size={size}>
      {children}
    </div>
  );
}
```

**Card.module.css**
```css
@reference '@accelint/design-foundation/styles';

@layer components.l1 {
  .card {
    @apply bg-surface-default outline-1 outline-interactive shadow-elevation-raised-muted p-m;

    @variant size-large {
      @apply p-l;
    }

    @variant size-small {
      @apply p-s;
    }
  }
}
```

## Requirements

- `@accelint/design-foundation` installed, plus `@accelint/design-toolkit` for DTK components
- Tailwind CSS 4 with `@accelint/postcss-tailwind-css-modules` in the PostCSS config
- React 19 and DTK peer dependencies; check the installed package rather than assuming a TypeScript peer floor
- CSS modules support in the build system

Exact verified versions and version floors are in [references/compatibility.md](references/compatibility.md).

## Scope

Styling with Foundation and DTK, including theming, animation, and DS to DTK migration. `@accelint/map-toolkit` APIs are out of scope.

## Learn More

- [AGENTS.md](AGENTS.md) - Quick reference guide
- [SKILL.md](SKILL.md) - Complete styling patterns
- [references/](references/) - Detailed catalogs and guides

## License

Apache-2.0
