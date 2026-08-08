# Core candidate matrix

Status: active
Workstreams: WS-01 to WS-05, WS-09, WS-10
Questions: RQ-0004 to RQ-0021, RQ-0035 to RQ-0038
Last updated: 2026-08-07

This is a discovery matrix, not a dependency decision. Rows marked `recorded`
have a dedicated source record. Rows marked `pending` link to primary project
material that still needs a source record and license verification.

## Architecture routes to compare

### Route A: Bounded Fenestra stack

Candidate composition:

```text
winit and native escape hatches
  -> Fenestra component, style, invalidation, event, and semantic core
  -> Taffy plus a selected text stack
  -> Fenestra scene protocol
  -> wgpu and Vello, mature renderer, or multiple renderer backends
  -> AccessKit and direct platform integrations
```

Primary tradeoff: maximum control and smallest browser boundary, with Fenestra
owning the most integration and correctness work.

### Route B: Reuse a deeper HTML and CSS engine

Candidate composition: selected parts of Blitz and Stylo plus Taffy, text,
rendering, events, and accessibility integrations.

Primary tradeoff: less bridge code for cascade and DOM-like semantics, with
greater browser-engine scope, MPL-2.0 review, upstream coupling, and product
overlap.

Blitz is currently a viability and scope control because its own documentation
labels it pre-alpha and not recommended for application development. It is not a
production baseline.

### Route C: Own the UI engine over a mature native renderer

Candidate composition: Fenestra authoring, style, layout, invalidation, and
semantics over Skia or another established native graphics stack.

Primary tradeoff: lower graphics-algorithm risk, with C++ toolchain, packaging,
binary-size, ABI, and platform interop costs.

No route is selected. Hybrid routes remain possible if subsystem boundaries stay
replaceable.

## Candidate inventory

