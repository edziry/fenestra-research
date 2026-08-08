# Research goal

## Goal

Establish an evidence-backed feasibility baseline and reference architecture
for Fenestra, a native Rust UI framework for Windows and Linux that preserves
HTML-like component authoring and CSS-inspired styling without embedding a
browser, WebView, JavaScript runtime, or web renderer.

All initial research artifacts live under `init/` in the research repository.
The study must cover requirements, alternatives, reusable technologies,
experiments, sources, findings, risks, provisional decisions, and conclusions
for the complete path from authoring to native presentation and optional
real-time sharing.

The final result must recommend go, conditional-go, or no-go and explain exactly
which capabilities, platforms, fallbacks, and constraints support that result.

## Decision to make

Determine whether Fenestra can be built as a maintainable framework with:

- A coherent component and markup authoring model.
- A deliberately bounded style and layout model.
- Owned logical, semantic, layout, scene, and render data.
- Predictable invalidation, scheduling, rendering, and resource management.
- Focused UI platform backends plus explicit optional system adapters.
- First-class text, input, accessibility, and international text behavior.
- Explicit capture, audio, encoding, and streaming extension points.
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
5. Fenestra-owned surfaces can support efficient capture and encoding paths,
   with documented copy-based fallbacks when direct resource sharing fails.
6. Text, IME, accessibility, transparent windows, and device recovery can be
   treated as architectural inputs rather than late integrations.

Each hypothesis must be confirmed, narrowed, or rejected by evidence.

## In scope

### Product and support boundaries

- Representative applications: conventional desktop UI, transparent windows,
  overlays, click-through regions, notifications, capture, and live sharing.
- Definitions of native, portable, optional, compositor-specific, and
  unsupported capabilities.
- A decision between Fenestra-drawn controls, real OS controls, or a hybrid,
  including widget behavior, custom drawing, extension points, and accessibility.
- Minimum platform, display server, XWayland, compositor, hardware, driver, and
  packaging policies.
- Performance, startup, binary size, memory, power, latency, accessibility, and
  reliability budgets.

### Authoring and runtime model

- Text markup, Rust macros, builders, or hybrid authoring alternatives.
- Compile-time validation, diagnostics, source mapping, inspection, incremental
  build cost, and development reload.
- Components, state, signals, reconciliation or direct mutation, stable identity,
  keys, lifecycle, effects, async work, and panic boundaries.
- Relationships among logical, semantic, layout, scene, and render trees.
- Portals, popups, multiple windows, layers, and virtualized content.

### Styling, layout, text, and interaction

- The supported styling grammar, cascade boundaries, inheritance, selectors,
  pseudo-states, variables, media conditions, animation, and error behavior.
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
- Rasterization, layers, filters, images, color spaces, premultiplied alpha, HDR,
  software fallback, and GPU presentation.
- Frame pacing, VSync, occlusion, animations, multiple frames in flight, device
  loss, resize, DPI changes, hotplug, and deterministic recovery.
- Thread ownership, snapshots, parallel work, synchronization, queues, caches,
  allocation strategies, eviction, and CPU/GPU resource lifetime.

### Native platform integration

- Window creation, decoration, transparency, activation, ordering, input regions,
  click-through behavior, monitor management, and desktop integration.
- Windows API families for presentation, composition, input, text, accessibility,
  notifications, capture, audio, and packaging.
- Linux Wayland, native X11, XWayland, portal, PipeWire, desktop, compositor,
  input, accessibility, notification, and packaging differences.
- Permission, consent, identity, sandbox, protected-content, and capability
  discovery models.

### Capture and real-time sharing

- Separate models for a Fenestra-owned offscreen surface, direct resource export
  from a Fenestra-owned presented window, platform capture of a Fenestra-owned
  presented window, a third-party native window, a monitor, an OS-selected
  region, a region cropped after monitor capture, and the complete desktop
  composition.
- Raw video frame, audio frame, and encoded access-unit contracts covering
  payload layout, timing, metadata, ownership, synchronization, renegotiation,
  and termination.
- Copy accounting at every pipeline edge, including GPU blits, CPU readbacks,
  cross-adapter transfers, color conversion, and encoder-internal copies.
