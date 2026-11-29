# Architecture and implementation guide

Confirm paths and contracts in the current repository before using them; configuration is the source of truth.

## Foundation and catalogue

Atralume is a brand layer over Taiga UI 5, with its own public contracts and visual identity. Use documented public Taiga APIs and the existing CDK infrastructure; do not introduce a second UI runtime or copy Angular Material internals. Inspect `docs/architecture/taiga-ui-migration-matrix.md` before creating a component, record its strategy and required status, and consult `docs/architecture/advanced-catalog-coverage.md` for catalogue expansion. Prefer reuse and composition; add an `atr` adapter only when it offers a stable public contract, tokens, accessibility or composition value. Document breaking changes and migration.

Maintain foundation-to-atom-to-molecule-to-organism dependency direction and avoid cycles. The playground consumes the library, never the reverse. Keep a single publishable package with intentional, tree-shakable secondary entrypoints; do not import private package paths or expose internal helpers as supported API. Inspect the current package manifests and exports before changing them.

## Tokens, themes and surfaces

Keep the reference → system → component → consumer override direction. Edit DTCG token sources under `libs/angular/tokens/source` and use the existing token compiler; do not hand-edit generated output. Map documented Taiga custom properties through the existing bridge at `libs/angular/src/styles/taiga-bridge.scss`. Atralume owns `--atr-*` tokens, `provideAtralume()` and theme, surface, shape and brand scopes. Verify instance overrides, light, dark, system and nested contexts as applicable. Portaled overlays must preserve the relevant theme, direction, density and surface context using shared infrastructure.

Treat glass as a contextual surface: check contrast, dark mode, fallback, reduced transparency and forced colors. Use motion tokens and respect reduced motion. Do not introduce raw CSS-valued styling inputs where tokens provide customization.

## Angular and accessibility

Follow the repository's standalone, strict, OnPush, signals, zoneless, SSR and hydration requirements. Prefer native semantics and native form value accessors. Custom value controls must synchronize Angular Forms state and disabled, touched and reset behavior. Reuse shared overlay behavior, clean up resources, and verify focus and keyboard interactions. Meet WCAG 2.2 AA, including accessible names, visible focus, contrast, zoom, forced colors and reduced motion. Automated checks do not replace manual keyboard and screen-reader review.

For public components and directives, provide the files, stories, canonical MDX and harness required by `AGENTS.md`. Stories should demonstrate relevant states and contexts, remain deterministic, and exercise meaningful interactions. Keep editorial guidance in MDX and use generated API metadata where available. Inspect the installed Storybook configuration rather than adding duplicate tooling.
