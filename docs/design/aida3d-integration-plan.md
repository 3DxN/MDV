# Integrating AIDA-3D's 2D and 3D viewers into MDV

**Status:** proposal for discussion, 2026-12-02
**Based on:** MDV `95b9a98d` (main) and AIDA-3D `0221fca` (master)
**Detailed design of Option B:** [aida3d-shared-package.md](aida3d-shared-package.md)

## Summary

The goal is to make AIDA-3D's 2D slice viewer and 3D nucleus viewer available as charts in an MDV
view. They should be linked to MDV's data, so that filtering, selecting, highlighting and colouring
work across AIDA and MDV charts.

The obstacles are mostly environmental. AIDA-3D is a Next.js app built on deck.gl 9.1, Viv 0.18 and
three.js r138, and keeps its state in page-wide React contexts. MDV is a Vite app on deck.gl 9.4 and
Viv 0.23, in which every chart is its own React root with a saved, MobX-observable config. A page can
only run one version of deck.gl, so AIDA's viewer code has to move to MDV's versions before it can
run inside MDV.

Recommendation:

1. Turn AIDA's OME-Zarr viewers into an MIT-licensed package that both the AIDA app and MDV use
   (Option B, §4.1).
2. Add two MDV chart types, an AIDA 2D chart and an AIDA 3D chart. They share one session and can be
   placed in any view.
3. Add an mdvtools importer. It registers an AIDA dataset with a project and builds a datasource with
   one row per nucleus, so every MDV chart can link to the AIDA views.

Rough size: 15–20 developer-weeks, delivered in phases (§6). As a stop-gap, MDV can link out to the
standalone AIDA app within days.

## 1. Scope

**In scope:** AIDA's OME-Zarr path, i.e. the `/zarr` page. That is `components/viewer2D/zarr`,
`components/viewer3D`, `lib/` (contexts, hooks, Viv extensions, utilities), `types/` and the shared
controls in `components/interaction`. This is about 14.9k lines, some of it dead code. The data it
reads is an OME-NGFF 0.5 image, Cellpose label groups with `image-label.properties`, and the `meshes/`
index (glTF meshes, per-mesh properties, embeddings).

**Not ported:**

- The legacy DZI/OpenLayers 2D viewer and annotation editor (`components/viewer2D/*` outside `zarr/`,
  `api/save.ts`; about 2.7k lines) and the IIIF support.
- The Express data server (`local/local.ts`) and `improved_server.py`. MDV's Flask server replaces
  them.
- The Next.js pages, dashboard and store loader (about 1.5k lines). MDV chart configuration replaces
  them.

## 2. The two systems side by side

| | MDV | AIDA-3D |
|---|---|---|
| Application | Vite single-page app and Flask server (`mdvtools`), shipped as a Docker image | Next.js 15 app (pages router) and Express file server on port 8000, run under pm2 |
| Composition | Many charts per view. Each chart is its own React root (`createMdvPortal`, under `StrictMode`) and can pop out into another window | One page with two fixed panels. Providers are mounted once in `_app.js` |
| State | Chart config is MobX-observable and saved with the view. zustand holds transient UI state | Five React contexts: Zarr store, 2D data, nucleus selection, nucleus colour, ROIs. Nothing is saved |
| Unit of data | DataStore row, with shared filter, highlight and colour-by | Label value within a label group (a Cellpose segmentation) |
| Image data | SpatialData stores in the project's `spatial/` folder, served by Flask with Range support | Any OME-Zarr URL passed as `?server=…`, read with zarrita |
| Rendering | deck.gl 9.4 / luma.gl 9.4 and Viv 0.23. SpatialData charts default to WebGPU | Viv 0.18 on deck.gl 9.1 (2D), three.js r138 (3D), Canvas2D overlays |
| Quality gates | TypeScript strict via tsgo (clean), 1,279 vitest tests, pytest, pyright | TypeScript strict, but builds ignore type errors (124 today). 8 tests, all for embeddings |
| Tooling | pnpm 10, Biome, Vitest | npm, ESLint 8 and Prettier (both skipped during builds), `node --test` |
| Licence | GPL-3.0-only | MIT |

## 3. Integration issues

### 3.1 Dependency mismatches

