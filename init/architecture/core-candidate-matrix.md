# Core candidate matrix

Status: active
Workstreams: WS-01 to WS-05, WS-09, WS-10
Questions: RQ-0004 to RQ-0021, RQ-0035 to RQ-0038, RQ-0051 to RQ-0054
Last updated: 2026-08-07

This is a discovery matrix, not a dependency decision. Rows marked `recorded`
have a dedicated source record. Rows marked `pending` link to primary project
material that still needs a source record and license verification.

## Architecture routes to compare

### Route A: Bounded Fenestra stack

Candidate composition:

```text
winit and native escape hatches
  -> `.fen` and `ui!` construction IR + style program IR
  -> typed schema linker and reactive Fenestra core
  -> Taffy plus a selected text stack
  -> Fenestra scene protocol
  -> wgpu and Vello, mature renderer, or multiple renderer backends
  -> AccessKit and direct platform integrations
```

Primary tradeoff: maximum control and smallest browser boundary, with Fenestra
owning the most integration and correctness work.

### Route B: Deeper HTML and CSS viability control

Candidate composition: selected parts of Blitz and Stylo plus Taffy, text,
rendering, events, and accessibility integrations.

Primary tradeoff: less bridge code for cascade and DOM-like semantics, with
greater browser-engine scope, MPL-2.0 review, upstream coupling, and product
overlap.

Blitz is currently a viability and scope control because its own documentation
labels it pre-alpha and not recommended for application development. It is not a
production baseline.

### Route C: Bounded Fenestra core over a mature native renderer

Candidate composition: Fenestra authoring, style, layout, invalidation, and
semantics over Skia or another established native graphics stack.

Primary tradeoff: lower graphics-algorithm risk, with C++ toolchain, packaging,
binary-size, ABI, and platform interop costs.

ADR-0001 selects the bounded Fenestra language and runtime boundary represented
by Route A. Renderer, text, layout, platform, and other subsystem candidates
within that boundary remain open. Routes B and C are comparison controls or
replaceable subsystem variants, not permission to reopen browser semantics.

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
| Style tokenization reference | [cssparser](https://github.com/servo/rust-cssparser) | Reusable tokenization ideas; public syntax and property semantics remain Fenestra-owned | pending |
| Matching reference | [selectors](https://github.com/servo/stylo/tree/main/selectors) | Matching algorithms to compare with component-scoped parts and states; browser selectors are not the public contract | pending |
| Browser-grade style | [Stylo](https://github.com/servo/stylo) | Cascade, computed values, sharing, and invalidation; browser scale and coupling | pending |
| Modular text | [Parley](https://github.com/linebender/parley) | Shaping, rich text layout, plain editing, and optional AccessKit text runs; native IME and complete controls remain separate | SRC-0106, FND-0017, FND-0018 |
| Integrated text | [cosmic-text](https://github.com/pop-os/cosmic-text) | Shaping, layout, editing, and optional rasterization; renderer and semantic overlap must be measured | SRC-0107, FND-0018 |
| Accessibility | [AccessKit](https://github.com/AccessKit/accesskit) | Semantic update schema plus UI Automation, AT-SPI, and winit adapters; Fenestra still authors semantics | SRC-0108, SRC-0109, FND-0017 |
| Component runtime | [Dioxus core](https://github.com/DioxusLabs/dioxus) | Components, scheduling, and mutation stream; authoring helper crates and Fenestra runtime state remain separate | SRC-0110, FND-0019 |
| HTML/CSS viability control | [Blitz](https://github.com/DioxusLabs/blitz) | Pre-alpha bridge among DOM, style, layout, text, rendering, events, and accessibility; not a production baseline | SRC-0111, FND-0020 |
| Retained UI candidate and reference | [Masonry and Xilem](https://github.com/linebender/xilem) | Typed view diff over pass-oriented retained widgets; adoption would import widget and runtime contracts | SRC-0112, SRC-0113, FND-0021 |
| Compiled DSL and reactive control | [Slint](https://github.com/slint-ui/slint) | External and inline compiled markup plus reactive runtime; adoption would import language, widget, renderer, license, and distribution contracts | SRC-0135, FND-0037 |
| Pure incremental computation | [Salsa](https://github.com/salsa-rs/salsa) | Dependency-tracked derived values; mutable UI, rendering, and side effects remain outside its boundary | SRC-0131, FND-0030 |
| Fenestra reactive substrate | Purpose-built candidate | Direct typed slots plus local keyed fragments through one mutation log; requires EXP-0007 and EXP-0006 evidence | ADR-0001, pending implementation |

## Architecture references, not dependency selections

- Qt Quick supplies a retained scene, typed dirty-state, rendering-thread, and
  conservative custom-drawing reference in SRC-0126.
- Flutter supplies phased invalidation, retained layer, damage-history, and
  raster-cache references in SRC-0127 and SRC-0128.
- WebRender and Skia supply retained scene, immutable drawing, spatial-index,
  and cache-policy references in SRC-0129 and SRC-0130.
- The original R-tree paper in SRC-0132 defines a dynamic spatial-index
  baseline; it is not a library recommendation or a UI-specific result.
- Qt, Fluent, Slint, and GNOME provide bounded control, token, authoring, and
  adaptive-design references in SRC-0133 to SRC-0136; their pixels and public
  languages are not Fenestra compatibility targets.

FND-0030 to FND-0037 turn these references into bounded experiment candidates.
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

1. Purpose-built Fenestra style parsing and scoped matching, optionally reusing
   tokenizer internals, versus deeper Stylo coupling as a scope and cost control.
2. Vello and wgpu versus a mature Skia path for the same rich graphics and
   surface-export corpus.
3. Fenestra-owned retained passes versus Masonry architecture, with Blitz used
   as a viability and scope control rather than a production baseline.
4. Parley versus cosmic-text for editing, IME, semantic ranges, fallback, and
   renderer integration.
5. winit common shell plus native escape hatches versus direct platform backends.
6. Dioxus Core, Xilem, and a Fenestra-specific substrate for reactive fanout,
   local reconciliation scope, identity, lifecycle, diagnostics, and source
   mapping.
7. Slint as a pinned compiled-DSL and reactive workflow control, including
   external versus inline syntax limits, generated artifacts, and license cost.
8. Pinned dependency graphs for every candidate route before interpreting
   version, license, binary-size, or maintenance cost.

## Immediate source work

- Add dedicated source records for the remaining pending rows.
- Record exact versions, commit snapshots, licenses, and maintenance signals.
- Inspect public API boundaries rather than relying only on README summaries.
- Generate a lockfile, feature inventory, dependency tree, duplicate report,
  license report, and MSRV record for each disposable candidate probe.
- Do not turn this inventory into an ADR before the comparison experiments exist.
