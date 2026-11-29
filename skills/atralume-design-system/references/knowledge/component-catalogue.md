# Component catalogue and source map

This is a snapshot of the workspace inspected on 2026-11-29, not a guarantee about a published release. It is an orientation aid, not a substitute for source, exported types, canonical MDX or tests. Atomic labels are useful for dependency reasoning, but families can contain more than one kind of component. Functional groupings below avoid assigning a false atomic level to every API.

## How to find the truth

1. A component family's `libs/angular/<entry>/src/index.ts` declares its exports. `libs/angular/<entry>/ng-package.json` identifies a secondary entrypoint. Inspect both and the implementation before recommending a symbol, selector, input, output or token. Import paths below use `@osmanjimenez/atralume/<entry>`.
2. The family's `src/lib/docs` and `src/lib/stories` contain editorial guidance and executable examples; `src/lib/testing` contains harnesses where present. Check tests and actual code for behavior and edge cases. A missing harness or story is a gap, not evidence of compliance.
3. Check `docs/architecture/taiga-ui-migration-matrix.md` for strategy and `docs/architecture/advanced-catalog-coverage.md` for planning. These are historical decisions and can lag source; do not treat a proposed item as shipped or a historical exception as current policy.
4. Root `libs/angular/src/index.ts` exposes `provideAtralume` and version information; `ɵ` exports are internal bridges, not supported consumer APIs. `icon/catalog` is a separate nested entrypoint for catalogue helpers. `internal/forms` is infrastructure, not a recommended consumer import. Public CSS and token metadata exports are declared in `libs/angular/package.json`.
5. The public package, installed versions, tokens, stories and repository policy can change independently of this snapshot. Inspect them for every concrete task. Distinguish implementation from plans and from test coverage.

## Families

- [Actions, indicators and foundations](catalogue-actions.md): button, icon-button, fab, speed-dial, link, copy-button, icon, avatar, badge, status, kbd, divider, progress, skeleton, truncated-text and visually-hidden.
- [Forms and selection](catalogue-forms.md): form-field, input, textarea, checkbox, radio, switch, select, listbox, combobox, autocomplete, chip, slider, rating, otp-input, file-upload, calendar, date-picker and time-picker.
- [Navigation and overlays](catalogue-navigation.md): accordion, breadcrumbs, tabs, stepper, navigation-bar, side-navigation, pagination, menu, popover, tooltip, dialog, bottom-sheet, snackbar, command-palette, content-switcher and action-bar.
- [Composition, data and media](catalogue-composition.md): card, list, grid, empty-state, filter, table, tree, timeline, carousel, image, image-preview, image-gallery and image-360.

These groupings cover entrypoint families, not a claim that all constituent classes, exports or states are documented here. Look inside the entrypoint for companion directives, types and harnesses. For proposed patterns without an entrypoint, inspect the advanced catalogue and Storybook recipes before creating a new primitive.
