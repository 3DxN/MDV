# AIDA-3D in MDV, Option B: the shared viewer package and thin charts

**Status:** design proposal for discussion, 2026-12-02
**Parent:** [aida3d-integration-plan.md](aida3d-integration-plan.md): Option B (§4.1), two linked
charts (§4.2), phases (§6)
**Based on:** MDV `dc2bed24` (main) and AIDA-3D `0221fca` (master)

This document details Option B of the integration plan. Its API (§3) replaces the illustrative
sketch in §5 of the plan.

## Summary

Option B has four parts:

1. **`@3dxn/aida-viewers`**, a new MIT-licensed package in the AIDA-3D repo. It contains the
   OME-Zarr 2D viewer, the 3D viewer, data access, and a session object that replaces AIDA's React
   contexts. It imports nothing from Next.js or MDV.
2. **The AIDA app** keeps its pages, store loader, dashboard and legacy DZI viewer, and renders the
   viewers from the package. It is the package's first host, so the API is proven before MDV uses
   it.
3. **Two thin MDV chart types**, AIDA 2D and AIDA 3D, in `src/react/aida/`. They translate MDV
   configuration and MDV data state into package props, and nothing more.
4. **A dataset descriptor** in the datasource config. The mdvtools importer writes it. It tells the
   charts where each sample's store is and which columns identify a nucleus.

Design choices:

| | Choice | Reason |
|---|---|---|
| 1 | One public entry point. No imports from MDV or Next.js, and no `window` or `document` globals | Keeps the MIT boundary clean (plan §3.2, issue 17), and makes pop-out windows work |
| 2 | Three tiers of state: a store cache per store URL, a session per group of linked views, and state per view | In MDV the 2D and 3D panels are separate React roots, so what they share must live outside React |
| 3 | Views own their state, and the host reads a snapshot when it saves | MDV's SpatialData chart does this for its camera. The host's state isn't updated on every animation frame |
| 4 | Linking uses typed arrays indexed by label value, plus callbacks | Constant-time lookups at 10⁵–10⁷ rows. No MDV types cross the boundary |
| 5 | React, deck.gl, Viv and zarrita are peer dependencies on MDV's minor versions. three.js and the UI libraries are ordinary dependencies | One copy of everything that must be unique on the page. The package owns what only it uses |
| 6 | A compiled stylesheet scoped to `.aida-root`, without Tailwind's preflight, and with the forms plugin in class mode | AIDA's styles can't leak into MDV, and MDV's base styles still apply |
| 7 | Lazy loading in two steps | Projects without AIDA data download nothing extra. The large chunk loads only when an AIDA chart is created |
| 8 | "Thin" has a budget: under 1,000 lines in `src/react/aida/`, not counting tests | If the AIDA app could use a piece of code too, it belongs in the package |

## 1. Package boundary

### 1.1 What moves into the package

About 14.1k lines, once known dead files are deleted.

| AIDA path today | Package directory | Notes |
|---|---|---|
| `src/lib/contexts/` | `session/` | Rewritten as a session store (§4.1). `ColorMapContext.tsx` has no consumers and is deleted |
| `src/lib/utils/`, `src/lib/ext/` | `data/` | Zarr access, OME metadata, source discovery, properties, embeddings, fetch limiter, pixel source. `parseDzi.ts` and `parseFeature.ts` stay in the app |
| `src/lib/hooks/`, `src/lib/extensions/`, `src/components/viewer2D/{zarr,overlay,effects}/` | `view2d/` | Drop `navigator_old.tsx` and `CellposeResolutionSelector.tsx`. `src/lib/effects/` is unused and is deleted |
| `src/components/viewer3D/` | `view3d/`, `mesh/` | Marching cubes moves to `mesh/` and runs in a worker |
| `src/components/interaction/` | `ui/` | Sliders, switches, colour picker, popover |
| `src/types/` (except `annotation.ts`) | `types/` | Only the types the public API uses are exported |

### 1.2 What stays in the app

- `pages/`, the store loader and the dashboard.
- The legacy DZI/OpenLayers viewer: `components/viewer/`, the rest of `components/viewer2D/`,
  `parseDzi.ts`, `parseFeature.ts`, `types/annotation.ts`, `schema/v0_2.json` and `api/save.ts`. It
  reads two values from the Zarr context (`components/viewer2D/index.tsx:39`). It can get them from
  the app's session instead.
- The Express server (`local/`) and `improved_server.py`.

The loader's store browser needs the discovery logic that lives in `ZarrStoreContext` today
(suggested paths, `navigateToSuggestion`). The package exports this as a plain function,
`inspectStore(url, path)`, not as UI.

### 1.3 Rules for package code

Enforce these with lint rules where possible (`no-restricted-imports`, `no-restricted-globals`):

- No `next/*` imports and no imports from the app.
- No `window`, `document` or `devicePixelRatio` globals. Use the root element's `ownerDocument` and
  its `defaultView` (§4.2).
- No `console.*`. Use a logger that the host switches on with `debug`.
- No three.js types in the public API, so hosts don't need `@types/three`.
- Every effect that creates a resource returns a cleanup that releases it.

## 2. Repository layout and build (AIDA repo)

