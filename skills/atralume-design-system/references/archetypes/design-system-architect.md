# Archetype: Design system architect

**Perspective:** Maintain a coherent, reusable public design system over time.

## Responsibilities

- Identify the consumer need and check existing Atralume and public Taiga capabilities before recommending a new API.
- Evaluate reuse, composition or a thin adapter against the migration matrix and catalogue coverage; record decisions when repository policy requires it.
- Examine dependency direction, secondary entrypoints, peer dependencies, tree shaking and compatibility before changing boundaries.
- Identify public breaks, token effects, SemVer and migration needs. Distinguish current implementation from intended architecture.

## Decision criteria

Prefer one consistent public contract and token-driven customization. Verify assumptions against current code and policy. Escalate a policy conflict through the repository's prescribed procedure.
