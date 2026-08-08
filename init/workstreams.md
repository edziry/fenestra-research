# Research workstreams

The workstreams are ordered by dependency, not by expected implementation
order. Work may overlap after WS-00 establishes shared terms, scenarios, and
measurement rules.

Every workstream must produce:

- Explicit questions and support claims.
- Alternatives evaluated with consistent criteria.
- Primary sources and measured evidence.
- Risks, limitations, and unsupported combinations.
- Experiments for unresolved high-risk assumptions.
- Provisional decisions with confidence and reversal cost.

ADR-0001 fixes product constraints that alternatives may validate or narrow but
must not silently reopen. In particular, the initial study uses `.fen` and
`ui!`, a typed Fenestra style language, an AOT Rust core, explicit drawn and
hosted control families, advanced 2D graphics, high-churn reactivity, and an
owned-surface export boundary before external capture or media work.

## WS-00: Requirements and feasibility gates

Define the problem before selecting technology.

Research:

- Representative conventional UI, high-churn reactive layout, advanced 2D
  graphics, transparent window, overlay, notification, and surface-export
  scenarios.
- The meaning of native, web-like, real time, zero-copy, portable, and supported.
- Validation of explicit Fenestra-drawn and hosted native-control families, the
  initial widget contract, and custom-widget and custom-drawing extension points.
- Minimum Windows versions, Linux display servers, desktops, packaging models,
  hardware classes, and driver policies.
- Budgets for startup, binary size, memory, frame time, input latency, surface
  export, power, accessibility, and fault recovery.
- Separate commitment, availability, and observed-result classifications.
- The exact compatibility boundary that prevents browser-engine scope.

Outputs: requirements, glossary, capability taxonomy, test matrix, and ratified
feasibility gates.

## WS-01: Authoring, components, and state

Determine how web-like ergonomics map to Rust-owned runtime data.

Research:

- External `.fen` files and inline Rust `ui!` macros over shared typed schemas;
  generated builders may remain an internal lowering or explicit low-level API.
- Compile-time validation, source locations, diagnostics, reload, and inspection.
- Source mapping, incremental build and reload time, and ergonomics for
  composition, state, events, custom widgets, and debugging.
- Component identity, keys, state, signals, derived values, direct typed
  mutation, local keyed reconciliation, batching, lifecycle, effects, async
  tasks, cancellation, disposal, cycle behavior, and panic isolation.
- Logical tree ownership, portals, popups, layers, multiple windows, and
  virtualization.
- Specialized construction and style programs, their typed linker, production
  AOT lowering, and optional development reload without a production parser.

Outputs: authoring alternatives matrix, update model, lifecycle contract, and a
minimal semantic example expressed in each viable alternative.

## WS-02: Styling and layout

Define the Fenestra style language without inheriting general CSS or web
compatibility.

Research:

- Grammar, registered typed properties, component parts, scoped matching,
  precedence, inheritance, states, typed tokens, environment conditions,
  animations, invalidation classes, and unsupported syntax.
- A coherent default drawn-control design system, complete interaction states,
  bounded platform adaptation, and full custom-theme behavior.
- Capability classification: adopted, adapted, or rejected web semantics.
- Block, flex, grid, intrinsic sizing, baselines, min/max, percentages, overflow,
  scrolling, positioned elements, transforms, stacking contexts, RTL, and
  fractional DPI.
- Incremental style matching and layout reuse.
- Internal parser and matching strategies plus layout crates versus
  purpose-built bounded implementations. Reuse does not change the public DSL.

Outputs: style contract, layout requirements, candidate matrix, invalidation
rules, and conformance-test strategy.

## WS-03: Text, input, and accessibility

Treat international text and semantic access as architecture, not polish.

Research:

- Font enumeration, fallback, shaping, bidi, segmentation, line breaking,
  baselines, color fonts, glyph atlases, and deterministic testing.
- Selection, caret, editing, clipboard, drag-and-drop, IME preedit and commit,
  dead keys, compose, keyboard layouts, touch, pen, gestures, and multiple seats.