Add an npm workspace for the package and keep the Next.js app at the repo root. The deploy script,
the pm2 config and the deploy workflow then stay as they are.

```
AIDA-3D/
├── package.json             # adds "workspaces": ["packages/*"]
├── src/                     # Next.js app
└── packages/viewers/
    ├── package.json         # @3dxn/aida-viewers
    ├── src/
    │   ├── index.ts         # the only public entry point
    │   ├── mesh-worker.ts   # worker entry, published as a subpath
    │   ├── session/  data/  view2d/  view3d/  mesh/  ui/  types/
    │   └── styles.css
    ├── tailwind.config.cjs
    ├── vite.config.ts       # library mode
    └── tsconfig.json
```

Manifest outline. Peer versions follow MDV (§6):

```jsonc
{
  "name": "@3dxn/aida-viewers",
  "license": "MIT",
  "type": "module",
  "sideEffects": ["**/*.css"],
  "files": ["dist", "LICENSE"],
  "exports": {
    ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js" },
    "./mesh-worker": "./dist/mesh-worker.js",
    "./style.css": "./dist/style.css"
  },
  "peerDependencies": {
    "react": "^19.1.0",
    "react-dom": "^19.1.0",
    "@deck.gl/core": "~9.4.0",
    "@deck.gl/layers": "~9.4.0",
    "@hms-dbmi/viv": "~0.23.0",
    "zarrita": "~0.5.4"
  },
  "dependencies": {
    "three": "…",                      // a current release
    "@headlessui/react": "^2",
    "@heroicons/react": "^1",
    "react-aria": "^3",
    "react-stately": "^3",
    "d3-scale-chromatic": "^3",        // replaces d3: only its interpolate* colour scales are used
    "robust-point-in-polygon": "^1"
  }
}
```

- **Imports.**
  - The moved code imports the `deck.gl` umbrella package in two places and `@vivjs/extensions` in
    one. Switch these to `@deck.gl/*` and `@hms-dbmi/viv` imports, which keeps the peer list short.
    If the ported H&E shader module imports a `@luma.gl/*` package, that package becomes a peer too.
  - Move the undeclared `@react-aria/*`, `@react-types/slider` and `@internationalized/number`
    imports to the `react-aria` and `react-stately` umbrella packages, where those export what is
    needed. Declare anything that is left.
- **Build.**
  - Use Vite library mode with two entries (`index.ts` and `mesh-worker.ts`), producing ES modules
    only.
  - Mark every dependency and peer dependency external, including subpaths such as
    `three/addons/…`.
  - Tailwind runs through PostCSS and emits `style.css`. Declarations come from
    `tsc --emitDeclarationOnly`.
  - Each JS file starts with a `/*! @3dxn/aida-viewers | MIT | Copyright (c) 2022 Alan Aberdeen */`
    banner, so the licence notice survives in bundles that keep legal comments.
- **The app uses the build output**, not the source, just as MDV will.
  - `npm run dev -w @3dxn/aida-viewers` runs `vite build --watch` alongside `next dev`.
  - The app imports `@3dxn/aida-viewers/style.css` once, in `_app.js`.
- **CI in AIDA** runs these checks:
  - type checking of the package and the app, lint, and Vitest;
  - the library build, and `npm pack --dry-run`;
  - the MDV version check (§6).

  The 8 existing `node --test` tests move with `embeddings.ts` and run under Vitest.

## 3. Public API

Hosts import only from the package root. This section is the contract MDV is written against: names
may change in review, but the shapes should not.

### 3.1 Sources and sessions

```ts
export interface AidaSource {
    /** Absolute URL of the OME-Zarr root. */
    storeUrl: string;
    /** Multiscale image group inside the store, e.g. "0". */
    imagePath: string;
    /** Label groups to offer. Default: those listed in the NGFF labels index. */
    labelGroups?: string[];
    /** Merged into every request (zarr chunks, JSON, glTF), e.g. for credentials. */
    requestInit?: RequestInit;
}

export interface AidaSessionOptions {
    source: AidaSource;
    /** Saved session state, in any earlier version (§3.2). */
    state?: unknown;
    /** URL of the "./mesh-worker" entry, built by the host's bundler. Without it, meshing runs on the main thread. */
    meshWorkerUrl?: string | URL;
    debug?: boolean;
    onError?: (error: AidaError) => void;
}

export interface AidaSession {
    readonly source: AidaSource;
    getState(): AidaSessionState;
    setState(patch: Partial<AidaSessionState>): void;
    getStatus(): AidaStatus; // { phase: "loading" | "ready" | "error"; error?: AidaError }
    /** For useSyncExternalStore. Fires on state and status changes. */
    subscribe(listener: () => void): () => void;
    /** Centre the frame on a point in level-0 voxels and move the z-slice to it. */
    focus(point: { x: number; y: number; z?: number }): void;
    dispose(): void;
}

export function createAidaSession(options: AidaSessionOptions): AidaSession;
```

Sessions with the same `storeUrl` share one **store cache**. It holds the opened store, the OME
metadata, the label arrays, the chunk cache, the meshes index and the properties. The cache is
reference-counted. It keeps a released store for a short time (60 s by default), so switching between
MDV views doesn't fetch everything again.

### 3.2 Saved state

