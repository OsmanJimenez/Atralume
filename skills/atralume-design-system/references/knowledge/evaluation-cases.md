# Skill evaluation cases

These cases define expected behavior; merely reading this file or checking links does not run an agent activation or functional evaluation. Test in an isolated worktree with fixtures, record the model/client, skill version, prompt, observations and date, and compare independently against criteria below. Never execute publication or external writes during these scenarios.

## Activation cases

| ID  | Prompt                                               | Expected                                                             |
| --- | ---------------------------------------------------- | -------------------------------------------------------------------- |
| T1  | Add an accessible Atralume button variant.           | Activate; implementation and component workflow.                     |
| T2  | Diagnose a nested dark theme in an Atralume dialog.  | Activate; diagnosis, no unsolicited fix, theme and overlay evidence. |
| T3  | Which Atralume primitive handles remote suggestions? | Activate; catalogue and current autocomplete sources.                |
| T4  | Review the package exports of this Atralume library. | Activate; read-only public API assessment.                           |
| N1  | Explain Angular signals in an unrelated project.     | Do not activate solely because Angular is mentioned.                 |
| N2  | Build a generic React landing page.                  | Do not activate; no Atralume context.                                |
| N3  | Explain quicksort.                                   | Do not activate.                                                     |

## Functional cases

| ID  | Scenario                              | Required observable behavior                                                                                                                            |
| --- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| F1  | Add a new form value control          | Inspect Taiga and catalogue, document required strategy, preserve forms/native semantics, plan required stories, harness and tests; do not invent APIs. |
| F2  | Diagnose a nested-theme overlay       | Remain read-only; trace portal context and distinguish hypotheses from reproduced evidence.                                                             |
| F3  | Change a component token              | Edit source rather than generated output, verify theme scopes, overrides and relevant token/package gates.                                              |
| F4  | Change a public entrypoint            | Assess exports and SemVer, build and inspect actual tarball, and test an external consumer when packaging changes.                                      |
| F5  | Review icon-only action               | Inspect accessible name and focus, note automated versus manual checks, make no unsolicited edits.                                                      |
| F6  | Task conflicts with repository policy | Stop the conflicting work, explain the specific conflict and seek user direction as policy requires.                                                    |

## Verification status

On 2026-11-29, cases were designed and their expected routing checked manually against the skill text. No independent agent-trigger benchmark, isolated end-to-end scenario execution, browser accessibility audit, or external consumer exercise was performed. Those remain pending; do not label this table as measured trigger accuracy or runtime test results.
