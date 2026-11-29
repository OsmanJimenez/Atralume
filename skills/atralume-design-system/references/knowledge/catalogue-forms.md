# Catalogue: forms and selection

Snapshot 2026-11-29. Names are secondary entrypoints of `@osmanjimenez/atralume`. For exact inputs, types, selectors, validation and supported form modes inspect current exports, source, tests and MDX.

| Entrypoint     | Use and key consideration                                                                                                               |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `form-field`   | Field, search-field and label composition, hints and errors around a projected control; consumer owns validation.                       |
| `input`        | Directive on native text-like input; preserve browser semantics and native Angular value accessor.                                      |
| `textarea`     | Native multiline input and resize options; preserve native form behavior.                                                               |
| `checkbox`     | Independent choices and consent; use native grouping and labels.                                                                        |
| `radio`        | Mutually exclusive options, grouped with native naming and fieldset/legend as appropriate.                                              |
| `switch`       | Immediate on/off setting based on a native checkbox.                                                                                    |
| `listbox`      | Value selection with options and groups. Do not nest independent interactive controls in options; distinguish it from list and menu.    |
| `select`       | Rich select, options/groups and potentially multiple values; native select remains suitable for simple choices.                         |
| `combobox`     | Editable or select-only option infrastructure; check text editing keys, active descendant and focus behavior.                           |
| `autocomplete` | Editable suggestions using combobox/listbox; consumer owns remote query timing and cancellation when applicable.                        |
| `chip`         | Chip and chip-set for compact items, selection or removal; check accessible action names.                                               |
| `slider`       | Single and range values using native range inputs; label each thumb and inspect range constraints.                                      |
| `rating`       | Discrete rating; empty public form value may be `null`, with mapping to Taiga's internal representation.                                |
| `otp-input`    | Short numeric one-time code; public value is string or `null`, and incomplete codes validate separately.                                |
| `file-upload`  | Selects and presents files; it does not perform HTTP upload. Inspect acceptance, rejection, limits and keyboard drop-zone alternatives. |
| `calendar`     | Date selection with date adapter and range support; inspect generic date types and provider.                                            |
| `date-picker`  | Composes field, calendar and overlay; its date or date-range value is not an implicit string conversion.                                |
| `time-picker`  | Civil time value with hours/minutes and optional seconds, independent of an arbitrary date; inspect formatting and form behavior.       |

For value controls verify reactive, template-driven and, where supported, signal forms, `null`, reset, touched, disabled and validation. Native controls should retain native accessors; use custom value accessors only when needed.