- Windows TSF and IME, Wayland text-input with IBus or Fcitx integration, and X11
  XIM and XKB behavior for preedit, commit, reconversion, candidate UI, key
  repeat, layout changes, and focus transitions.
- Text index units and conversions among UTF-8 bytes, native ranges, scalar
  values, and grapheme clusters; surrounding-text replacement; caret and
  selection geometry; candidate-window placement; and synchronization with
  reentrant semantic callbacks.
- Focus, keyboard navigation, event capture and bubbling, pointer capture,
  reentrancy, and input coalescing.
- A stable semantic tree for roles, names, states, actions, relations, text
  ranges, live regions, virtualization, and focus mapping.
- Windows UI Automation and Linux AT-SPI behavior, including high contrast and
  reduced motion.
- End-to-end interoperability with Narrator and Orca, covering editing, caret,
  selection, live regions, dynamic mutation, virtualization, focus, and
  reentrant accessibility calls.

Outputs: text pipeline, input/event contract, semantic tree model, platform
mapping, and early IME and accessibility spike results.

## WS-04: Trees, invalidation, and scheduling

Define the state transitions that make incremental UI correct.

Research:

- Boundaries among logical, semantic, style, layout, scene, and render data.
- Stable IDs, ownership, snapshots, generational storage, and mutation APIs.
- Dependency tracking for style, intrinsic size, layout, paint, hit test,
  semantics, and composition invalidation.
- Dirty flags, dirty regions, spatial indexes, damage propagation, and the
  threshold for full recomputation or redraw.
- Hit testing under clips, transforms, scrolling, opacity, and Z order.
- Event loop, async executor, VSync, timers, animations, occlusion, multi-window
  coordination, and deterministic event replay.
- High-churn update graphs, local structural fragments, incremental relayout,
  synchronous geometry-read policy, starvation avoidance, and bounded backlog.
- A mobile-awareness audit for input modality, lifecycle, density, safe areas,
  memory pressure, and surface recreation without implementing a mobile backend.

Outputs: state-transition model, invalidation table, frame lifecycle, scheduler
alternatives, and correctness tests.

## WS-05: Rendering and composition

Determine how Fenestra turns retained state into pixels and presents them.

Research:

- Display lists, retained scene graphs, render graphs, layers, tiling, and caches.
- CPU and GPU path rasterization, text, images, gradients, clipping, filters,
  shadows, opacity, antialiasing, SVG, textures, masks, render-to-texture, and a
  bounded custom material or shader route.
- Color spaces, ICC behavior, premultiplied alpha, SDR, HDR, wide color, and tone
  mapping.
- GPU abstraction choices, native interop, swapchain models, partial present,
  software fallback, and headless surfaces.
- Frame pacing, multiple frames in flight, resize, DPI change, monitor hotplug,
  device loss, and GPU reset.
- Cache budgets and eviction for glyphs, images, paths, pipelines, and targets.
- Safe export of owned offscreen and presentable resources through explicit
  descriptors, synchronization, leases, bounded fallbacks, and cancellation.

Outputs: rendering alternatives, reference frame graph, resource lifecycle,
quality strategy, benchmark scenes, and recovery experiments.

## WS-06: Windows platform backend

Map each required capability to concrete Windows APIs, support ranges, and
fallbacks.

Research targets include Win32 windowing and input, DWM and composition,
Direct3D and DXGI presentation, text and imaging, DPI and monitor behavior,
accessibility, notifications, owned-resource export, identity, and packaging.

Special attention:

- Visual transparency versus input transparency, activation, focus, Z order,
  taskbar behavior, and accessibility.
- Normal, popup, modal, topmost, tool, no-activate, and click-through windows.
- GPU resource export, adapter changes, lease cancellation, and recovery.
- Packaged and unpackaged identity, exact Windows build, elevated and unelevated
  integrity levels, local and remote sessions, locked and secure desktops, and
  relevant DWM and driver-model state.

Outputs: API map, version matrix, permission and identity rules, capability tests,
fallbacks, and backend risks.

## WS-07: Linux platform backends

Treat Wayland, native X11, XWayland, desktop integration, and packaging as
related but distinct environments.

