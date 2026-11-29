# Worked examples

These are hypothetical decision walkthroughs, not claims that tests were run or changes were made. Confirm all current APIs in the repository.

## Search with remote suggestions

Request: a form needs suggestions from a remote service. Inspect autocomplete and combobox entrypoints, MDX and forms tests. The documented autocomplete contract describes consumer-owned requests, debouncing and cancellation when remote filtering is selected. Reuse that composition before proposing a new control. Verify option identity, loading/error and empty states, keyboard selection, accessible labels, forms integration and portal theme context. Record results separately from the planned checks.

## Icon-only action

Request: review a compact action with a tooltip. Inspect the icon-button directive, current MDX and the consuming markup. A tooltip is not the accessible name: check that the button has a meaningful name and visible focus, and evaluate keyboard, disabled state, target size and relevant contrast. If the request is review-only, report findings with evidence without editing the application.

## Nested-theme dialog

Request: diagnose a dialog that looks wrong inside a nested dark theme. Trace trigger scope, overlay context propagation, token inheritance and public style imports; reproduce in a representative nested context. Distinguish a source-level hypothesis from an observed rendered defect. Verify focus restoration and the consumer's overrides if a fix is requested.
