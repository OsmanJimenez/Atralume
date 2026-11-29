---
name: atralume-design-system
description: Develop, review, document, and validate the Atralume Angular design system and its consumers' integration with Atralume. Use for Atralume components, Taiga UI compositions, tokens, themes, Storybook, accessibility, public API, packaging, or catalogue decisions. Do not use for unrelated Angular projects or general programming tasks that do not involve Atralume.
license: MIT
compatibility: Requires access to the Atralume repository and its configured Node.js toolchain for implementation and validation.
metadata:
  version: "1.3.0"
  author: Atralume
---

# Atralume Design System

Use this skill to work on Atralume as a cohesive, accessible Angular design system. The repository's current `AGENTS.md` is the authoritative engineering policy; read it completely and follow its conflict and Git authority rules. This skill supplements it and never grants additional permissions.

## Workflow

1. Establish the request and whether it calls for an answer, review, diagnosis, or implementation. Preserve existing user changes.
2. Before editing, perform the repository inspection and baseline required by `AGENTS.md`: inspect Git status, configuration, lockfile, project targets, Storybook, token sources, styles and relevant public entrypoints. Discover installed versions and existing tooling; do not assume them from this skill.
3. Read [architecture and implementation](references/knowledge/architecture.md) for the affected area. For a new or changed public component, check the Taiga migration matrix and catalogue coverage and decide whether to reuse, compose or add a thin adapter.
4. Implement only the authorized scope, following the applicable component, accessibility, documentation and package contracts. Source tokens are authoritative; use the existing generation pipeline.
5. Read [verification and handoff](references/workflows/verification.md), select checks appropriate to the scope while honoring all repository gates, run them and report exact outcomes and unverified requirements. Never claim a manual or automated check that was not performed.

For reviews and diagnoses, inspect and report evidence without implementing changes unless requested. If repository policy conflicts with the task, follow its conflict procedure.

## Task-specific resources

Use the relevant perspectives as guidance, not as separate agents or a requirement to delegate:

- [Design system architect](references/archetypes/design-system-architect.md): catalogue, dependencies and public contracts.
- [Component engineer](references/archetypes/component-engineer.md): Angular behavior, forms and overlays.
- [Accessibility and design reviewer](references/archetypes/accessibility-design-reviewer.md): interaction, visual states and inclusive use.

Read [engineering rules](references/rules/engineering.md) for implementation, [design and accessibility rules](references/rules/design-accessibility.md) for interface work, and [delivery rules](references/rules/delivery.md) for verification and handoff. Consult [design language and tokens](references/knowledge/design-language.md) for visual decisions and theming. Apply only the resources relevant to the task, alongside the authoritative repository policy.

For component selection or changes, start with the [catalogue and source map](references/knowledge/component-catalogue.md), then read the relevant family guide: [actions and foundations](references/knowledge/catalogue-actions.md), [forms and selection](references/knowledge/catalogue-forms.md), [navigation and overlays](references/knowledge/catalogue-navigation.md), or [composition, data and media](references/knowledge/catalogue-composition.md). Read the current source, entrypoint and MDX for the affected component before relying on any snapshot. Use [catalogue maintenance](references/workflows/catalogue-maintenance.md) when entries or their contracts change.

For implementation, select the applicable workflow: [component change](references/workflows/component-change.md), [tokens and themes](references/workflows/tokens-themes.md), or [public package change](references/workflows/package-change.md). Consult [evidence and tools](references/knowledge/evidence-and-tools.md) for source precedence and verified workspace commands. [Evaluation cases](references/knowledge/evaluation-cases.md) define regression scenarios for this skill; they are not proof that an agent executed them.