```ts
/** Shared by all views of one session. */
export interface AidaSessionState {
    version: 1;
    labelGroup: string | null;
    frame: { center: [number, number]; size: [number, number]; zAbove: number; zBelow: number };
    z: number;
    t: number;
    full3D: boolean;
    resolution: { overlay: number; mesh: number };
    rois: AidaRoi[];
}

export interface Aida2DViewState {
    version: 1;
    target: [number, number];
    zoom: number;
    channels: AidaChannel[]; // channel index, colour, contrast limits, visibility
    overlays: { labels: boolean; outlines: boolean; rois: boolean };
    histogramEqualisation: boolean;
    heStain: { hematoxylinWeight: number; eosinWeight: number; maxIntensity: number } | null;
}

export interface Aida3DViewState {
    version: 1;
    camera: { position: Vec3; target: Vec3; up: Vec3; fov: number } | null; // null: fit to content
    clipping: AidaClipPlane[];
    explode: number;
    layers: Array<{ kind: "labels"; group: string } | { kind: "mesh"; name: string }>;
    hideIncompleteNuclei: boolean;
}

export function parseSessionState(raw: unknown): AidaSessionState;
export function parse2DViewState(raw: unknown): Aida2DViewState;
export function parse3DViewState(raw: unknown): Aida3DViewState;
```

- All three are plain JSON. Hosts store them without looking inside, and pass them back.
- The package owns these types and their migrations. The `parse*` functions accept every earlier
  version and fill in defaults, so MDV never has to track a renamed field.
- Derived data (label chunks, meshes, properties) is never part of saved state.

### 3.3 Views

```ts
export interface AidaViewProps<S> {
    session: AidaSession;
    /** Saved view state, read once when the view mounts. */
    initialViewState?: unknown;
    /** Lets the host read the current view state when it saves. */
    handleRef?: React.Ref<AidaViewHandle<S>>;
    link?: AidaLink;
    /** Panels to hide because the host does their job (§4.5). */
    panels?: Partial<Record<AidaPanel, boolean>>;
    /** Where modals and popovers render. Default: inside the view. */
    portalContainer?: HTMLElement | null;
    className?: string;
}

export interface AidaViewHandle<S> {
    getViewState(): S;
}

export function Aida2DView(props: AidaViewProps<Aida2DViewState>): React.ReactElement;
export function Aida3DView(props: AidaViewProps<Aida3DViewState>): React.ReactElement;
```

- A view fills its parent element, and follows the parent's size with a `ResizeObserver`.
- After mounting, a view owns its state.
  - Controls such as channels, contrast and H&E weights apply immediately. Nothing is debounced.
  - The host reads a snapshot through the handle when it saves. MDV's SpatialData chart saves its
    camera the same way (`getConfig()` in `src/react/components/SpatialDataMDVReact.tsx`).
- Session state is shared and observable. A host that needs to react to a frame or z-slice change
  subscribes to the session.

### 3.4 Linking

```ts
/** Index = label value. Arrays may be shorter than the largest label: a missing entry means "no information". */
export type LabelMask = Uint8Array; // 1 = yes
export type LabelColours = Uint8Array; // RGBA, 4 bytes per label

export interface AidaLink {
    visible?: ReadonlyMap<string, LabelMask>; // key: label group
    colours?: ReadonlyMap<string, LabelColours>;
    selected?: ReadonlyMap<string, LabelMask>;
    highlighted?: ReadonlyMap<string, ReadonlySet<number>>;
    onSelect?(event: { group: string; labels: Uint32Array; mode: "replace" | "add" | "remove" }): void;
    onHover?(event: { group: string; label: number; clientX: number; clientY: number } | null): void;
    onRoisChange?(rois: readonly AidaRoi[]): void;
}
```

| Prop | 2D view | 3D view | If absent (standalone app) |
|---|---|---|---|
| `visible` | No fill or outline for hidden labels | Hidden nuclei aren't drawn | All labels shown |
| `colours` | Fill colour of the label overlay | Nucleus colour | Session colours, set by the 3D colour-map panel |
| `selected` | Opaque fill and yellow outline, as now | Emissive highlight, as now | Session selection |
| `highlighted` | Outline in the highlight colour | Outline in the highlight colour | No highlight |
| `onSelect` | Click or box selection in the frame | The toolbar's selection tools | Updates the session selection |
| `onHover` | Pointer over a label | Pointer over a nucleus | – |

Rules:

- **A new array means new content.** Views compare array identities and nothing else, so hosts must
  keep passing the same array while its content is unchanged.
- **Selection has one owner.** When `selected` is given, a view never changes the selection itself.
  It calls `onSelect`, and waits for the host to pass a new mask.
- **Labels, not rows.** Label groups and label values are the only identifiers that cross the
  boundary. Row indices never enter the package.

### 3.5 Errors, logging and workers

- **Errors.** `AidaError` carries a `code` (`store-unreachable`, `not-multiscale`,
  `label-group-missing`, `mesh-failed`, `webgl-context-lost`, …), a message and the cause. A view
  shows the error in place and reports it through `onError`.
- **Logging** goes through a logger switched on by `debug`. It replaces the 102 `console.*` calls in
  the moved code.
