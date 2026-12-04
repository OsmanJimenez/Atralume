# Atralume

> **Accessible Angular design system — 62 standalone components, DTCG design tokens, and adaptive themes built on top of Taiga UI 5.**

[![npm](https://img.shields.io/npm/v/@osmanjimenez/atralume.svg?logo=npm)](https://www.npmjs.com/package/@osmanjimenez/atralume)
[![Storybook](https://img.shields.io/badge/Storybook-Live%20Docs-ff4785?logo=storybook&logoColor=white)](https://atralume.osmanjimenez.dev/)
[![Angular](https://img.shields.io/badge/Angular-22-dd0031?logo=angular)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/github/license/OsmanJimenez/Atralume.svg)](LICENSE)

**Atralume** is a production-ready Angular design system that owns selectors, DTCG design tokens, theming (`light`, `dark`, `system`, and `glass` surfaces), accessibility standards (WCAG), and living Storybook documentation. [Taiga UI 5](https://taiga-ui.dev/) powers the underlying primitives and interaction patterns through clean adapters — consumers only import stable `@osmanjimenez/atralume/*` secondary entrypoints.

| Resource | Link |
| --- | --- |
| **npm Package** | [`@osmanjimenez/atralume`](https://www.npmjs.com/package/@osmanjimenez/atralume) (`v0.2.5`) |
| **Live Storybook** | [atralume.osmanjimenez.dev](https://atralume.osmanjimenez.dev/) |
| **Workspace** | Nx 23 · Angular 22 · Storybook 10 · Style Dictionary 5 |

---

## Table of Contents

- [Quick Start (Consumers)](#quick-start-consumers)
- [Component Catalog](#component-catalog)
- [Highlights in v0.2.5](#highlights-in-v025)
- [Ecosystem Adoption](#ecosystem-adoption)
- [Repository Structure](#repository-structure)
- [Development & Verification](#development--verification)
- [Documentation](#documentation)
- [License & Author](#license--author)

---

## Quick Start (Consumers)

### 1. Install the package and peer dependencies

```bash
npm install @osmanjimenez/atralume \
  @taiga-ui/core @taiga-ui/cdk @taiga-ui/kit @taiga-ui/layout \
  @taiga-ui/addon-table @taiga-ui/polymorpheus @taiga-ui/event-plugins \
  @maskito/kit
```

> Use the peer versions declared by `@osmanjimenez/atralume`; avoid bypassing peer conflicts with `--force`.

### 2. Provide Atralume and import styles

```ts
import { bootstrapApplication } from "@angular/platform-browser";
import { provideAtralume } from "@osmanjimenez/atralume";
import { App } from "./app/app";

bootstrapApplication(App, {
  providers: [provideAtralume()],
});
```

```css
/* styles.css or styles.scss */
@import "@osmanjimenez/atralume/styles/theme.css";
```

### 3. Configure theme and use standalone entrypoints

```ts
import { TuiRoot } from "@taiga-ui/core";
import { AtralumeButton } from "@osmanjimenez/atralume/button";
import { AtralumeCard } from "@osmanjimenez/atralume/card";
import { AtralumeFormField } from "@osmanjimenez/atralume/form-field";
import { AtralumeGrid, AtralumeGridItem } from "@osmanjimenez/atralume/grid";
import { AtralumeInput } from "@osmanjimenez/atralume/input";
```

```html
<html data-atr-theme="system">
  <body>
    <tui-root>
      <button atrButton type="button">Continue</button>

      <atr-form-field>
        <tui-textfield tuiTextfieldSize="m">
          <label tuiLabel>Email</label>
          <input atrInput type="email" autocomplete="email" />
        </tui-textfield>
      </atr-form-field>

      <atr-grid columns="auto" gap="md" minTrack="14rem">
        <atr-card appearance="elevated" atrGridItem>…</atr-card>
        <atr-card appearance="outlined" atrGridItem [span]="2">…</atr-card>
      </atr-grid>
    </tui-root>
  </body>
</html>
```

Enable translucent surfaces anywhere with `data-atr-surface="glass"`.

---

## Component Catalog

Atralume ships **62 public standalone Angular entrypoints** organized across key UI domains:

| Category | Components & Capabilities |
| --- | --- |
| **Actions & Identity** | `button`, `icon-button`, `fab`, `link`, `avatar`, `badge`, `icon` |
| **Forms & Inputs** | `form-field`, `input`, `textarea`, `checkbox`, `radio`, `switch`, `select`, `file-upload`, and more |
| **Overlays & Feedback** | `dialog`, `bottom-sheet`, `menu`, `snackbar`, `tooltip`, `popover`, `command-palette` |
| **Navigation** | `tabs`, `breadcrumbs`, `pagination`, `side-navigation`, `navigation-bar`, `stepper` |
| **Layout & Data** | `card`, `list`, `accordion`, `skeleton`, `grid`, `table`, `tree`, `timeline` |
| **Media & Spatial** | `image`, `gallery`, `preview`, **`image-360`** (drag, phone gyro, stereo VR without WebGL) |
| **Icons** | Structured icon registry + **`icon/catalog`** (~2,191 Taiga/Lucide names with copyable `@tui.*` codes) |
| **Design Tokens** | Authoritative DTCG JSON source compiled via Style Dictionary into CSS variables (`light`, `dark`, `glass`) |

Explore every interactive story and accessibility audit at **[atralume.osmanjimenez.dev](https://atralume.osmanjimenez.dev/)**.

---

## Highlights in `v0.2.5`

- **Full Icon Explorer:** interactive gallery with searchable, copyable `@tui.*` identifiers.
- **Image 360 Component:** panoramic viewer supporting touch/drag, mobile gyroscope, and cardboard-style stereo VR without WebGL overhead.
- **Refined Product UX:** updated Stepper, Tabs, Card, and File Upload playgrounds with strict WCAG contrast and keyboard navigation checks.
- **Tree-shakeable Packaging:** secondary entrypoints built with `ng-packagr` and verified via automated bundle, public API, and SBOM checks.

---

## Ecosystem Adoption

Atralume is the official design system powering the entire Osman Jimenez web application suite:
- **[Orbit](https://github.com/OsmanJimenez/Orbit)** — Multi-tab PWA Workspace
- **[Trazena](https://github.com/OsmanJimenez/Trazena)** — Hierarchical Knowledge Base
- **[Aivora](https://github.com/OsmanJimenez/Aivora)** — AI Resource Management Platform
- **[Fluxen](https://github.com/OsmanJimenez/Fluxen)** — Local File Processing Suite
- **[Markora](https://github.com/OsmanJimenez/Markora)** — Local-first Markdown Workspace
- **[Ritvena](https://github.com/OsmanJimenez/Ritvena)** — Multimedia Automation Studio
- **[FusaTour 2.0](https://github.com/OsmanJimenez/FusaTour_2.0)** — Interactive 360° Tourism Guide

---

## Repository Structure

```text
Atralume/
├── apps/
│   └── playground/            # Consumer verification application
├── libs/
│   └── angular/               # Publishable npm package (@osmanjimenez/atralume)
│       ├── <component>/       # Secondary entrypoints (62 components)
│       ├── tokens/source/     # Authoritative DTCG design tokens
│       ├── src/styles/        # Themes and generated CSS/SCSS artifacts
│       └── .storybook/        # Living documentation & a11y stories
├── tools/                     # Architecture, token, icon, bundle, and browser checks
└── docs/                      # Architecture, theming, releases, and migration guides
```

---

## Development & Verification

### Prerequisites

- **Node.js** `>= 24.19.0` (`.nvmrc` included)
- **npm** `>= 11.9.0`

```bash
nvm use
npm ci
npm start           # Run playground app
npm run storybook   # Launch Storybook at http://127.0.0.1:6006
```

### Key Scripts

| Command | Purpose |
| --- | --- |
| `npm run build` | Build `@osmanjimenez/atralume` with `ng-packagr` |
| `npm run build:storybook` | Build static Storybook for GitHub Pages |
| `npm run tokens:build` | Generate CSS variables and token manifest from DTCG source |
| `npm run icons:manifest` | Regenerate icon catalog metadata |
| `npm run icons:normalize` | Normalize Taiga SVG strokes for Storybook masks |
| `npm run test:unit` | Run Vitest unit test suites across the workspace |
| `npm run verify` | Full local & CI quality gate (lint, styles, tokens, architecture, tests, builds) |
| `npm run release:dry-run` | Build, audit, and pack without publishing |

---

## Documentation

- [Architecture](docs/architecture.md) · [Theming](docs/theming.md) · [Releases](docs/releases.md)
- [Component Maturity](docs/component-maturity.md) · [Changelog](CHANGELOG.md)
- [Taiga UI Migration](docs/migrations/taiga-ui.md) · [Migration Matrix](docs/architecture/taiga-ui-migration-matrix.md)
- [Deployment](docs/deployment.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

---

## License & Author

Released under the [MIT License](LICENSE). Third-party notices are documented in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

**Osman Armando Jiménez Cortés**  
[Portfolio](https://osmanjimenez.com/) · [GitHub](https://github.com/OsmanJimenez)