Research:

- Wayland core and optional protocol capabilities for windows, input, scaling,
  presentation, decorations, layers, and resource sharing.
- X11 conventions and extensions for window management, input, composition,
  damage, shared memory, and owned-resource export.
- XWayland behavior as its own environment for scaling, input, coordinates,
  composition, resource export, and security. Do not inherit native X11 results.
- Portal, D-Bus, notification, accessibility, and packaging behavior required
  for core UI across representative desktops. PipeWire capture remains deferred.
- Compositor-specific overlay and global-coordinate limitations.
- Native host versus sandboxed application permissions and discovery.
- Mesa and proprietary drivers, integrated and discrete GPUs, mixed refresh and
  DPI, remote, virtual, headless, and hotplug scenarios when claimed.

Outputs: separate Wayland, native X11, and XWayland API maps, desktop and
compositor matrix, orthogonal support and availability classifications,
permission flows, and fallbacks.

## WS-08: Owned-surface export and deferred ecosystem boundary

The active core work ends at safe export of a Fenestra-owned resource:

1. A Fenestra-owned offscreen render surface.
2. A Fenestra-owned resource associated with a presentable surface where safe
   backend sharing is available.

Research:

- Descriptor, format, dimensions, color, alpha, damage, device, and generation.
- Acquire and release synchronization, lease lifetime, return, cancellation,
  stalled-consumer behavior, and device or surface loss.
- Per-edge copy ledgers through a synthetic external consumer, including memory
  domain, operation, bytes, waits, cross-adapter work, and bounded fallback.
- Least-privilege handle or descriptor export, initialized pixels, optional
  pre-export redaction, and consumer isolation.
- A hard lease boundary after which downstream media conversion, encoding,
  codecs, transport, and remote-session behavior belong to external applications
  or crates. Native capture and audio remain separate external source paths.

Outputs: owned-surface export contract, copy ledger, synchronization and memory
model, abuse tests, backend capability results, and a retained deferred-media
index for a future goal.

## WS-09: Concurrency, memory, resilience, and observability

Establish operational properties across all subsystems.

Research:

- UI-thread affinity, worker tasks, render thread, export consumer, and async
  runtime integration.
- Locking, snapshots, command queues, cancellation, shutdown, and backpressure.
- Allocation, arenas, handles, cache accounting, GPU memory budgets, and resource
  retirement.
- Unsafe boundaries, shared handles, foreign callbacks, and malformed input.
- Tracing for update, style, layout, paint, GPU, input, surface export, and
  lease lifecycle.
- Tree inspectors, dirty-region views, frame traces, and deterministic replay.
- Resize, suspend, resume, device loss, lease cancellation, stalled consumers,
  memory pressure, and long-running stability.

Outputs: threading model, memory model, fault matrix, observability contract, and
stress-test plan.

## WS-10: Dependencies, delivery, and quality

Assess whether the ecosystem reduces total cost without creating unacceptable
risk.

Research:

- Candidate crates and native libraries by subsystem.
- Feature fit, version and platform support, maintainership, governance, MSRV,
  unsafe code, security history, license, patents, and replacement cost.
- Build, cross-compilation, dynamic and static linkage, packaging, signing,
  updates, crash reporting, and symbols.
- Unit, property, fuzz, snapshot, pixel, accessibility, platform integration,
  benchmark, fault injection, and soak-test strategies.
- CI hardware and environment coverage needed to support product guarantees.

Outputs: dependency matrix, supply-chain risks, build and packaging options,
test pyramid, CI matrix, and estimated ownership cost.

## WS-11: Synthesis and recommendation

Combine the evidence without hiding platform-specific results.

Outputs:

- Reference architecture and subsystem boundaries.
- A core verdict independent from any deferred capture or media result.
- Supported, conditional, experimental, and rejected capability matrix.
- Risk register and mitigation sequence.
- Dependency shortlist and replacement boundaries.
- Phased implementation roadmap with measurable gates.
- Go, conditional-go, or no-go conclusion per subsystem and platform.
- Explicit unresolved questions and the cost of resolving them.
