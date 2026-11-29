# Workflow: public API and package

1. Inspect package manifests, secondary `ng-package.json` entrypoints, root and family exports, peer dependencies, existing API checks and build targets. Identify consumers of the change and whether the symbol is public or an internal bridge.
2. Assess compatibility, SemVer, tree shaking, dependency and bundle impact. Record breaking changes and migration guidance as required. Avoid private imports or additional runtime copies; do not add dependencies without the repository's evaluation.
3. Run relevant unit, architecture, API, build and Storybook checks. Build the actual package, generate and inspect its actual npm tarball for entrypoints, types, styles, metadata and absence of tests, stories, credentials and workspace artifacts.
4. For packaging changes install the tarball into an isolated external consumer and test imports, styles and runtime behavior. Check SSR and applicable tree shaking. State exact results and remaining gaps; a workspace alias or existing dist directory alone is not an external-consumer test.
5. Follow repository authority for Git, publishing and remote settings. Local preparation does not authorize remote actions.
