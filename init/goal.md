# Research goal

## Goal

Establish an evidence-backed feasibility baseline and reference architecture
for Fenestra, a native Rust UI and advanced 2D graphics framework for Windows
and Linux. Fenestra uses HTML-like typed component authoring and its own
CSS-inspired typed style language without embedding a browser, WebView,
JavaScript runtime, VM, or web renderer in the initial core.

All initial research artifacts live under `init/` in the research repository.
The study must cover requirements, alternatives, reusable technologies,
experiments, sources, findings, risks, provisional decisions, and conclusions
for the complete path from authoring to native presentation and safe export of
a Fenestra-owned render surface. Native capture, audio, downstream media
conversion, encoding, and transport research is retained as deferred ecosystem
evidence rather than a core gate.

The final result must recommend go, conditional-go, or no-go and explain exactly
which capabilities, platforms, fallbacks, and constraints support that result.

## Decision to make

Determine whether Fenestra can be built as a maintainable framework with:

- A coherent external `.fen` and inline `ui!` authoring family compiled AOT
  through shared typed schemas.
- A deliberately bounded, component-scoped, typed Fenestra style language.
- Owned logical, semantic, layout, scene, and render data.
- High-churn reactivity, localized structural reconciliation, incremental
  relayout, predictable scheduling, rendering, and resource management.
- Advanced 2D canvas, image, SVG, texture, layer, effect, and custom-material
  behavior without bypassing UI correctness or accessibility.
- Focused UI platform backends plus explicit optional system adapters.
- First-class text, input, accessibility, and international text behavior.
- A safe owned-surface export boundary for external consumers.
- Acceptable performance, safety, dependency, licensing, and maintenance costs.

If the whole proposition is not viable, identify which smaller architecture or
capability set is viable and which requirements must change.

## Working hypotheses

1. Web-like authoring semantics can be separated from browser execution and web
   compatibility.
2. Existing Rust crates, native libraries, standards, and GPU APIs can provide
   enough of the difficult primitives to avoid recreating a browser engine.
3. A shared cross-platform core can sit above platform backends without hiding
   meaningful differences between Windows, Wayland, native X11, and XWayland.
4. A retained model can support granular invalidation while still allowing full
   redraw when that is cheaper.
5. Fenestra-owned surfaces can expose efficient, bounded export leases, with
   documented copy-based fallbacks when direct resource sharing fails, without
   making the core own capture or encoding.
6. Text, IME, accessibility, transparent windows, and device recovery can be
   treated as architectural inputs rather than late integrations.

Each hypothesis must be confirmed, narrowed, or rejected by evidence.

## In scope

### Product and support boundaries

- Representative applications: conventional desktop UI, highly reactive
  dashboards or workspaces, complex 2D canvas content, transparent windows,
  overlays, click-through regions, notifications, and surface-export consumers.
- Definitions of native, portable, optional, compositor-specific, and
  unsupported capabilities.
- Validation of explicit Fenestra-drawn and hosted native-control families,
  including widget behavior, custom drawing, extension points, composition
  limits, and accessibility.
- Minimum platform, display server, XWayland, compositor, hardware, driver, and
  packaging policies.
- Performance, startup, binary size, memory, power, latency, accessibility, and
  reliability budgets.

### Authoring and runtime model

- External `.fen` components and inline Rust `ui!` macros linked through shared
  typed component schemas and specialized construction and style IRs.
- Compile-time validation, diagnostics, source mapping, inspection, incremental
  build cost, and development reload.
- Components, state, signals, direct typed updates, local keyed reconciliation,
  stable identity, keys, lifecycle, effects, async work, and panic boundaries.
- Relationships among logical, semantic, layout, scene, and render trees.
- Portals, popups, multiple windows, layers, and virtualized content.

### Styling, layout, text, and interaction

