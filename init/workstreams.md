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

## WS-00: Requirements and feasibility gates

Define the problem before selecting technology.

Research:

- Representative conventional UI, transparent window, overlay, notification,
  capture, and live-sharing scenarios.
- The meaning of native, web-like, real time, zero-copy, portable, and supported.
- Fenestra-drawn controls versus real OS controls or a hybrid, the initial widget
  contract, and custom-widget and custom-drawing extension points.
- Minimum Windows versions, Linux display servers, desktops, packaging models,
  hardware classes, and driver policies.
- Budgets for startup, binary size, memory, frame time, input latency, capture
  latency, power, accessibility, and fault recovery.
- Separate commitment, availability, and observed-result classifications.
- The exact compatibility boundary that prevents browser-engine scope.

Outputs: requirements, glossary, capability taxonomy, test matrix, and ratified
feasibility gates.

## WS-01: Authoring, components, and state

Determine how web-like ergonomics map to Rust-owned runtime data.

Research:

- Text markup, procedural macros, declarative macros, builders, and hybrid models.
- Compile-time validation, source locations, diagnostics, reload, and inspection.
- Source mapping, incremental build and reload time, and ergonomics for
  composition, state, events, custom widgets, and debugging.
- Component identity, keys, state, signals, reconciliation, granular mutation,
  lifecycle, effects, async tasks, and panic isolation.
- Logical tree ownership, portals, popups, layers, multiple windows, and
  virtualization.
- Whether authoring syntax is retained at runtime or compiled into typed nodes.

Outputs: authoring alternatives matrix, update model, lifecycle contract, and a
minimal semantic example expressed in each viable alternative.

## WS-02: Styling and layout

Define a useful CSS-inspired contract without inheriting general web
compatibility.

Research:

- Grammar, typed values, selectors, specificity, cascade, inheritance,
  pseudo-states, variables, media conditions, animations, and unsupported syntax.
- Capability classification: adopted, adapted, or rejected web semantics.
- Block, flex, grid, intrinsic sizing, baselines, min/max, percentages, overflow,
  scrolling, positioned elements, transforms, stacking contexts, RTL, and
  fractional DPI.
- Incremental style matching and layout reuse.
- Candidate parsers, selector engines, and layout crates versus purpose-built
  bounded implementations.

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

Outputs: state-transition model, invalidation table, frame lifecycle, scheduler
alternatives, and correctness tests.

## WS-05: Rendering and composition

Determine how Fenestra turns retained state into pixels and presents them.

Research:

- Display lists, retained scene graphs, render graphs, layers, tiling, and caches.
- CPU and GPU path rasterization, text, images, gradients, clipping, filters,
  shadows, opacity, and antialiasing.
- Color spaces, ICC behavior, premultiplied alpha, SDR, HDR, wide color, and tone
  mapping.
- GPU abstraction choices, native interop, swapchain models, partial present,
  software fallback, and headless surfaces.
- Frame pacing, multiple frames in flight, resize, DPI change, monitor hotplug,
  device loss, and GPU reset.
- Cache budgets and eviction for glyphs, images, paths, pipelines, and targets.

Outputs: rendering alternatives, reference frame graph, resource lifecycle,
quality strategy, benchmark scenes, and recovery experiments.

## WS-06: Windows platform backend

Map each required capability to concrete Windows APIs, support ranges, and
fallbacks.

Research targets include Win32 windowing and input, DWM and composition,
Direct3D and DXGI presentation, text and imaging, DPI and monitor behavior,
accessibility, notifications, capture, audio, encoding, identity, and packaging.

Special attention:

- Visual transparency versus input transparency, activation, focus, Z order,
  taskbar behavior, and accessibility.
- Normal, popup, modal, topmost, tool, no-activate, and click-through windows.
- Window, monitor, and owned-surface capture with protected-content behavior.
- GPU resource sharing, adapter changes, recovery, and hardware encoding.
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
  presentation, decorations, layers, capture, and resource sharing.