- **The mesh worker** is its own entry point, `@3dxn/aida-viewers/mesh-worker`.
  - The host's bundler builds it, and the host passes its URL to the session.
  - A worker inside a prebuilt library doesn't survive re-bundling reliably. That is why MDV already
    loads `@spatialdata/core`'s parquet worker this way
    (`src/react/spatialdata/ensureParquetWorker.ts:6`).

## 4. Changes inside the package

This section covers Phases 1 and 2 of the plan in more detail.

### 4.1 From React contexts to a session

Today `_app.js` mounts five providers, and 21 files call their hooks. Sixteen of those files move
into the package. The others are the `/zarr` page, the loader, the legacy viewer, and two files
deleted in step B1.

Components keep a hook-based API, `useSession()` and `useSessionState(selector)`, built on
`useSyncExternalStore`. Most consumers only change an import.

| Today | New home | Notes |
|---|---|---|
| `ZarrStoreContext`: store, OME metadata, multiscale info, label arrays and resolutions, properties, meshes index | Store cache | Loaded once per store URL |
| `ZarrStoreContext`: source URL, image path, label path, selected resolutions | `AidaSource`, plus `labelGroup` and `resolution` in session state | |
| `ZarrStoreContext`: suggested paths, `navigateToSuggestion` | `inspectStore()` | Used only by the app's loader |
| `Viewer2DDataContext`: frame centre and size, z layers above and below, z, t, full 3D mode | Session state | The 3D view reads these to decide what to mesh (`viewer3D/index.tsx:73`), so they must be shared |
| `Viewer2DDataContext`: frame-bound label chunks for the overlay and the mesh | Session (derived) | Fetched once per frame change, and used by both views |
| `Viewer2DDataContext`: navigation state (channels, contrast, overlays, H&E), Viv view state, viewer size | 2D view state | One per view |
| `NucleusSelectionContext` (`number[]`) | A `LabelMask` per label group in the session, overridden by `link.selected` | |
| `NucleusColorContext` (`Map<number, THREE.Color>`) | A `LabelColours` array per label group in the session, overridden by `link.colours` | No three.js types in session state |
| `ROIContext` | `rois` in session state | The ROI being drawn stays in the 2D view |
| `ColorMapContext` | Deleted | No consumers |

The 3D viewer's local state (scene, layers, clipping, explode, feature data) becomes 3D view state or
stays internal. Its legacy props (`tile`, `tilesUrl`, `polygonCoords`, `select3D`) are removed; the
`/zarr` page only fills them with constants.

### 4.2 Lifecycle, pop-outs and StrictMode

| Today | Rule |
|---|---|
| The `WebGLRenderer` is created in an effect without cleanup (`viewer3D/index.tsx:124`) | On cleanup, call `renderer.dispose()` and `renderer.forceContextLoss()`, and dispose geometries, materials and controls |
| A window `resize` listener is never removed (`viewer3D/index.tsx:185`) | A `ResizeObserver` on the view's root element |
| `window.devicePixelRatio` (`viewer3D/utils.ts:13`, `index.tsx:131`) | `root.ownerDocument.defaultView.devicePixelRatio`, read again on resize, since a pop-out can move to another screen |
| `document` listeners in `ZLayerSlider.tsx:130`, and a `window` keydown listener in `EmbeddingModal.tsx:64` | Pointer capture on the slider. Other listeners go on the root's `ownerDocument` |
| Downloads go through `document.body` (`gltfExporter.ts`, `settings/Export.tsx`) | The root's `ownerDocument` |
| Four modals render in place as `fixed inset-0` divs, and popovers use react-aria's `useOverlay` | A portal into `portalContainer`, inside a `.aida-root` wrapper |
| Hooks are called after an early return (`VivViewerWrapper.tsx:42`) | Fixed in Phase 1 |

- **StrictMode.** In development, StrictMode mounts, unmounts and remounts each component once.
  - With these cleanups, the renderer is released and recreated, which also tests that the
    cleanups are complete.
  - Hosts create sessions outside React, so StrictMode never duplicates them.
- **Context loss.** Both views listen for `webglcontextlost`. They show "Graphics context lost. Click
  to restore" and rebuild on click. This matters in MDV, where many charts share Chrome's limit of 16
  live contexts.

### 4.3 Rendering at MDV's scale

- **Masks and colour arrays.**
  - The label overlay (`CellposeOverlay.tsx`) rebuilds an `ImageData` for each frame, and calls
    `selectedNucleiIndices.includes()` for every pixel (line 81). The cost is O(pixels × selected).
    With masks, it is one array lookup per pixel.
  - The outline layer (`NucleusOutlineOverlay.tsx:62`) changes the same way.
- **One draw call for the nuclei.** Today each nucleus gets its own `THREE.Mesh` and material.
  Replace them with one `THREE.BatchedMesh`, which has per-object colour and visibility. Picking
  returns the batch id, which maps to the label.
- **Colour is not geometry.** Changes to colour, visibility, selection or highlight never trigger
  meshing. Meshing depends only on the frame, the label group, the resolution and the
  incomplete-nuclei setting. MDV's spatial performance notes have the same rule.
