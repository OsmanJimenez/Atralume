# Catalogue: navigation and overlays

Snapshot 2026-11-29. Names are secondary entrypoints of `@osmanjimenez/atralume`; companion directives, services, types and harnesses are exported by their respective entrypoints. Inspect the current source and MDX before use.

| Entrypoint         | Use and key consideration                                                                                                   |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| `accordion`        | Optional disclosure sections with header, item and panel composition.                                                       |
| `breadcrumbs`      | Hierarchical location and navigation with item, separator and overflow directives.                                          |
| `tabs`             | Switching associated panels with string IDs and activation modes; check keyboard behavior.                                  |
| `stepper`          | Multi-step flow with step and navigation controls; examine selection and validation contracts.                              |
| `navigation-bar`   | Navigation host and items; check current host selector and responsive context.                                              |
| `side-navigation`  | Navigation container, side navigation, content and related slots; current implementation uses Taiga navigation composition. |
| `pagination`       | One-based page navigation; supports link mode and first/last controls.                                                      |
| `menu`             | Commands and menu item variants, groups and trigger; not a replacement for site navigation.                                 |
| `popover`          | Interactive trigger-associated panel; use tooltip for brief noninteractive help.                                            |
| `tooltip`          | Brief noninteractive description; never the sole accessible name of its trigger.                                            |
| `dialog`           | Modal service and title/content/actions/close directives with typed data and result; inspect focus restoration.             |
| `bottom-sheet`     | Temporary lower-edge surface with typed service and structural directives; check responsive and focus behavior.             |
| `snackbar`         | Short-lived feedback via service; do not make transient feedback the only place for a critical persistent error.            |
| `command-palette`  | Composes dialog and selection/search for commands; review keyboard operation and focus.                                     |
| `content-switcher` | Mutually exclusive compact view modes; use tabs when choices own larger panels.                                             |
| `action-bar`       | Selection summary and bulk actions for multi-selection workflows.                                                           |

Portaled surfaces need the documented shared context strategy and correct theme, direction, focus, Escape, outside-click and cleanup behavior. Confirm supported behavior in the component itself rather than assuming every surface has identical features.