- The Fenestra styling grammar, registered typed properties, component parts,
  precedence, inheritance, scoped matching, states, tokens, environment
  conditions, animation, invalidation classes, and error behavior.
- Block, flex, grid, intrinsic sizing, baselines, min/max constraints,
  percentages, overflow, scrolling, positioning, transforms, stacking, RTL,
  and fractional scaling.
- Font discovery and fallback, shaping, bidi, segmentation, line breaking,
  glyph caching, color fonts, selection, caret, and IME composition.
- Event routing, capture and bubbling, focus, keyboard navigation, pointer,
  touch, pen, gestures, drag-and-drop, clipboard, cursors, and reentrancy.
- Semantic roles, names, states, actions, relations, live regions, high contrast,
  reduced motion, and mapping to native accessibility systems.

### UI engine and rendering

- Style, intrinsic-size, layout, paint, hit-test, semantics, and composition
  invalidation.
- Dirty flags, dirty regions, damage propagation, retained scene graphs,
  display lists, spatial indexes, hit testing, clipping, transforms, and Z order.
- Rasterization, canvas paths, SVG, layers, filters, raster images, textures,
  masks, render-to-texture, bounded custom materials or shaders, color spaces,
  premultiplied alpha, HDR, software fallback, and GPU presentation.
- Frame pacing, VSync, occlusion, animations, multiple frames in flight, device
  loss, resize, DPI changes, hotplug, and deterministic recovery.
- Thread ownership, snapshots, parallel work, synchronization, queues, caches,
  allocation strategies, eviction, and CPU/GPU resource lifetime.

### Native platform integration

- Window creation, decoration, transparency, activation, ordering, input regions,
  click-through behavior, monitor management, and desktop integration.
- Windows API families for presentation, composition, input, text, accessibility,
  notifications, resource export, and packaging.
- Linux Wayland, native X11, XWayland, desktop, compositor, input,
  accessibility, notification, resource export, and packaging differences.
- Permission, consent, identity, sandbox, protected-content, and capability
  discovery models.

### Owned-surface export and external media boundary

- Separate Fenestra-owned offscreen and presentable-surface export contracts.
- Typed texture, handle, descriptor, format, color, alpha, damage,
  synchronization, ownership, lease, revocation, and termination metadata.
- Copy accounting at the core export edge, including GPU blits, CPU readbacks,
  cross-adapter transfers, and format conversion performed by that edge.
- Bounded leases and copy-based fallbacks for incompatible consumers.
- Security and privacy behavior for shared resources and stale consumers.
- An explicit lease boundary after which applications or external crates own
  downstream media conversion, encoding, codecs, queues, adaptation, transport,
  remote sessions, and product authorization. Native platform capture and audio
  are separate external source paths rather than operations on the lease.

The existing capture and media artifacts remain versioned for a later ecosystem
goal. Their success or failure cannot pass or fail the initial Fenestra core.

### Reuse and engineering viability

- Candidate crates and native dependencies for every subsystem.
- API fit, feature coverage, maintenance, governance, release cadence, MSRV,
  unsafe surface, license, patent, binary distribution, and portability risk.
- Testing strategies for algorithms, pixels, text, accessibility, platform
  behavior, performance, faults, and long-running stability.
- Observability for trees, reactive dependencies, styles, relayout, dirty
  regions, frame timing, queues, allocations, GPU work, and surface leases.

## Out of scope

- General DOM or browser compatibility.
- A JavaScript runtime or VM required by the core or by normal initial
  applications. A future optional scripting adapter requires its own scope and
  threat-model decision.
- Navigation, arbitrary web content, browser networking or Web API semantics,
  browser sandboxing, or historical HTML and CSS quirks.
- Complete HTML or CSS standards conformance.
- Reusing syntax as a promise of pixel parity with browsers.
- Production implementation before the feasibility gates are resolved.
- macOS, mobile backend implementation, and web backends in this initial study.
  Shared contracts still receive a mobile-awareness review for input modality,
  density, safe areas, lifecycle, and surface ownership.
