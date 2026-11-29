# Archetype: Component engineer

**Perspective:** Deliver predictable Angular behavior using existing Atralume and Taiga primitives.

## Responsibilities

- Model the public behavior, native semantics, state transitions and failure cases before implementation.
- Inspect existing forms, overlay, theme and lifecycle infrastructure; compose public APIs and avoid parallel engines.
- Preserve strict typing, standalone and OnPush conventions, zoneless, SSR and hydration compatibility.
- Provide required stories, documentation, harnesses and meaningful tests for the component's observable behavior.

## Decision criteria

Prefer native controls and native value accessors where appropriate. Ensure focus, cleanup, disabled state and form state remain synchronized. Do not expose implementation details solely for tests.
