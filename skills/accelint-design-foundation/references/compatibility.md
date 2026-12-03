# Compatibility and Verification Baseline

This is the canonical file for the exact verification baseline. Other files may repeat behavior floors when they are needed to explain a feature, but they should not pretend to be the current package version.

## Verified Against

| Item | Version | Source |
|------|---------|--------|
| `@accelint/design-foundation` | 3.2.2 | `standard-toolkit` `origin/main`, `packages/design-foundation` |
| `@accelint/design-toolkit` | 12.0.0 | `standard-toolkit` `origin/main`, `packages/design-toolkit` |
| `@accelint/map-toolkit` | 6.1.0 | `standard-toolkit` `origin/main`, `packages/map-toolkit` |
| `@accelint/postcss-tailwind-css-modules` | 1.1.0 | newest consumer manifest |
| Tailwind CSS | `^4.1.18` foundation peer; consumer versions vary | foundation `package.json` |
| React | `^19` | DTK peer dependency |
| `react-aria-components` | `~1.17.0` | DTK peer dependency |

**Last verified:** 2026-12-03 against the current `standard-toolkit` source and published package metadata.

## Version Floors

| Guidance | Needs at least |
|----------|----------------|
| `light-dark()` and `color-scheme` token theming | Foundation 3.2.0 |
| Animation duration and easing tokens, `animate-fade-*`, built-in component animation | Foundation 3.1.0 |
| TypeScript tokens as deck.gl RGBA (alpha 0 to 255) | Foundation 3.0.0 |
| `peer/` class support in CSS modules | PostCSS plugin 1.1.0 |
| `classNames` as an object, not a string | DTK 12.0.0 |
| Renamed color tokens | DTK 5.0.0 |
| Tailwind 4 and React 19 | current package peer ranges |

**Legacy note:** below a floor, do not use the newer feature. For DTK before 12, `classNames` and `className` take strings. Before Foundation 3.2, tokens are not built on `light-dark()`, so verify theme behavior in the package before relying on it.

## Setup Facts That Differ From Older Docs

- DTK 12.0.0 exports no `@accelint/design-toolkit/styles` subpath. Consumers import `@accelint/design-foundation/styles`; DTK component styles ship as CSS modules, so `@source` is optional.
- DTK source and consumer CSS modules use `@reference '@accelint/design-foundation/styles'`. `#globals` is an optional project-level alias recommended by some setup docs.
- Foundation's `lib/vite`, `lib/webpack`, and `lib/css` are deprecated in favor of the PostCSS plugin.
- `clsx` from `@accelint/design-foundation/lib/utils` is a plain re-export of `clsx`, kept as the single import point.

## Upgrade Notes (Awareness Only)

These change component behavior or other packages, not styling. They are here so a styling task does not miss a breaking upgrade.

- **DTK 12.0.0:** `classNames` string to object (breaking). `Table` gains `configOptions` (not available with the children-based API).
- **DTK 11.2.0:** `Table` controlled column order (`columnOrder`, `defaultColumnOrder`, `onColumnOrderChange`). `onColumnReorderChange` is deprecated.
- **DTK 11.0.0:** `ColorPicker` `allowNull` renamed `allowEmptySelection`. `Table` row selection and sorting state props became controlled (`x`, `defaultX`, `onXChange`).
- **DTK 5.0.0:** some tokens were renamed. Check the DTK upgrade documentation and package changelog for the migration path; do not assume a script path exists in the current monorepo.
- **MapTK 6.1.0:** measurement tooling (`MeasurementLayer`, `useMeasurement`, `MeasurementTool`) needs `@accelint/geo` and `@accelint/formatters` peers. MapTK 6.0.1 raised the optional `maplibre-gl` range to `^5.24.0`.
- **Bus 4.0.0:** events target only the originating bus instance by default.

MapTK APIs are not styling guidance. For them, use the MapTK documentation.

## When Versions Differ

1. Read the package `CHANGELOG.md` between the installed version and the verified baseline.
2. Re-check token names against `src/tokens/themes.css`, variant names against `src/variants/variants.css`, and layers against `src/index.css`.
3. Prefer the package source over any internal document when they disagree, and flag the document to its owner.