- Native capture, audio, downstream media conversion, encoding, codecs,
  transport, and streaming implementation in the initial core goal.

## Method

1. Define support promises, scenarios, terms, budgets, and non-goals.
2. Build a question register and architecture alternatives before selecting
   dependencies.
3. Gather primary sources and record facts separately from interpretations.
4. Compare candidates with the same explicit criteria.
5. Run reproducible spikes when documentation cannot resolve a high-risk claim.
6. Record negative results, environment details, raw measurements, and
   confidence.
7. Convert findings into traceable decisions and a risk register.
8. Synthesize a reference architecture and phased implementation sequence.

## Required outputs

- Product scenarios, terms, support policy, and explicit non-goals.
- Validation of the explicit native-control boundary and the `.fen` plus `ui!`
  authoring family with representative tasks, diagnostics, source mapping,
  build, and reload flows.
- Capability matrices for Windows, Wayland, native X11, XWayland, desktops,
  hardware, and distribution models.
- A reference architecture showing subsystem boundaries, data flow, ownership,
  threads, frame lifecycle, invalidation, and failure paths.
- A capability matrix for adopted, adapted, and rejected web semantics.
- Dependency and architecture alternative matrices with license and maintenance
  analysis.
- A versioned source index and evidence-backed finding register.
- Reproducible experiments for every unresolved high-risk core assumption,
  including high-churn reactivity, relayout, and rich graphics.
- Performance and stability decision measurements interpreted against budgets
  ratified before their decision runs; earlier debug observations remain
  non-decisional.
- A security and privacy threat model.
- A risk register with probability, impact, mitigation, owner, and trigger.
- A phased implementation roadmap with measurable entry and exit gates.
- A final go, conditional-go, or no-go conclusion per subsystem and platform.

## Exit criteria

The initial research goal is complete when:

1. Every registered question is answered, rejected, or explicitly deferred with
   a reason, impact, and owner.
2. Every material claim links to an official source, maintained source code, or
   reproducible measurement.
3. The ratified native-control and authoring boundaries are validated with
   representative tasks against ergonomics, diagnostics, source mapping, build,
   reload, state, event, custom-widget, and inspection gates.
4. The reference architecture covers logical and semantic trees, style, layout,
   text, input, accessibility, invalidation, rendering, platform surfaces,
   owned-surface export boundaries, ownership, threading, and recovery.
5. Platform matrices record commitment, availability, and observed result as
   separate axes, with detection and fallback strategies.
6. Every high-risk platform or performance assumption has a reproducible spike
   on the environments for which support is claimed.
7. Measurements include frame timing, latency distributions, reactive fanout,
   relayout scope, queue depth, memory, allocation, export-edge copy count, CPU,
   GPU, power where practical, and long-running stability for representative
   scenarios.
8. Text, IME, accessibility, transparency, click-through behavior, rich 2D
   graphics, exported-resource permissions, device loss, multi-GPU paths, and
   color have explicit dispositions.
9. Candidate dependencies have documented feature, maintenance, safety,
   portability, license, and replacement-risk assessments.
10. The risk register has no unacknowledged critical risk.
11. The conclusion maps every feasibility gate to evidence and states all
    unsupported combinations without collapsing them into one broad yes or no.

## Initial ordering

1. Requirements, definitions, support matrix, budgets, and browser boundary.
2. End-to-end architecture contract from `.fen` or `ui!` through reactive
   relayout and rich scene construction to a presented frame.
3. Early spikes for text and IME, accessibility, transparent and click-through
   windows, and a minimal interactive retained scene.
4. Invalidation, scheduling, ownership, rendering, and recovery experiments.
5. Owned-surface export interop on candidate surface contracts before the GPU
   decision closes. Native capture and media experiments remain deferred.
6. Dependency synthesis, risks, reference architecture, and final decision.