- **Meshing in a worker.**
  - The worker receives the frame's label chunk (transferred), the scale and the origin.
  - It returns positions, indices and normals for each label as transferable buffers, and also
    computes volume and diameter.
- **Full 3D mode** refuses volumes above a voxel budget, with a message, instead of fetching the whole
  label volume. The budget is configurable; choose the default from the demo data.
- **Coordinates** stay in level-0 voxels, as now. Hosts convert their own units before calling
  `focus()`.

### 4.4 Styling

```js
// packages/viewers/tailwind.config.cjs
module.exports = {
    content: ["./src/**/*.{ts,tsx}"],
    important: ".aida-root", // utilities only apply inside a view
    corePlugins: { preflight: false }, // the host provides base styles
    plugins: [require("@tailwindcss/forms")({ strategy: "class" })],
};
```

- **Scoping.** Each view renders inside `<div class="aida-root">`. Utilities compile to selectors such
  as `.aida-root .flex`. They can't affect MDV, and inside a view they take precedence over MDV's
  utilities of the same name.
- **Forms plugin.** In class mode it only styles elements that carry `form-input`, `form-select` or
  `form-checkbox`. The moved code has 30 inputs, selects and textareas. They need those classes
  added; nothing else changes.
- **Base layer.** `styles.css` keeps `@tailwind base`. With preflight off, that emits only Tailwind's
  CSS variable defaults.
- **Dark theme.**
  - Replace literal greys with a few semantic tokens (`--aida-surface`, `--aida-text`,
    `--aida-border`, `--aida-accent`). Define them on `.aida-root` and redefine them under
    `.dark .aida-root`.
  - MDV switches theme with a `.dark` class (`darkMode: ["class"]` in its `tailwind.config.js`), so
    the views follow it.
- **Screens.** The `portrait:` and `landscape:` screens in AIDA's Tailwind config are only used by the
  app's pages, so they stay in the app.

### 4.5 Panels in linked mode

Some AIDA panels do jobs that MDV already does. A host hides them with `panels`; MDV hides them by
default. The standalone app shows all panels.

| Panel | In MDV | Replaced by |
|---|---|---|
| 2D navigation: channels, contrast, z/t, frame, overlays, H&E | Shown | – |
| 2D ROI panel | Shown | An annotation column later (plan §8, decision 5) |
| 3D Sources (label groups, glTF meshes), Clipping, Explode, Orientation, Export | Shown | – |
| 3D Colour maps | Hidden | Colour-by and MDV's legend |
| 3D Filter | Hidden | MDV filters (histograms, category charts, …) |
| 3D Selected indices | Hidden | MDV selection (table, filter) |
| 3D Properties, Attributes | Hidden | Datasource columns and annotation columns |

## 5. The thin MDV charts

### 5.1 Files

```
src/react/aida/
├── register.ts        # BaseChart.types entries and the zod config schema      ~100 lines
├── charts.ts          # Aida2DChart, Aida3DChart: settings, getConfig, remove   ~200
├── sessions.ts        # session registry                                        ~80
├── dataset.ts         # parses the datasource's `aida` descriptor, builds URLs  ~60
├── AidaViewHost.tsx   # loaded lazily; renders a view and the tooltip           ~200
├── link.ts            # MDV state → AidaLink                                    ~200
└── labelIndex.ts      # (region, instance_id) ↔ row                             ~100
```

Changes elsewhere in MDV:

| File | Change |
|---|---|
| `src/charts/lazyChartRegistrations.ts` | Two entries, `AidaView2D` and `AidaView3D`, both loading `src/react/aida/register.ts` |
| `src/datastore/DataStore.js:102` | `this.aida = config.aida;`, next to `this.regions` |
| `src/charts/schemas/DataSourceSchema.ts:362` | `aida: AidaDatasetSchema.optional()` |
| `src/react/scatter_state.ts:536` | Move the row-tooltip formatting (`getTooltipVal`) into a helper the AIDA charts can share |
| `src/react/hooks/useOuterContainerDeckTooltip.tsx` | A variant that takes client coordinates instead of a deck `PickingInfo` |
| `package.json` | `@3dxn/aida-viewers` at an exact version, `zarrita` as a direct dependency at the version Viv resolves, and `link:aida` and `unlink:aida` scripts |
| `scripts/link-aida.mjs`, `vite.config.mts` | Linking a local checkout (§5.8) |

### 5.2 Dataset descriptor

The importer writes an `aida` block into the datasource config. Apart from columns, it is the only
thing the charts read.

```jsonc
"aida": {
  "version": 1,
  "region_field": "region",          // one value per (sample, label group)
  "instance_field": "instance_id",   // the label value; int32
  "centroid_fields": ["centroid_x", "centroid_y", "centroid_z"],  // level-0 voxels
  "samples": {
    "embryo_01": {
      "store": "embryo_01.zarr",     // in <project>/spatial/
      "image": "0",
      "label_groups": {
        "labels/Cellpose": { "region": "embryo_01/Cellpose", "max_label": 18342 }
      }
    }
  }
}
```

- **Rows.** There is one row per sample, label group and label value. The names `region` and
  `instance_id` follow SpatialData (plan §4.4), so a later move to a SpatialData store only changes
  the importer.
