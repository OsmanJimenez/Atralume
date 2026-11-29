# Verification and handoff

Inspect scripts and Nx targets before selecting commands. Record baseline failures separately from changes introduced by the task. Apply the repository definition of done in `AGENTS.md`; the following is a routing aid, not a replacement for its gates.

- For implementation, test public behavior and affected keyboard, ARIA, forms, focus, cleanup, SSR, hydration and zoneless paths where relevant. Use harnesses for stable observable behavior.
- For token or visual changes, check token validation and generation, consumer overrides, nested themes, relevant glass and forced-color contexts, and representative visual states.
- For components, verify deterministic stories, meaningful interactions, the accessibility gate, canonical MDX and Storybook build. Manually review keyboard and screen-reader behavior when applicable and report what was actually reviewed.
- For public API changes, review exports, compatibility and SemVer, changelog and migration guidance; build and inspect the actual npm tarball. For packaging changes also verify an external consumer. Check dependencies and tree shaking as relevant.
- Run the repository's applicable unit, architecture, build, package and Storybook checks, including its full required gates. If a check cannot run, report the exact command, outcome and impact rather than claiming completion.

Report the implemented behavior, architecture and public API decisions, commands and results, Storybook, packaging, accessibility, repository hygiene, limitations and user actions as required by `AGENTS.md`. Never perform unauthorized Git, publishing, deployment or remote configuration operations.
