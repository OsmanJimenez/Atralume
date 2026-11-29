# Resource coverage decisions

Profile: Comprehensive, scoped to developing, reviewing and consuming the Atralume design system. Reviewed 2026-11-29. The categories below describe decisions, not a claim that external tools or evaluations were executed.

| Category          | Decision                | Evidence or rationale                                                                                                                                                               |
| ----------------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Archetypes        | Reuse                   | Three existing perspectives cover system architecture, component engineering and accessibility/design review. They guide one agent and do not require delegation.                   |
| Rules             | Reuse                   | Engineering, design/accessibility and delivery rules supplement the authoritative repository policy.                                                                                |
| Modular knowledge | Extend                  | Family catalogue, design language, architecture and evidence/tools map; check source for current API.                                                                               |
| Workflows         | Extend                  | Component, theme, package, verification and catalogue maintenance workflows address recurring decisions.                                                                            |
| Tools             | Reuse                   | Repository npm/Nx scripts, Storybook and Playwright are already declared; inspect current targets and side effects before use.                                                      |
| MCP integrations  | No integration required | No Atralume-specific MCP capability is assumed; optional Taiga tooling is external and must be discovered and authorized at runtime.                                                |
| Scripts           | Deferred                | Existing workspace checks provide relevant validations. No separate skill script is necessary for this revision; catalogue drift was checked locally but is not yet enforced in CI. |
| Templates         | Reuse                   | Repository's mandatory final-report sections provide the applicable deliverable structure; avoid a competing template.                                                              |
| Examples          | Added                   | Worked examples show selection and accessibility review without presenting hypothetical results as executed work.                                                                   |
| Evaluations       | Added                   | Trigger and functional cases specify expected behavior and pass criteria; execution status is recorded separately.                                                                  |
| Dependencies      | Reuse                   | The skill requires the repository and its configured toolchain for implementation; no new npm, Aivora, MCP or skill dependency is installed.                                        |
| Documentation     | Extend                  | README, changelog, source and quality evidence support discovery and maintenance.                                                                                                   |