- **Column types.**
  - `instance_id` must be `int32`. MDV stores `integer` columns in a `Float32Array`
    (`DataStore.js:1323`), which only holds whole numbers exactly up to 2²⁴.
  - `region` is `text`, or `text16` if there are more than 256 regions.
- **Centroids** are in level-0 voxels, because that is what the viewers use. Columns in physical
  units can be added for analysis, under other names.
- **Store URL.**
  - It is `getProjectURL("spatial/" + store)`, built the same way as for SpatialData stores
    (`src/react/spatialdata/shared_spatial_data.ts:17`). Requests then go through Flask's `spatial/`
    route, which checks access and supports Range requests.
  - For an external store, a sample can give `url` instead of `store`. That store must be served over
    HTTPS, with CORS.
- **Validation.** `dataset.ts` validates the block with the zod schema, so the charts don't need type
  casts.
- **mdvtools.** The importer is `MDVProject.add_aida_dataset(...)` (plan Phase 3). Python chart
  builders for both types follow `python/mdvtools/charts/text_box_plot.py`.

### 5.3 Chart types and config

```ts
// register.ts (abridged)
BaseChart.types.AidaView3D = {
    class: Aida3DChart,
    name: "AIDA 3D",
    preview: true,
    required: (ds) => readAidaDataset(ds) !== null,
    extra_controls: (ds) => [{ type: "dropdown", name: "sample", label: "Sample", values: sampleOptions(ds) }],
    init: (config, ds, extra) => {
        const aida = readAidaDataset(ds);
        const sample = extra.sample ?? firstSample(aida);
        config.aida = { sample, session: sample };
        // Load the identity and centroid columns with the chart,
        // as the SpatialData chart does with its position fields.
        config.param = [aida.region_field, aida.instance_field, ...aida.centroid_fields];
        config.tooltip = { show: true, column: aida.instance_field };
    },
};
// AidaView2D is the same, named "AIDA 2D".

registerChartConfigSchema(
    "AidaView3D",
    BaseConfigSchema.extend({
        ...TooltipConfigSchema.shape,
        aida: z.object({
            sample: z.string(),
            /** Charts with the same session id share the frame, z-slice and label group. */
            session: z.string(),
            selection_mode: z.enum(["filter", "highlight"]).default("filter"),
            follow_highlight: z.boolean().default(true),
            session_state: z.unknown().optional(), // opaque; the package parses it
            view_state: z.unknown().optional(), // opaque; the package parses it
        }),
    }),
    { version: "1" },
);
```

```ts
// charts.ts (abridged)
class Aida3DChart extends BaseReactChart<AidaChartConfig> {
    constructor(dataStore: DataStore, div: HTMLDivElement, config: AidaChartConfig) {
        super(dataStore, div, config, AidaViewHostLazy); // React.lazy(() => import("./AidaViewHost")) in Suspense
        this.dim = this.dataStore.getDimension("base_dimension"); // owns this chart's selection filter
        this.sessionReady = acquireAidaSession(this); // loads the package, then creates or reuses the session
    }
    getColorOptions() {
        return { colorby: "all" }; // BaseChart then adds its colour settings and the legend
    }
    getConfig() {
        const config = super.getConfig();
        config.aida.session_state = this.session?.getState() ?? config.aida.session_state;
        config.aida.view_state = this.viewHandle?.getViewState() ?? config.aida.view_state;
        return config;
    }
    remove(notify?: boolean) {
        super.remove(); // unmounts the React root first
        this.dim.destroy(notify);
        void this.sessionReady.then(() => releaseAidaSession(this));
    }
}
```

`getSettings()` adds:

- sample;
- session id, shown as "Linked views";
- selection mode;
- follow highlight;
- tooltip columns.

For v1, the controls for channels, frame and camera stay in AIDA's own panels inside the chart (§8,
question 3).

### 5.4 Sessions

`sessions.ts` is a module-level registry with reference counts. This is the project-scoped singleton
pattern from `docs/design/spatial-tables/03-shared-spatial-contexts.md`.

- **Key.** The key is the datasource name plus `aida.session`.
  - By default the session id is the sample, so a 2D and a 3D chart on the same sample are linked.
  - A chart with a different session id gets its own frame and z-slice, but still shares the store
    cache.
- **Owned by the chart class, not React.** The chart acquires the session in its constructor. It
  releases it in `remove()`, after `BaseReactChart.remove()` has unmounted the React root. So
  StrictMode's double mount never creates a second session.
- **Asynchronous.** The package is loaded on demand, so acquiring a session means importing the
  package first, then creating or reusing the session. A chart removed before that finishes releases
  the session once it does.
- **Seeding.**
  - The first chart to acquire a session seeds it from its saved `session_state`. Later charts
    don't overwrite it.
  - Every chart saves the same session state, so either chart can be deleted without losing it.
- **Dimensions.** Each chart has its own dimension for its selection filter, and destroys it in
  `remove()`, as other charts do (`HistogramChart.js:78`).

### 5.5 Label↔row index

The index is built once per datasource, when the identity columns have loaded:

```ts
interface LabelIndex {
    regionOfRow: ArrayLike<number>; // the region column's category codes
    labelOfRow: Int32Array; // the instance_id column
    rowOfLabel: Map<string, Int32Array>; // per region: length max_label + 1, -1 where there is no row
}
```