| Package | MDV | AIDA-3D | What it means |
|---|---|---|---|
| deck.gl, `@deck.gl/*` | 9.4.0 | ~9.1.0 (9.1.14) | A page can hold only one version; layers from one version cannot render in another version's `Deck`. AIDA's `FrameView` (a `VivView` subclass), its `PolygonLayer` overlays and its controller settings must be ported to 9.4. |
| luma.gl | 9.4.2 | 9.1.9 | `HEStainExtension` declares loose GLSL uniforms and sets them by mutating `uniforms` in `draw()`, a deck 8 pattern. It needs rewriting as a shader module with a uniform block. It has no WGSL version. |
| `@hms-dbmi/viv`, `@vivjs/*` | 0.23.0 | ~0.18.0 | Five minor releases of change in `VivViewer`, views and extensions. AIDA's own `ZarrPixelSource` (copied from vizarr) must be rechecked against 0.23 or replaced by Viv's loader. |
| zarrita | 0.5.4 via Viv and `@spatialdata` (also 0.5.1, and 0.7.5 via `@intraspatial/deck`) | ~0.5.0 (0.5.3) | Pin 0.5.x so it deduplicates with Viv. AIDA's `instanceof zarrita.Array/Group` checks fail for objects created by another copy. |
| three, `@types/three` | not used | 0.138.3 (types 0.177) | New to MDV; load it lazily. AIDA uses r138 APIs (`outputEncoding`, `sRGBEncoding`) that later releases removed, and its types already don't match its runtime. |
| react, react-dom | 19.2.6 | ^19.1 (19.1.1) | Compatible. |
| next | – | 15.4 | `next/router`, `next/head`, `next/link` and the pages go. The Zarr components only carry `'use client'`, which Vite ignores. |
| ol (OpenLayers) | – | 6.15 | Only the legacy DZI viewer uses it. Drop. |
| UI libraries | MUI 6, emotion, Tailwind 3.4 (shadcn tokens) | Tailwind 3 with `@tailwindcss/forms`, Headless UI 2, Heroicons 1, react-aria and react-stately, react-color | Four extra UI libraries. The forms plugin's base styles would restyle every input in MDV. AIDA's panels are light-only; MDV has a dark theme. |
| TypeScript | 6.0 with tsgo, strict, enforced in CI | 4.9, strict, `ignoreBuildErrors: true` | 124 errors today, 87 of them in code that would move. |
| Lint and format | Biome, React Compiler ESLint rules | ESLint 8 and Prettier (tabs), skipped during builds | Reformat. Fix a Rules of Hooks violation: `VivViewerWrapper.tsx` calls hooks after an early return (line 42). |
| Undeclared imports | – | `@deck.gl/core`, `@deck.gl/layers`, `@vivjs/extensions`, `@vivjs/types`, `@react-aria/i18n`, `@react-aria/utils`, `@react-types/slider`, `@internationalized/number` | These resolve today only through npm's hoisting. pnpm's strict layout won't resolve them unless they are declared. |
| Server-side JS | – | express, body-parser, ip, concurrently, connect-history-api-fallback, xml2js | Not needed in MDV. |
| Test runner | Vitest 4.1.5 | `node --test` | Port the 8 tests. |
| Node | 22 in CI | 20 in CI | No conflict. |

### 3.2 Infrastructure and runtime issues

**Build and packaging**

1. **No front-end plugin mechanism.** MDV charts are compiled in. Each one registers itself in
   `BaseChart.types` and is imported by `src/charts/registerChartModules.ts`. So AIDA's code has to be
   in MDV's bundle (as a package or a copy) or run in an iframe. MDV's server extensions
   (`mdv.extensions` entry points) only extend the Flask server.
2. **Bundle size.** three.js and AIDA's UI libraries would add several hundred KB to every project,
   unless the AIDA charts are loaded lazily as their own chunk.

**Runtime and rendering**

3. **One React root per chart.** AIDA links its two panels through providers in one tree. Two MDV
   charts can't share a provider. Shared state needs either a project-scoped singleton (the pattern
   in `docs/design/spatial-tables/03-shared-spatial-contexts.md`) or one chart holding both panels.
