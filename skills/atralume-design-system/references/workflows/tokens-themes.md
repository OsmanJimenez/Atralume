# Workflow: tokens and themes

1. Identify the affected consumer contract and inspect current source tokens, generator configuration, theme styles, Taiga bridge, component styles and existing override examples. Treat generated outputs as derived, not editable source.
2. Place values at the appropriate reference, system or component layer; check aliases, contrast, matching light/dark semantics and the intended scope. Map only documented public Taiga properties. Avoid raw styling inputs or private selectors.
3. Verify inheritance globally, within nested theme and surface scopes, and per instance. For portaled content inspect the documented propagation mechanism, direction, density and relevant overrides; do not assume DOM inheritance across portals.
4. Use the existing `tokens:check` and `tokens:build` scripts after checking their current behavior. Validate deterministic output and relevant stories, light/dark/system, glass fallback, reduced transparency, forced colors and reduced motion. Review resulting composited contrast and manual accessibility where applicable.
5. If public tokens change, evaluate compatibility, changelog and migration guidance, build the package and inspect the actual tarball. Record evidence and limitations; do not claim an override works based solely on source inspection.