| Layer | Candidate | Candidate boundary | Evidence |
| --- | --- | --- | --- |
| Window and event loop | [winit](https://github.com/rust-windowing/winit) | Cross-platform windows and events; rendering and deep native integrations remain separate | SRC-0001 |
| Raw window interop | [raw-window-handle](https://github.com/rust-windowing/raw-window-handle) | Common borrowed or owned handle types; no window lifecycle | pending |
| Windows bindings | [windows-rs](https://github.com/microsoft/windows-rs) | Official Rust bindings for Win32 and WinRT; no cross-platform policy | pending |
| Wayland client helpers | [Smithay Client Toolkit](https://github.com/Smithay/client-toolkit) | Client shell and protocol helpers; optional protocols remain environment-dependent | pending |
| X11 protocol | [x11rb](https://github.com/psychon/x11rb) | Rust X11 protocol and extension access; no Wayland abstraction | pending |
| GPU abstraction | [wgpu](https://github.com/gfx-rs/wgpu) | Cross-platform GPU API; not a UI renderer | SRC-0002 |
| GPU 2D renderer | [Vello](https://github.com/linebender/vello) | Scene rasterization into wgpu textures; UI trees and policies remain external | SRC-0003 |
| Browser-derived display list | [WebRender](https://github.com/servo/webrender) | Spatial, picture, cache, and render infrastructure; integration and browser-scope cost remain unmeasured | SRC-0129, FND-0031 to FND-0033, FND-0035 |
| Mature renderer | [rust-skia](https://github.com/rust-skia/rust-skia) | Skia bindings and native graphics breadth; binding graph, native build, and distribution still need direct evidence | SRC-0130 covers Skia core only; rust-skia pending |
| CPU reference renderer | [tiny-skia](https://github.com/linebender/tiny-skia) | Small CPU path rasterizer; no text or GPU compositor | pending |
| Layout | [Taffy](https://github.com/DioxusLabs/taffy) | Block, Flexbox, and Grid layout; no cascade or UI runtime | SRC-0004 |
| CSS tokenization | [cssparser](https://github.com/servo/rust-cssparser) | CSS syntax primitives; property semantics stay in Fenestra | pending |
| Selector matching | [selectors](https://github.com/servo/stylo/tree/main/selectors) | Selector parsing and matching; requires a Fenestra element adapter | pending |
| Browser-grade style | [Stylo](https://github.com/servo/stylo) | Cascade, computed values, sharing, and invalidation; browser scale and coupling | pending |
| Modular text | [Parley](https://github.com/linebender/parley) | Shaping, rich text layout, plain editing, and optional AccessKit text runs; native IME and complete controls remain separate | SRC-0106, FND-0017, FND-0018 |
| Integrated text | [cosmic-text](https://github.com/pop-os/cosmic-text) | Shaping, layout, editing, and optional rasterization; renderer and semantic overlap must be measured | SRC-0107, FND-0018 |
| Accessibility | [AccessKit](https://github.com/AccessKit/accesskit) | Semantic update schema plus UI Automation, AT-SPI, and winit adapters; Fenestra still authors semantics | SRC-0108, SRC-0109, FND-0017 |
| Component runtime | [Dioxus core](https://github.com/DioxusLabs/dioxus) | Components, scheduling, and mutation stream; authoring helper crates and Fenestra runtime state remain separate | SRC-0110, FND-0019 |
| HTML/CSS viability control | [Blitz](https://github.com/DioxusLabs/blitz) | Pre-alpha bridge among DOM, style, layout, text, rendering, events, and accessibility; not a production baseline | SRC-0111, FND-0020 |
| Retained UI candidate and reference | [Masonry and Xilem](https://github.com/linebender/xilem) | Typed view diff over pass-oriented retained widgets; adoption would import widget and runtime contracts | SRC-0112, SRC-0113, FND-0021 |
| Pure incremental computation | [Salsa](https://github.com/salsa-rs/salsa) | Dependency-tracked derived values; mutable UI, rendering, and side effects remain outside its boundary | SRC-0131, FND-0030 |

## Architecture references, not dependency selections

- Qt Quick supplies a retained scene, typed dirty-state, rendering-thread, and
  conservative custom-drawing reference in SRC-0126.
- Flutter supplies phased invalidation, retained layer, damage-history, and
  raster-cache references in SRC-0127 and SRC-0128.
- WebRender and Skia supply retained scene, immutable drawing, spatial-index,
  and cache-policy references in SRC-0129 and SRC-0130.
- The original R-tree paper in SRC-0132 defines a dynamic spatial-index
  baseline; it is not a library recommendation or a UI-specific result.

FND-0030 to FND-0035 turn these references into bounded experiment candidates.
None transfers implementation constants or selects a route.

## Required comparison dimensions

Every selected candidate must be compared on:

- Exact subsystem boundary and missing responsibilities.
- Correctness against Fenestra scenarios and conformance corpora.
- Incremental update and full-rebuild behavior.
- CPU, GPU, memory, binary, build, startup, and power budgets.
- Native handle and resource interop.
- Device loss, resize, DPI, hotplug, and fallback behavior.
- Thread, event-loop, async, ownership, and reentrancy constraints.
- Windows, Wayland, native X11, and XWayland behavior.
- MSRV, release cadence, API stability, unsafe surface, and replacement cost.
- Governance, security history, license, patents, and binary distribution.

## First comparisons

1. Bounded custom style using cssparser and selectors versus browser-grade Stylo.
2. Vello and wgpu versus a mature Skia path for the same visual and capture
   corpus.
3. Fenestra-owned retained passes versus Masonry architecture, with Blitz used
   as a viability and scope control rather than a production baseline.
4. Parley versus cosmic-text for editing, IME, semantic ranges, fallback, and
   renderer integration.
5. winit common shell plus native escape hatches versus direct platform backends.
6. Dioxus Core, Xilem, and a Fenestra-specific frontend for identity, lifecycle,
   reconciliation, diagnostics, and source mapping.
7. Pinned dependency graphs for every candidate route before interpreting
   version, license, binary-size, or maintenance cost.

## Immediate source work

- Add dedicated source records for the remaining pending rows.
- Record exact versions, commit snapshots, licenses, and maintenance signals.
- Inspect public API boundaries rather than relying only on README summaries.
- Generate a lockfile, feature inventory, dependency tree, duplicate report,
  license report, and MSRV record for each disposable candidate probe.
- Do not turn this inventory into an ADR before the comparison experiments exist.