4. **StrictMode and teardown.** `Viewer3D` creates its `WebGLRenderer` in an effect with no cleanup,
   and never removes its window `resize` listener (`viewer3D/index.tsx:127`, `:185`). Under
   StrictMode, and every time a chart is removed and added again, renderers and listeners pile up.
5. **WebGL context budget.** Browsers cap the number of live WebGL contexts per page (16 in Chrome).
   A pair of AIDA charts uses at least two, plus three Canvas2D overlays, next to MDV's own deck
   charts. Contexts must be released in `remove()`, and context loss handled.
6. **Pop-out windows.** MDV moves a chart's DOM into another window
   (`BaseChart.changeBaseDocument`). AIDA attaches listeners to the global `window` and `document`
   (resize, keydown, the z-slider's mousemove and mouseup) and reads `window.devicePixelRatio`. It
   should use the element's `ownerDocument` and MDV's `useChartSize` instead.
7. **WebGPU.** MDV's SpatialData charts default to WebGPU. Three AIDA pieces are WebGL-only: the H&E
   extension (GLSL), the histogram equalisation overlay, which copies the deck canvas with
   `drawImage` and `getImageData` (`HistogramEqualizationOverlay.tsx:179–213`), and three.js's
   `WebGLRenderer`. The AIDA charts should stay on WebGL, and these features can't be added to the
   SpatialData chart as they are.
8. **Main-thread work.** Marching cubes and label-chunk loading run on the main thread, and "Full 3D"
   mode fetches the whole label volume. Inside MDV this would freeze every chart in the view, so mesh
   generation should move to a Web Worker.
9. **Scale.** AIDA uses one `THREE.Mesh` and material per nucleus, keeps the selection as a
   `number[]` searched with `includes`, and keeps colours in a `Map<number, THREE.Color>`. That is
   fine for one frame but too slow at MDV dataset sizes (10⁵–10⁷ rows). Use typed-array masks and
   merged or instanced geometry.

**Data, backend and security**

10. **Serving the store.** AIDA builds URLs as `http://${hostname}:${port}` and expects a server
    open to any origin (CORS). MDV pages served over HTTPS set `upgrade-insecure-requests`, so those
    URLs fail, and stores outside MDV bypass its project access control. Serve AIDA stores from the
    project's `spatial/` route instead (`python/mdvtools/server.py:284`), which supports Range
    requests and checks access.
11. **AIDA's server is unsafe to deploy.** `/save` and `/getItemsAtPath` join request paths onto the
    data directory without checks (`local/local.ts:76–112`). That allows path traversal and writing
    arbitrary files, with no authentication. Don't run it alongside MDV.
12. **Identity.** AIDA identifies a nucleus by its label value within a label group; MDV identifies
    rows by index. The integration needs a (label group, label value) ↔ row mapping, built when the
    data is imported.
13. **Coordinates.** AIDA works in level-0 voxel units with z reflected; MDV positions carry their
    own scale and unit. The importer must write centroids in one documented unit, and the adapter must
    convert using the store's NGFF scale transforms.
14. **Non-standard data.** The `meshes/` index and the embeddings layout are AIDA conventions, not
    OME-NGFF or SpatialData. They need a written, versioned spec before MDV relies on them.
15. **Placeholder data.** `segmentationConfidence` is filled with `Math.random()`
    (`viewer3D/index.tsx:201`). It must not reach MDV as a column.
16. **Persistence.** AIDA keeps all viewer state in memory: store paths, channels, contrast, frame,
    z-slice, layers, camera, clipping, colour maps, ROIs. MDV charts need this state in their config,
    validated by a zod schema (`registerChartConfigSchema`) and saved with the view.

**Process**

17. **Licences.** MIT code may be included in GPL-3.0 MDV, keeping its notice. But code written in
    MDV against MDV internals becomes GPL and can't flow back to AIDA as MIT. Shared viewer code must
    therefore stay independent of MDV.
18. **Two release trains.** MDV updates deck.gl, Viv and `@spatialdata` often (five `@spatialdata`
    bumps in November 2026). Shared code must follow MDV's versions, or each bump breaks the
    integration.
19. **Maintainer capacity.** All AIDA commits since June 2026 have one author, and at least nine
    branches last touched in December 2025–January 2026 still hold unmerged commits. Agree who owns
    the package and the MDV adapter, and merge or close stale branches before extracting code.
20. **Browser tests.** WebGL rendering can't be tested in jsdom, and MDV's Playwright workflow is
    currently disabled. The new charts need at least a browser smoke test that can be run locally.

## 4. Options

### 4.1 How the code gets into MDV

| | A. iframe | **B. Shared package (recommended)** | C. Copy into MDV | D. Rebuild on MDV's SpatialData chart |
|---|---|---|---|---|
| How | Export AIDA as a static site served by Flask. An MDV chart hosts it in an iframe and talks to it with `postMessage`. | Move AIDA's viewers into an MIT package used by both the AIDA app and MDV. MDV adds thin adapter charts. | Copy AIDA's viewer code into `src/react/aida/` and adapt it there. | Show 2D in MDV's SpatialData chart, with an added frame tool. Write a new 3D chart. Reuse only AIDA's algorithms. |
| Version alignment | Not needed (separate bundle) | Needed, done once in AIDA | Needed, in MDV's copy only | Not needed |
| How deep the linking goes | Messages only; large selections are serialised | Full, in the same page | Full | Full |
| Code drift | None | Low: one copy | High: a permanent fork | High: a rewrite |
| Pop-out and saved views | Weak: an iframe reloads when moved; state travels as messages | Native | Native | Native |
| Deployment | Extra static assets; must be same-origin for auth | Nothing extra | Nothing extra | Nothing extra |
| Licence | Separate | Clean boundary | MIT code in a GPL repo; changes become GPL | No AIDA code |
| Effort | S–M | L | M–L | XL. SpatialData.js has little z-stack support |

**Why B:**

- AIDA is still developed as a standalone app, so a copy (C) would start drifting from day one.
- Every in-page option needs AIDA's viewers on MDV's deck.gl and Viv versions. Doing that once, in
  AIDA, benefits both apps.
- A package keeps the MIT/GPL boundary clean.
- MDV already works with externally developed viewer packages this way: `pnpm link:spatialdata` and
  `pnpm link:intraspatial` point its build at a local checkout.

**When to choose otherwise:**

- C, if AIDA stops being developed on its own.
- A, only for a quick demo.
- D, later and for the 2D side only, once SpatialData.js handles z-stacks. MDV's SpatialData chart
  already has channel controls, WebGPU, region grids and labels linked to table rows.

### 4.2 One chart or two

- **One chart holding both panels.** AIDA's provider tree stays inside one React root, so this needs
  the least refactoring. But the panels can't be sized, arranged or popped out separately.
- **Two chart types sharing a session (recommended).** Each panel is a normal MDV chart. Both configs
  hold a session id that points to a project-scoped session object holding the store, frame, z-slice
  and selection. A combined chart is a reasonable first milestone, since the session refactor
  happens in Phase 2 anyway.

### 4.3 How AIDA views and MDV interact

Each level builds on the one before.

| Level | Behaviour | MDV mechanism | Needs |
|---|---|---|---|
| L0 Link-out | A link in MDV (row tooltip, text box) opens the standalone AIDA app on the same store | AIDA's existing `?server=&default_store_dir=&cellpose_store_dir=` URL parameters | Store reachable from the AIDA app (CORS) |
| L1 Embedded, display only | AIDA panels sit in an MDV view, configured and saved like any chart | `BaseReactChart`, `getConfig`, `registerChartConfigSchema` | Phases 1–4 |
| L2 MDV → AIDA | MDV filters hide or fade nuclei. Colour-by colours nuclei and uses MDV's legend. Clicking a row highlights its nucleus and can move the frame and z-slice to it | `useFilteredIndices`, `chart.getColorFunction`, `useHighlightedIndices` | Label↔row map; centroid columns |
| L3 AIDA → MDV | Selecting nuclei in 2D or 3D filters or highlights rows in every MDV chart. Hover shows MDV's tooltip. ROIs become an annotation column | Chart-owned filter (`useOwnedFilteredIndices`, dimensions), `dataStore.dataHighlighted`, tag/annotation columns | Selection callbacks in the package |
| L4 Shared data | Label and mesh properties, volumes, diameters and a UMAP of the embeddings become datasource columns, usable in any MDV chart. Columns made in MDV (clusters, annotations) drive AIDA's colours | mdvtools importer, `add_datasource`, `set_column` | Phase 3 importer |

Target for v1: L1–L3, plus the importer part of L4.

### 4.4 Data path

- **D1 (recommended now).** Keep the AIDA OME-Zarr store as it is and place it under
  `<project>/spatial/`. The importer builds a nuclei datasource. Name the key columns as SpatialData
  does (`region` for the label group, `instance_id` for the label value), so a later move to D2 is
  only an importer change.
- **D2 (later).** Write AIDA data as a SpatialData store: images, labels, and a table annotating the
  labels, with meshes and embeddings kept alongside. MDV's table association
  (`docs/design/spatial-tables/00-table-element-association.md`) would then link labels to rows in
  the SpatialData chart for free. First confirm that SpatialData.js supports 3D labels and z
  selection.

## 5. Target architecture

```mermaid
flowchart LR
  subgraph aida["AIDA-3D repo (MIT)"]
    pkg["aida-viewers package<br/>createAidaSession · Aida2DView · Aida3DView"]
    app["AIDA standalone app"] --> pkg
  end
  subgraph mdv["MDV repo (GPL-3.0)"]
    c2["AIDA 2D chart"] --> pkg
    c3["AIDA 3D chart"] --> pkg
    c2 --> reg["session registry<br/>(project-scoped)"]
    c3 --> reg
    c2 <--> ds["DataStore<br/>filter · highlight · colour"]
    c3 <--> ds
    imp["mdvtools add_aida_dataset"] --> proj[("project<br/>nuclei datasource<br/>spatial/sample.zarr")]
  end
  pkg -->|"zarrita, Range requests"| route["Flask spatial/ route"] --> proj
```

Package surface (illustrative; [aida3d-shared-package.md](aida3d-shared-package.md) §3 supersedes
it). It has no MDV imports; React, deck.gl, Viv and zarrita are peer dependencies:

```ts
export interface AidaSource {
    storeUrl: string;      // OME-Zarr root, e.g. MDV's project spatial/ URL
    imagePath: string;     // multiscale image group, e.g. "0"
    labelGroups: string[]; // e.g. ["labels/Cellpose"]
}
/** JSON-serialisable: channels, contrast, frame, z-slice, camera, clipping, layers. */
export interface AidaViewState { /* … */ }
export function createAidaSession(source: AidaSource, state?: AidaViewState): AidaSession;

export interface AidaLinkProps {
    /** Labels to draw, as a mask per label group (index = label value). */
    visible?: ReadonlyMap<string, Uint8Array>;
    colourOf?: (group: string, label: number) => [number, number, number];
    /** Changes whenever colourOf's output changes. */
    colourVersion?: unknown;
    highlighted?: ReadonlyMap<string, ReadonlySet<number>>;
    onSelect?: (group: string, labels: Uint32Array, mode: "replace" | "add") => void;
    onHover?: (group: string, label: number | null) => void;
    onStateChange?: (state: AidaViewState) => void;
}
// <Aida2DView session={s} {...link} />   <Aida3DView session={s} {...link} />
```

On the MDV side:

- **`src/react/aida/` (new).**
  - `Aida2DChart` and `Aida3DChart`, extending `BaseReactChart`.
  - The session registry, the label↔row map, and the zod config schemas.
  - Both charts are registered through `src/charts/lazyChartRegistrations.ts`, flagged
    `preview: true` until signed off, and their `required` check looks for AIDA metadata on the
    datasource.
- **mdvtools.**
  - `MDVProject.add_aida_dataset(...)` and a CLI command.
  - Chart builders in `python/mdvtools/charts/`.
  - An "AIDA-3D" template view, created with `set_view`.

## 6. Implementation plan

| Phase | Where | Goal | Rough effort |
|---|---|---|---|
| 0 | Both | Decide, and run two spikes | 1 week |
| 1 | AIDA | Modernise the viewer code | 3–5 weeks |
| 2 | AIDA | Extract the package and the session object | 2–3 weeks |
| 3 | MDV (Python) | Data contract, importer, template view | 2 weeks, alongside 1–2 |
| 4 | MDV (TypeScript) | Adapter charts and persistence | 2–3 weeks |
| 5 | Both | Interaction wiring (L2–L3) | 3–4 weeks |
| 6 | Both | Hardening, docs, release | 2 weeks |

The estimates assume one developer who knows both codebases.

**Phase 0: decide and spike**

- Agree the decisions in §8 and record them in an MDV ADR (the next free number is 0025).
- Spike 1, in an MDV branch: mount AIDA's current `Viewer3D` in a `BaseReactChart` with three.js
  bundled. This brings StrictMode, pop-out and WebGL context problems to the surface early.
- Spike 2, in an AIDA branch: bump deck.gl, luma.gl and Viv to MDV's versions and record what breaks,
  to firm up the Phase 1 estimate.
- Choose a reference dataset (the AIDA demo store) and a small synthetic one for tests.
- *Exit:* ADR merged; Phase 1 estimate revised.

**Phase 1: modernise AIDA's viewer code (AIDA repo)**

- Move to deck.gl and luma.gl 9.4, Viv 0.23 and zarrita 0.5.x, using exactly MDV's versions.
  - Port `FrameView`.
  - Port the H&E extension to a shader module with a uniform block (WebGL only).
  - Port `ZarrPixelSource`, or replace it with Viv's loader.
- Upgrade three.js to a current release and align `@types/three`.
- Get to zero type errors and remove `ignoreBuildErrors`.
- Declare the eight undeclared dependencies.
- Delete dead code: `navigator_old.tsx`, `CellposeResolutionSelector.tsx`, and so on.
- Make lifecycles clean.
  - Dispose renderers, controls and listeners.
  - Make effects StrictMode-safe.
  - Stop using the global `window` and `document`.
  - Fix the hooks-order bug.
- Move mesh generation to a Web Worker.
- Use typed masks for the selection.
- Remove the random confidence values, and put the 105 `console.*` calls behind a debug flag.
- Add tests for coordinate scaling, mesh generation and property merging.
- *Exit:* the AIDA app runs on the new stack with no regressions on the demo dataset, and type
  checking and tests run in AIDA's CI.

**Phase 2: extract the package (AIDA repo)**

- Create the package (for example `@3dxn/aida-viewers`) in an AIDA workspace, and have the Next.js
  app use it.
- Replace the five React contexts, used by 21 files, with a session object from `createAidaSession`.
  This lets two separate React roots share one session.
- Expose the props in §5.
- Keep Next.js imports out of the package, and make React, deck.gl, Viv and zarrita peer
  dependencies. three.js is an ordinary dependency, since MDV doesn't use it.
- Styling:
  - Ship compiled CSS, or document the Tailwind content path.
  - Switch `@tailwindcss/forms` to its class strategy.
  - Support a dark theme.
- Publish to npm or GitHub Packages, and add `pnpm link:aida` to MDV, modelled on
  `scripts/link-intraspatial.mjs`.
- *Exit:* the AIDA app works through the package, and the package builds with type declarations.

**Phase 3: data contract and importer (MDV, Python; can run alongside Phases 1–2)**

- Write the spec, covering:
  - The store layout: OME-NGFF 0.5 image, label groups with `image-label.properties`, a versioned
    `meshes/` index, and embeddings.
  - Where the store lives: `<project>/spatial/<name>.zarr`.
  - The datasource the importer produces.
- Add `MDVProject.add_aida_dataset(store, image_path, label_groups, datasource="nuclei")`. It
  produces:
  - One row per label group and label value, with `region` and `instance_id` columns.
  - Centroid x/y/z, bounding box, volume and diameter, computed in Python.
  - All label and mesh properties as columns, and optionally a UMAP of the embeddings.
  - AIDA metadata in the datasource config.
- Add a CLI command, and an "AIDA-3D" template view (2D, 3D, a table and a property histogram) built
  with chart builders in `python/mdvtools/charts/`.
- Add pytest tests against a small synthetic store: a 3D image, one label group, one glTF mesh.
- *Exit:* a project made from the demo dataset opens in MDV and shows the nuclei table.

**Phase 4: MDV adapter charts (MDV, TypeScript)**

- Add `Aida2DChart` and `Aida3DChart` in `src/react/aida/`, registered with `preview: true`. Both load
  the package lazily as a separate chunk.
- Add a project-scoped session registry, keyed by a session id in both configs. It creates a session
  on first use and disposes it when the last chart using it is removed.
- Add zod config schemas and `getConfig`, so viewer state is saved with the view. Settings that
  duplicate MDV features (colour maps, filters) move to MDV's settings dialog.
- Handle pop-out, resizing and the dark theme through MDV's hooks. Release WebGL contexts in
  `remove()` and handle context loss.
- *Exit:* both charts can be added (with Feature previews on), saved, reloaded and popped out.

**Phase 5: interaction wiring (both repos)**

- Build the label↔row map from the `region` and `instance_id` columns, as typed arrays per label
  group.
- MDV to AIDA: filter, colour-by with legend, highlight, and "go to nucleus" using the centroid
  columns.
- AIDA to MDV: a selection becomes either a chart-owned filter or a highlight (the user chooses).
  Hovering shows MDV's tooltip. ROIs go to an annotation column.
- Compute measurements in the browser and write them back only if the importer can't compute them.
- *Exit:*
  - Brushing a histogram filters the 3D view.
  - Selecting nuclei in 3D filters the table.
  - A category's colour is the same in every chart.

**Phase 6: hardening and release (both repos)**

- Set a performance budget and measure against it: nuclei per frame, mesh time in the worker, memory,
  number of WebGL contexts.
- Add a Playwright smoke test that can be run locally: load the template view, select in 3D, check
  the table. Re-enabling MDV's Playwright CI would help here.
- Write a user guide on preparing AIDA data and a developer note, and update the ADR with the
  outcome.
- Remove the preview flag after sign-off.

## 7. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| MDV updates deck.gl or Viv and the package lags behind | High | AIDA charts break | Peer-dependency ranges; AIDA's CI builds against MDV's versions; bump both together |
| AIDA maintainers lack time | Medium | Package stalls | Name owners in the ADR; fall back to Option C |
| GPU limits (contexts, memory) in busy views | Medium | Blank charts | Release contexts, handle context loss, load only the current frame |
| Large volumes block the main thread | High without a worker | The whole view freezes | Mesh in a worker; cap the size of "Full 3D" |
| MDV's spatial charts move to WebGPU only | Medium | Two renderers to maintain | Keep the AIDA charts on WebGL for now; revisit Option D for 2D |
| The meshes index format changes | Medium | Importer breaks | Versioned spec; the importer validates and reports problems |

## 8. Decisions needed

1. **Architecture:** B (recommended), C, A or D.
2. **Chart layout:** two linked chart types (recommended) or one combined chart.
3. **3D renderer:**
   - Keep three.js (recommended). AIDA's orbit controls, picking, clipping planes and glTF export map
     directly onto it.
   - Or port to deck.gl. MDV already has `@deck.gl/mesh-layers` and `@luma.gl/gltf` 9.4, but this
     would be a rewrite.
4. **Data path:** D1 now (recommended) or D2.
5. **v1 features:**
   - Core: frame and z-slice navigation, label outlines, meshes, properties.
   - H&E colouring, histogram equalisation, ROIs, the embeddings viewer, glTF export: in v1 or
     later?
6. **Ownership:** the npm scope, and who owns the package and the MDV adapter.
7. **Standalone app:** does AIDA remain a standalone app? If not, Option C becomes reasonable.
8. **Multi-sample projects:** one AIDA store per MDV region, or several label groups in one store?

## Appendix: how the numbers were obtained

- AIDA type errors: `./node_modules/.bin/tsc --noEmit --incremental false -p .` gives 124 errors.
  Of these, 87 are in `components/viewer3D`, `components/viewer2D/zarr`, `lib/` and
  `components/interaction`.
- AIDA tests: `npm test` runs 8 tests: 7 pass, 1 is skipped.
- MDV: `pnpm exec tsgo --noEmit` is clean, and `vitest run` passes 1,279 tests (2 skipped).
- Dependency versions come from both `package.json` files and the installed `node_modules`. MDV's
  transitive zarrita versions are from `pnpm why zarrita`.
