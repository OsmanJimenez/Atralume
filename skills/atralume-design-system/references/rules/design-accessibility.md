# Rules: Design and accessibility

**Scope:** Components, themes, documentation examples and visual or interaction changes.

1. Apply Atralume's visual language through semantic and component tokens. Keep customization available through CSS properties rather than raw styling inputs.
2. Preserve light, dark, system and nested themes and verify relevant surface and overlay context. Use glass as a surface treatment with readable contrast and fallbacks.
3. Meet the repository's WCAG 2.2 AA target: native semantics, accessible names and descriptions, keyboard access, visible focus, correct states and relationships, touch targets and contrast.
4. Respect reduced motion and test relevant forced-color, zoom, responsive and RTL contexts. Do not use color or opacity as the only signal of state.
5. Use deterministic stories and meaningful interactions. Document exceptions locally and do not disable accessibility rules globally. Report manual keyboard and screen-reader verification honestly.
