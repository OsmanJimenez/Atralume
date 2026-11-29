# Catalogue: actions, indicators and foundations

Snapshot 2026-11-29. All names below are secondary entrypoints of `@osmanjimenez/atralume`. Check the entrypoint and MDX for the current symbols and exact contracts.

| Entrypoint        | Use and key consideration                                                                                                           |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `button`          | Native action button or anchor styled as a button; loading preserves a label and prevents activation.                               |
| `icon-button`     | Compact native action; provide an accessible name independent of a tooltip.                                                         |
| `fab`             | Prominent contextual action, including icon-only or extended forms.                                                                 |
| `speed-dial`      | Primary FAB with additional native actions; inspect open, focus and keyboard behavior.                                              |
| `link`            | Native anchor for navigation; use an action button for actions.                                                                     |
| `copy-button`     | Native button and clipboard composition; provide understandable success/failure feedback.                                           |
| `icon`            | Icon registry and optional Taiga engine. `icon/catalog` separates catalogue search from the default import to support tree shaking. |
| `avatar`          | Avatar and avatar-group composition; inspect image/initial fallback and accessible labeling.                                        |
| `badge`           | Compact status/count/dot indicator; a dot needs meaningful labeling.                                                                |
| `status`          | Status text and indicator; do not convey meaning through color alone.                                                               |
| `kbd`             | Native keyboard-key labels for real shortcuts.                                                                                      |
| `divider`         | Semantic separator where appropriate; inspect orientation and context.                                                              |
| `progress`        | Bar and spinner for progress or activity; distinguish determinate and indeterminate values and provide a label.                     |
| `skeleton`        | Decorative loading placeholder; use an appropriately described busy region rather than treating it as a progress announcement.      |
| `truncated-text`  | Clamp long text, with optional overflow hint; retain access to the full content.                                                    |
| `visually-hidden` | Visually hide accessible text; use focusable behavior for skip links as appropriate.                                                |

Icons, colors, typography, motion, shape, spacing, elevation, focus and surfaces also have foundations documentation under `libs/angular/src/docs` and token sources under `libs/angular/tokens/source`. Use these instead of inventing per-component visual scales.
