# Changelog

## [2.0.0] - 2026-12-03

### Added
- `references/compatibility.md` as the single place for exact package versions, version floors, the verification baseline, and awareness-only upgrade notes for DTK and MapTK.
  - **Rationale:** the skill had no version information and drifted eight months behind Foundation 3.2.2 and DTK 12.0.0. Centralizing versions keeps the rest of the skill stable between releases.
- Scope and version check at the top of `SKILL.md`, and an explicit out-of-scope statement for `@accelint/map-toolkit` and DTK component behavior.
- Theming guidance for Foundation 3.2 (`light-dark()` and `color-scheme`) and DTK's `ThemeProvider`.
- Animation duration and easing tokens (Foundation 3.1), `animate-fade-enter` and `animate-fade-exit`, and a rule against hard-coded motion values.
- DTK 12 `classNames` object contract, DS to DTK migration guidance, and the Foundation 3.0 deck.gl RGBA token note.
- New NEVER rules for hard-coded animation, non-color theme overrides, new Vanilla Extract in DTK projects, string `classNames` on DTK 12+, and deprecated `lib/vite`, `lib/webpack`, `lib/css` helpers.

### Changed
- Corrected `data-color` values to those defined in `src/variants/variants.css`: `info`, `mono-muted`, `mono-bold`, `accent`, `advisory`, `normal`, `serious`, `critical`.
  - **Rationale:** the old `success`, `warning`, `danger`, `primary`, and `secondary` values have no matching variant, so examples using them styled nothing.
- Removed the generic `data-state` attribute and documented the real React Aria and native state variants (`hover`, `pressed`, `selected`, `disabled`, and others) plus the full defined variant families.
- Documented all five component layers (`components.l1` to `components.l5`) and replaced the invented base/variants/states meaning with composition depth.
  - **Rationale:** `src/index.css` declares five layers and DTK source uses all five.
- Replaced the claim that the spacing scale is context-adaptive with the real fixed pixel values, and made the step count consistently eight.
  - **Rationale:** `tokens.css` defines fixed values (2, 4, 8, 12, 16, 24, 40, 80 px). Old vanilla-to-semantic mappings were also off by a step and were corrected by pixel equivalence.
- Replaced non-existent token names (`bg-surface-secondary`, `bg-surface-tertiary`, `icon-primary-default`) with real ones. Icon utilities resolve `fg-*` tokens.
- Setup now imports `@accelint/design-foundation/styles`; DTK 12 has no `./styles` export and ships component styles as CSS modules. `@reference '@accelint/design-foundation/styles'` is the default, with `#globals` as an optional alias.
- Corrected the `clsx` rationale: it is a plain re-export that serves as a single import point, not an enhanced wrapper.
- Reworked `variant-system.md` so no example uses attribute selectors or a direct `clsx` import, matching the NEVER rules.
- Description rewritten to triggering conditions only and extended with theming, animation, DTK override, and DS migration triggers.

### Version
- Bumped from 1.0.0 to 2.0.0. Setup guidance and the DTK `classNames` contract changed, and many previously documented values were removed.

## [1.0.0] - 2026-03-19

### Added
- Initial skill: semantic tokens, spacing scale, outline-based borders, `@variant` system, and CSS module setup guidance.