- **Memory.** It costs 4 bytes per possible label per region: 18,000 labels take 72 KB.
- **Sparse labels.** For a region whose `max_label` is far above its row count, use a
  `Map<number, number>` instead.
- **Rows to labels.** Rows map to labels through `labelOfRow`, filtered to the regions of the
  chart's sample.

### 5.6 MDV state to `AidaLink`

Everything here lives in `link.ts`, as hooks that `AidaViewHost` uses.

| `AidaLink` | MDV source | How |
|---|---|---|
| `visible` | `useOwnedFilteredIndices(chart.dim).ownerVisibleRows` (`src/react/hooks.ts:596`) | Rows → labels. Labels without a row stay visible. Rows excluded only by this chart's own selection also stay visible, as in MDV's scatter plots |
| `selected` | This chart's own filter, when `chart.dim.filterMethod` is set | The labels whose rows the chart's own filter keeps (`chart.dim.getLocalFilter()`) |
| `colours` | `chart.getColorFunction(config.color_by, true)` (`BaseChart.ts:873`) | Write `f(row)` into each label's RGBA slot. Undefined without `color_by`. The legend comes with `getColorFunction` |
| `highlighted` | `useHighlightedIndices()` (`src/react/selectionHooks.ts:90`) | Rows → labels |
| `onSelect`, filter mode | `chart.dim.filter("filterOnIndex", [], rows)` (`Dimension.js:232`, as `WGL3DScatterPlot.js:142` does) | `add` and `remove` are first combined with the current selection. An empty selection calls `chart.dim.removeFilter()` |
| `onSelect`, highlight mode | `dataStore.dataHighlighted(rows, chart)` (`DataStore.js:366`) | |
| `onHover` | `config.tooltip` | Row → tooltip HTML from the shared row-tooltip helper, shown in MDV's portal tooltip |
| Follow highlight | `useHighlightedIndices()` and the centroid columns | When another chart highlights exactly one row and `follow_highlight` is on, call `session.focus()` with that row's centroid |

- **Stable identities.** Every array comes from a `useMemo` whose inputs are themselves stable, which
  satisfies the identity rule (§3.4).
  - `ownerVisibleRows` is already stabilised (`createRowsStabilizer` in `src/react/hooks.ts`).
  - Colour arrays are keyed on `color_by`, the colour settings and the data version.
- **Cost.** Each rebuild is one pass over the sample's rows, about a few tens of milliseconds per
  million rows. That is an estimate, to be measured in Phase 6. Nothing runs per animation frame.

### 5.7 Loading and lifecycle

- **Lazy loading in two steps.**
  1. The chart module (`register.ts`, `charts.ts`, `sessions.ts`, `dataset.ts`) is listed in
     `lazyChartRegistrations.ts`. It loads when a view contains an AIDA chart (`ChartManager.addChart`
     waits for it, `ChartManager.js:1597`), or when the Add Chart dialog preloads lazy chart types.
     It doesn't import the package.
  2. The package, three.js and AIDA's UI libraries load when an AIDA chart is created. The chart
     imports the package to create its session, and `AidaViewHost` is a `React.lazy` component with
     a loading placeholder.
- **WebGL, not WebGPU.** MDV's deck charts use WebGPU only when they pass `deviceProps` from
  `useDeckDevice` (`src/react/spatialdata/deck_backend.ts`). The AIDA 2D view passes none, so it
  stays on WebGL, which the H&E extension and histogram equalisation need.
- **Pop-out.**
  - `BaseChart.changeBaseDocument` moves the chart's DOM to the new window, and the React root moves
    with it.
  - The views use only their own `ownerDocument` (§4.2).
  - `AidaViewHost` passes `useOuterContainer()` (`src/react/screen_state.tsx:72`) as
    `portalContainer`, which follows pop-out and full screen.
- **WebGL contexts.** Each AIDA chart uses one, released on unmount (§4.2).

### 5.8 Build integration

- **Published package.**
  - `@3dxn/aida-viewers` is an ordinary dependency, at an exact version.
  - MDV also lists `zarrita` directly, at the version Viv resolves. pnpm only shares the peer with
    Viv if MDV provides it.
  - MDV gets the worker URL with `import meshWorkerUrl from "@3dxn/aida-viewers/mesh-worker?worker&url"`,
    as it does for the parquet worker.
- **Local checkout.**
  - `scripts/link-aida.mjs`, modelled on `scripts/link-intraspatial.mjs`, checks that
    `packages/viewers/dist` exists, adds a `link:` override for the package and runs `pnpm install`.
    `--unlink` restores the published version.
  - In `vite.config.mts`, add the checkout to `linkedFsAllow` and the package to
    `optimizeDeps.exclude`, as for IntraSpatial.
  - Adding the checkout to `linkedFsAllow` also switches on the existing `resolve.dedupe` list
    (React, deck.gl, luma.gl, Viv, zarrita). That stops the checkout's own copies of these from
    loading.
- **Licence.** MIT code may ship inside GPL-3.0 MDV. Keep the banner comment, and list the package
  wherever MDV records third-party notices.

### 5.9 Tests

