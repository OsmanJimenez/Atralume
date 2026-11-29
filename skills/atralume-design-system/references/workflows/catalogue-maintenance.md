# Workflow: maintain catalogue knowledge

Use when components, entrypoints, exports, public behavior or significant design guidance change. This is a curated snapshot, not generated API documentation.

1. Discover root and nested `ng-package.json` entrypoints under `libs/angular`; distinguish public entrypoints from internal infrastructure and non-component style exports. Compare every component family with the four catalogue guides. Check additions, removals and renames explicitly.
2. Inspect affected `src/index.ts`, implementation, canonical MDX, stories, tests and package metadata. Record the actual public purpose and meaningful constraints. Treat migration matrices, old release notes and planning documents as context that may be stale. Never infer current behavior solely from a filename or proposed coverage row.
3. Update affected family rows, source-map navigation, snapshot date and any important limitations. Avoid copying full signatures, class internals or every token: those drift and belong in source or generated API metadata. Link family guides from the skill and README when adding a guide.
4. Verify each listed entrypoint exists, each current public component family is represented, and each local Markdown link resolves. Check that internal infrastructure is not presented as consumer API. For nuanced claims compare the wording to the actual implementation or documented behavior; distinguish unverified or deferred behavior.
5. Apply SemVer and preserve the skill's changelog history. Run applicable skill compatibility, portability and quality checks and report what was not tested. Do not publish or install the skill automatically.
