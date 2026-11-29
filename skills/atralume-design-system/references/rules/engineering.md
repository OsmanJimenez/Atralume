# Rules: Engineering and public contracts

**Scope:** Implementation or review of Atralume runtime, component, token and package changes. The current repository policy remains authoritative.

1. Inspect the current implementation, targets, package metadata and user changes before editing; preserve unrelated work.
2. Use public Taiga APIs and shared infrastructure. Check the migration matrix before creating a component and record catalogue decisions when required. Do not add a parallel UI runtime or Angular Material visual components.
3. Respect dependency direction and the single-package, secondary-entrypoint model. Export intentional public APIs only, avoid cycles and private package imports, and evaluate compatibility and migration for breaks.
4. Use source tokens and the established generation pipeline. Preserve theme inheritance and consumer overrides; never manually patch generated token outputs.
5. Follow Angular, forms and overlay requirements in repository policy, including strict typing, native semantics where suitable, cleanup, SSR, hydration and zoneless behavior.