- X11 conventions and extensions for window management, input, composition,
  damage, shared memory, and capture.
- XWayland behavior as its own environment for scaling, input, coordinates,
  composition, capture, and security. Do not inherit native X11 results.
- Portal, PipeWire, session-manager, D-Bus, notification, accessibility, and
  packaging behavior across representative desktops.
- Compositor-specific overlay and global-coordinate limitations.
- Native host versus sandboxed application permissions and discovery.
- Mesa and proprietary drivers, integrated and discrete GPUs, mixed refresh and
  DPI, remote, virtual, headless, and hotplug scenarios when claimed.

Outputs: separate Wayland, native X11, and XWayland API maps, desktop and
compositor matrix, orthogonal support and availability classifications,
permission flows, and fallbacks.

## WS-08: Capture, audio, encoding, and streaming

Evaluate capture classes independently:

1. A Fenestra-owned offscreen render surface.
2. A Fenestra-owned presented window through direct resource export.
3. A Fenestra-owned presented window through a platform capture API.
4. A third-party native window.
5. A monitor.
6. An OS-selected region.
7. A region cropped after monitor capture.
8. The complete desktop composition.

Research:

- Consent, revocation, source closure, protected content, cursor, occlusion,
  minimization, self-capture, redaction, and sensitive-node exclusion.
- Raw video frame, audio frame, and encoded access-unit contracts with complete
  payload, timing, format, ownership, synchronization, renegotiation, flush, and
  termination semantics.
- Per-edge copy ledgers covering allocator, memory domain, producer and consumer
  device, operation, bytes, synchronization, fallback, and evidence class.
- Direct sharing and every actual copy or conversion edge, including cross-GPU
  paths and bounded pooled fallbacks.
- RGBA to encoder formats, alpha strategy, HDR, scaling, hardware and software
  encoders, reconfiguration, rate control, keyframes, and codec licensing.
- System, application, and microphone audio, clock drift, mixing, resampling,
  discontinuities, and A/V sync.
- Bounded video and audio queues, backpressure, frame drop and coalescing,
  pacing, adaptation, recovery, and an explicit feedback loop from the selected
  transport adapter to capture and encoder policy.
- The ownership boundary between Fenestra frame and media adapters and a
  maintained transport stack. When the adapter is WebRTC, that stack owns RTP
  and RTCP, ICE, STUN and TURN mechanics, DTLS-SRTP, pacing, congestion, and loss
  recovery. Across every adapter, the selected stack owns its transport
  mechanics and channel security; applicable product signaling, authentication,
  authorization, credential issuance, and trust policy stay with the application
  or service; and Fenestra owns bounded frame and access-unit adapters plus the
  feedback bridge to capture and encoder controls.

Outputs: source capability matrix, raw video frame contract, audio frame contract,
encoded access-unit contract, copy ledger, memory and synchronization model,
pipeline alternatives, adapter security model, benchmark plan, and platform
results.

## WS-09: Concurrency, memory, resilience, and observability

Establish operational properties across all subsystems.

Research:

- UI-thread affinity, worker tasks, render thread, capture thread, and async
  runtime integration.
- Locking, snapshots, command queues, cancellation, shutdown, and backpressure.
- Allocation, arenas, handles, cache accounting, GPU memory budgets, and resource
  retirement.
- Unsafe boundaries, shared handles, foreign callbacks, and malformed input.
- Tracing for update, style, layout, paint, GPU, input, capture, encode, and audio.
- Tree inspectors, dirty-region views, frame traces, and deterministic replay.
- Resize, suspend, resume, device loss, permission revocation, stalled consumers,
  and long-running stability.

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
- Supported, conditional, experimental, and rejected capability matrix.
- Risk register and mitigation sequence.
- Dependency shortlist and replacement boundaries.
- Phased implementation roadmap with measurable gates.
- Go, conditional-go, or no-go conclusion per subsystem and platform.
- Explicit unresolved questions and the cost of resolving them.
