# Release v0.1.11 — DSH 0.3.0-rc.2 compatibility

DSH target: `^0.2.3-alpha.2 || ^0.3.0-rc.2`<br>
Node target: `^24.22.3 || >=26.13.1`<br>
React Client runtime: React 19.3 (DSH 0.3); React 18.3 remains supported by DSH 0.2.3

v0.1.11 is a compatibility release, not a search or fetch feature release. It
moves the package and browser build onto the DSH 0.3 line while keeping the
0.2.3-alpha.2 API contract.

## What changed

- DSH development and peer metadata now use `0.3.0-rc.2`; Cordis is `4.2`,
  Schemastery is `3.20`, and Node is `^24.22.3 || >=26.13.1`.
- The Web Client is compiled against React 19.3. The only React API change
  required by the 19 typings is an explicit `useRef` initial value for the
  probe abort controller.
- A save completion no longer resets a draft edited while the write was in
  flight. The clean-state sync effect skips a stale reset when the edit
  generation changed, so React 19 batching cannot discard the newer edit.
- CI and Release verification matrices run Node 24.22.3 and 24.

## Compatibility decision

`@deepseek-ai/dsh-client-ui-primitives` is still imported from the package
root, not `/client`. DSH 0.2.3 has no `/client` export, while DSH 0.3 explicitly
keeps the package root mapped to the same Client module in the browser. Using
`/client` would silently break the older supported host. The built Client
therefore requires only `react`, `react/jsx-runtime`, and the primitives root.

No settings route, provider id, adapter schema, tool schema, configuration
field, or default engine changed. Existing projects need no migration.

## DSH 0.3 upgrade guides checked

Applied or verified against the plugin surfaces:

- `v0.2.3-alpha.2/client-packages-dynamic-plugins` — root-to-client mapping and
  the `/client` recommendation; the plugin keeps the root because it supports
  both lines.
- `v0.2.3-alpha.2/react-19-client-runtime` — React 19.3 runtime and typings.
- `v0.2.3-alpha.2/responsive-standard-props` and `theme-standard-prop` — the
  plugin receives standard slot props through `ctx.slots.register`; it does not
  hand-construct them.
- `v0.2.3-alpha.2/tool-registry-roots` — `ctx.tools.register(defineTool(...))`
  remains the supported registration path.
- `v0.2.3-alpha.2/general-settings-group-slots` — the plugin registers its own
  `settings.section`; it does not replace built-in general rows.
- `v0.3.0-alpha.1/client-ui-rewind-removed` — the plugin never used `ctx.rewind`
  or the removed bundle.

CUA, Desktop, Forge, Office, Session Panel, Model catalog, and Schedule guides
were skipped because the plugin does not use those surfaces.

## Verification

Local:

- `pnpm typecheck` passes.
- `pnpm test` — 424 passed, 10 live tests skipped.
- `pnpm coverage` — 91.93% statements, 86.33% branches, 92.45% functions,
  95.69% lines.
- `pnpm build` and `pnpm pack:check` pass.

Real browser smoke tests, with isolated `DSH_HOME` profiles and the packed
tarball installed:

- DSH `0.3.0-rc.2`: Plugins lists Search Tools; Settings → Search Tools loads;
  Diagnostics shows `v0.1.11`; Overview, Search, Fetch, Research, and
  Diagnostics tabs render; no console errors or page errors.
- DSH `0.2.3-alpha.2`: Settings → Search Tools loads; Diagnostics shows
  `v0.1.11`; no console errors or page errors.

Not covered: a live search or fetch against a real public endpoint in the
browser settings page, and a second DSH profile upgrade. The adapter live
suites ran separately: 9 of 10 passed; the Brave Search probe received an
external HTTP 429, and its engine code is unchanged by this release.

## Upgrade steps

1. Upgrade DSH to `0.3.0-rc.2` (recommended) or keep a compatible
   `0.2.3-alpha.2` build.
2. Use Node.js 24.22.3 or newer, or Node 26.13.1 or newer.
3. Install `dsh-search-tools@0.1.11`; no configuration migration is required.
4. Confirm Settings → Search Tools appears and Diagnostics reports `0.1.11`.

The version is `0.1.11`. The tag-triggered release workflow re-runs the full
gate, publishes to npm, and attaches the npm tarball to the GitHub Release.