- Bounded buffer pools and copy-based fallbacks for incompatible fast paths.
- Hardware and software encoding, codec and license constraints, alpha handling,
  SDR/HDR conversion, scaling, and dynamic reconfiguration.
- Audio capture, clock domains, resampling, drift, mixing, discontinuities, and
  A/V synchronization.
- Latency, backpressure, frame dropping, pacing, rate adaptation, transport
  feedback, recovery, and the boundary between Fenestra and a reusable media
  stack.
- Local capture authorization, adapter and session boundaries, privacy,
  redaction, consent, revocation, and shared-handle security. When a WebRTC
  adapter is used, its transport stack owns RTP and RTCP, ICE, STUN and TURN
  mechanics, DTLS-SRTP, pacing, congestion control, and loss recovery. Across
  every adapter, the selected stack owns its transport mechanics and channel
  security; the application or service owns applicable product signaling,
  authentication, authorization, credential issuance, and trust policy; and
  Fenestra owns bounded frame and access-unit adapters plus the feedback bridge
  to capture and encoder controls.

### Reuse and engineering viability

- Candidate crates and native dependencies for every subsystem.
- API fit, feature coverage, maintenance, governance, release cadence, MSRV,
  unsafe surface, license, patent, binary distribution, and portability risk.
- Testing strategies for algorithms, pixels, text, accessibility, platform
  behavior, performance, faults, and long-running stability.
- Observability for trees, styles, layout, dirty regions, frame timing, queues,
  allocations, GPU work, capture, and encoding.

## Out of scope

- General DOM or browser compatibility.
- JavaScript execution or browser Web APIs.
- Navigation, arbitrary web content, browser networking or Web API semantics,
  browser sandboxing, or historical HTML and CSS quirks.
- Complete HTML or CSS standards conformance.
- Reusing syntax as a promise of pixel parity with browsers.
- Production implementation before the feasibility gates are resolved.
- macOS, mobile, and web backends in this initial study.
- Implementing a new media transport or codec when a suitable maintained
  component can satisfy the contract.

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
- A native-control boundary and authoring ergonomics study measured with
  representative tasks, diagnostics, source mapping, build, and reload flows.
- Capability matrices for Windows, Wayland, native X11, XWayland, desktops,
  hardware, and distribution models.
- A reference architecture showing subsystem boundaries, data flow, ownership,
  threads, frame lifecycle, invalidation, and failure paths.
- A capability matrix for adopted, adapted, and rejected web semantics.
- Dependency and architecture alternative matrices with license and maintenance
  analysis.
- A versioned source index and evidence-backed finding register.
- Reproducible experiments for every unresolved high-risk assumption.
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
3. The native-control and authoring options are evaluated with representative
   tasks against ratified ergonomics, diagnostics, source mapping, build, reload,
   state, event, custom-widget, and inspection gates.
4. The reference architecture covers logical and semantic trees, style, layout,
   text, input, accessibility, invalidation, rendering, platform surfaces,
   capture boundaries, ownership, threading, and recovery.
5. Platform matrices record commitment, availability, and observed result as
   separate axes, with detection and fallback strategies.
6. Every high-risk platform or performance assumption has a reproducible spike
   on the environments for which support is claimed.
7. Measurements include frame timing, latency distributions, queue depth,
   memory, allocation, copy count, CPU, GPU, video engine, power where practical,
   and long-running stability for representative scenarios.
8. Text, IME, accessibility, transparency, click-through behavior, permissions,
   device loss, multi-GPU paths, color, and A/V synchronization have explicit
   dispositions.
9. Candidate dependencies have documented feature, maintenance, safety,
   portability, license, and replacement-risk assessments.
10. The risk register has no unacknowledged critical risk.
11. The conclusion maps every feasibility gate to evidence and states all
    unsupported combinations without collapsing them into one broad yes or no.

## Initial ordering

1. Requirements, definitions, support matrix, budgets, and browser boundary.
2. End-to-end architecture contract from component to presented frame.
3. Early spikes for text and IME, accessibility, transparent and click-through
   windows, and a minimal interactive retained scene.
4. Invalidation, scheduling, ownership, rendering, and recovery experiments.
5. Owned-surface capture interop on candidate surface contracts before the GPU
   decision closes, followed by other capture and streaming experiments.
6. Dependency synthesis, risks, reference architecture, and final decision.