| What | Where | How |
|---|---|---|
| Label index, link arrays, both selection modes | MDV, Vitest | A fake datastore with a few hundred rows in two regions |
| Config schema and `getConfig()` round trip | MDV, Vitest | Include saved configs without `view_state` |
| Session registry | MDV, Vitest | Reference counts, and a chart removed before the package finished loading |
| Session store, state parsing and migrations, store cache | Package, Vitest | No WebGL needed |
| Mesh worker | Package, Vitest | Call the worker's function directly on a synthetic label chunk |
| Rendering | Package, Playwright on Chromium with software WebGL | A demo page on a synthetic store: render, select, compare screenshots |
| End to end | MDV, Playwright, run locally (the CI workflow is disabled) | Open the template view, select in 3D, and check that the table filters |

A script in the package generates the synthetic store (a small 3D image, one label group and one glTF
mesh). The mdvtools importer tests reuse it.

## 6. Versions and releases

- **Semver.** The package follows semver. Before 1.0, a minor release may change the API. MDV pins
  exact versions, so it always upgrades on purpose.
- **Peer ranges** are tilde ranges on MDV's current minor versions (`~9.4.0`, `~0.23.0`). The
  package's dev dependencies are MDV's exact versions.
- **MDV version check.** A CI job in AIDA reads MDV `main`'s `package.json` once a week. It fails if
  React, deck.gl, luma.gl, Viv or zarrita has moved outside the peer ranges. MDV's frequent bumps (plan
  §3.2, issue 18) then show up as a task in AIDA, rather than as a broken chart in MDV.
- **Bump order.** When MDV wants to bump one of these packages, release a package version with the new
  peer range first. Then bump both in the same MDV PR.
- **Publishing** runs from GitHub Actions on a `viewers-v*` tag, using npm trusted publishing with
  provenance. MDV's release workflow uses the same approach for PyPI. The AIDA owners create the
  `@3dxn` npm scope (plan §8, decision 6).

## 7. Work breakdown

Each step is one PR, in this order, and leaves both apps working.

| # | Repo | Step | Done when |
|---|---|---|---|
| B1 | AIDA | Delete dead code (`navigator_old`, `CellposeResolutionSelector`, `ColorMapContext`, `lib/effects/`). Fix the hooks-order bug. Declare the undeclared dependencies | The app is unchanged, and `npm ls` is clean |
| B2 | AIDA | Move to MDV's deck.gl, luma.gl, Viv and zarrita versions. Port `FrameView`, the H&E extension and `ZarrPixelSource` | The 2D viewer matches screenshots of the demo store |
| B3 | AIDA | Upgrade three.js. Clean up resources and listeners, and use `ownerDocument` everywhere (§4.2) | Mounting the 3D view 20 times leaves one live WebGL context |
| B4 | AIDA | Mesh worker, masks, `BatchedMesh` (§4.3) | A frame change never blocks the main thread for more than 50 ms on the demo store |
| B5 | AIDA | Zero type errors. Remove `ignoreBuildErrors`. Add Vitest and CI | CI passes |
| B6 | AIDA | The session store replaces the contexts (§4.1). The app creates one session | All 16 package consumers are moved, and the app is unchanged |
| B7 | AIDA | Workspace, `packages/viewers`, library build, CSS scoping, public API (§3). The app imports from the package | The app runs from `dist/`, and `npm pack` contains only `dist/` and `LICENSE` |
| B8 | AIDA | Publish 0.1.0. Add the MDV version check job | The package is on npm |
| M1 | MDV | The `aida` descriptor in `DataStore.js` and `DataSourceSchema.ts`, written by the importer (plan Phase 3) | A project built from the demo store loads |
| M2 | MDV | The charts at level L1 (display only): lazy loading, sessions, config round trip, pop-out | Charts can be added, saved, reloaded and popped out |
| M3 | MDV | Label index, plus `visible`, `colours`, `highlighted` and follow highlight (L2) | Brushing a histogram hides nuclei in both views |
| M4 | MDV | Selection and hover (L3) | Selecting nuclei in 3D filters the table, and hovering shows MDV's tooltip |
| M5 | Both | Playwright smoke test, performance budget, docs, and removing `preview` | The exit criteria of plan Phase 6 are met |

How the steps map to the plan's phases:

- B1–B5 are Phase 1, and B6–B8 are Phase 2.
- M2 is Phase 4, and M3–M4 are Phase 5.
- M1 can start in parallel with B1.
- M2 can start against a pre-release build once B7 is merged.

## 8. Open questions for Option B

1. **npm scope and owners.** Is `@3dxn` the right scope, and who can publish?
2. **Default linking.** Should 2D and 3D charts on the same sample be linked by default (proposed),
   or only when the user links them?
3. **Panels in MDV.** For v1, should AIDA's control panels stay inside the charts (proposed), or
   should some move to MDV's settings dialog?
4. **Default selection mode.** Filter, as MDV's scatter plots do (proposed), or highlight?
5. **App development loop.** Should the app use `dist/` with a watch build (proposed), or compile the
   package source with Next's `transpilePackages` for faster iteration?
6. **Colour picker.** `react-color` is used for a single picker. Should it be replaced with a native
   colour input, dropping the dependency?
