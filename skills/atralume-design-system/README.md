# Atralume Design System skill

This skill guides agents working on Atralume's Angular design system, from Taiga UI composition and tokens to accessible components, documentation and package validation. It requires the Atralume repository; its current `AGENTS.md` remains authoritative.

To use it with an Agent Skills-compatible client, make this directory available through that client's manual skill installation mechanism. To import it into Aivora, manually create a ZIP containing this directory and use Aivora's import workflow. Review the contents before sharing. No service is needed to read the skill.

Example requests:

- Review an Atralume component for keyboard accessibility and theme propagation.
- Add a Taiga-backed component with stories, documentation and tests following Atralume's contracts.
- Investigate a nested-theme token override and verify the relevant public package behavior.

Start with [SKILL.md](SKILL.md); its references are loaded according to the task.

The skill includes perspectives for [architecture](references/archetypes/design-system-architect.md), [component engineering](references/archetypes/component-engineer.md), and [accessibility and design review](references/archetypes/accessibility-design-reviewer.md). Its supporting resources cover [engineering](references/rules/engineering.md), [design and accessibility](references/rules/design-accessibility.md), [delivery](references/rules/delivery.md), [architecture](references/knowledge/architecture.md), [design language](references/knowledge/design-language.md), and [verification](references/workflows/verification.md). These embedded resources guide the same agent and do not grant additional authority.

The [catalogue and source map](references/knowledge/component-catalogue.md) inventories the current entrypoints and links to family guides for [actions](references/knowledge/catalogue-actions.md), [forms](references/knowledge/catalogue-forms.md), [navigation and overlays](references/knowledge/catalogue-navigation.md), and [composition, data and media](references/knowledge/catalogue-composition.md). Follow [catalogue maintenance](references/workflows/catalogue-maintenance.md) when the library changes. The catalogue is a dated orientation aid; current source and public entrypoints govern exact contracts.

For change-specific guidance see [component work](references/workflows/component-change.md), [tokens and themes](references/workflows/tokens-themes.md) and [packaging](references/workflows/package-change.md). [Evidence and tools](references/knowledge/evidence-and-tools.md) records source precedence and observed tooling; [coverage decisions](references/knowledge/resource-coverage.md) explain included and deferred resource categories. [Evaluation cases](references/knowledge/evaluation-cases.md) and [quality-gate assessment](references/knowledge/quality-assessment.md) identify expected behavior and actual verification limits. [Worked examples](references/knowledge/worked-examples.md) illustrate reuse and review decisions.
