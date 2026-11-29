# Evidence and tools

Reviewed 2026-11-29. This is a dated workspace snapshot, not a promise of current configuration. Read live files before acting.

## Evidence precedence

- **Authorized policy:** repository `AGENTS.md`, including its conflict procedure and Git authority. Policy requirements describe obligations, not proof that existing code satisfies them.
- **Observed configuration:** `package.json`, `package-lock.json`, `nx.json`, `libs/angular/project.json`, `apps/playground/project.json`, and `.github/workflows/ci.yml`. The last file currently configures manual CI dispatch; do not assume every push runs the quality pipeline.
- **Observed implementation:** entrypoint manifests and `src/index.ts`, component code, stories, tests and harnesses. The root exports `provideAtralume`; `ɵ` names are internal bridges. Verify exact selectors and symbols in source, not by name inference.
- **Project documentation:** component MDX, `docs/architecture/taiga-ui-migration-matrix.md`, `docs/architecture/advanced-catalog-coverage.md`, and `docs/architecture/taiga-ui-token-bridge.md`. Plans and historic migration notes can disagree with policy or source: record discrepancies, do not silently turn historical exceptions into permitted future architecture.
- **Official external documentation:** [Angular components](https://angular.dev/guide/components), [Taiga UI](https://taiga-ui.dev/getting-started/), [Storybook accessibility](https://storybook.js.org/docs/writing-tests/accessibility-testing), and [Agent Skills specification](https://agentskills.io/specification). These are live sources and may describe a newer version than the workspace; cross-check installed versions before adopting APIs.

The inspected workspace declares Angular 22.2.4, Nx 23.2.1 and Storybook 10.6.5; Taiga packages use 5.31.0 or compatible ranges in the root manifest. The library package declares Angular and Taiga peer ranges. The Taiga website reviewed during this update reported 5.34.1, so its examples are not automatically evidence for every API in the installed version.

## Tools and decision boundaries

Inspect `package.json` and project targets before running commands. Relevant existing scripts include `check:architecture`, `tokens:check`, `tokens:build`, `test:unit`, `build`, `build:storybook`, `check:package`, `check:storybook`, `test:themes`, `api:check`, `bundle:check` and `catalog:audit`; some generate artifacts or depend on existing builds. `verify` orchestrates its listed checks but is not proof that every possible manual or consumer test was executed. Inspect the scripts for current coverage and side effects.

Storybook configuration currently resides under `libs/angular/.storybook`; it registers docs and a11y and sets a11y `test: 'error'`. Its preview uses Atralume theme attributes and Taiga root. Playwright is declared in the workspace; reuse existing scripts and review actual browser results when visual testing is required. Never treat configuration alone as a passing execution.

Taiga publicly documents optional AI tooling, but this skill does not assume any particular MCP server is installed or reachable. Discover available tools in the executing environment; use authorized public documentation and local sources as fallbacks. No new MCP integration or dependency is required by this skill.
