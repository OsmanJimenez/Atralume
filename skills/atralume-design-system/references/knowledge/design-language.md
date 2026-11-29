# Knowledge: Atralume design language

## Identity and principles

Atralume is an independent Angular design system inspired by Material Design 3 and expressed through its own contracts and identity. Its language favors clear hierarchy, luminous primary color, soft surfaces, controlled expressive shapes, subtle elevation, accessible state layers and functional motion. Taiga UI supplies the approved UI foundation; Atralume owns the brand layer. Consult current repository policy and product documentation for the specific surface before making design decisions.

## Token model

Reference values feed semantic system tokens, which feed component tokens and consumer overrides. Components should use semantic or component-level properties rather than directly hardcoding reference values. The current token source is DTCG JSON under `libs/angular/tokens/source`; the workspace compiler generates outputs. Verify the current configuration and public names before modifying it.

## Context and interaction

Light, dark, system and nested themes must resolve at the nearest context. Theme, surface, shape and brand scopes and `--atr-*` properties are part of the brand layer. Overlays require explicit context propagation because they may render outside the trigger subtree. Glass needs depth to demonstrate backdrop filtering, readable text and fallback states. Motion must communicate purpose and remain understandable when reduced.

For every visual decision, consider keyboard focus, pointer and touch states, errors, disabled state, contrast, zoom and forced colors. Avoid assuming that an automated check alone proves usability or screen-reader support.
