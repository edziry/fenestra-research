# Requirements and feasibility gates

Status: active
Ratification: product requirements partial under ADR-0001; budgets remain open
Workstream: WS-00
Questions: RQ-0001 to RQ-0003, RQ-0040 to RQ-0042, RQ-0051 to RQ-0054

This register translates the goal and scenarios into testable requirements. A
requirement is `proposed`, `ratified`, `deferred`, or `rejected`. ADR-0001
ratifies product-direction requirements; exact feature corpora and numeric
budgets remain proposed until their measurement boundaries and owners are fixed.

## Requirement levels

- `must`: failure changes the initial go decision.
- `should`: expected unless evidence shows disproportionate cost or risk.
- `may`: useful extension that must not distort the core architecture.

## Authoring and runtime

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-AUTH-001 | must | Express nested typed components, properties, text, state, events, conditional composition, and keyed repetition without a browser, JavaScript runtime, or VM | Representative authoring study | ratified |
| REQ-AUTH-002 | must | Produce actionable compile or load diagnostics with source locations | Invalid-example corpus | proposed |
| REQ-AUTH-003 | must | Preserve stable node and fragment identity plus deterministic lifecycle across direct and structural updates | State-transition tests | ratified |
| REQ-AUTH-004 | should | Support inspection of logical, semantic, style, layout, and scene data | Inspector probe | proposed |
| REQ-AUTH-005 | should | Meet ratified clean-build, incremental-build, and reload budgets | Measured workflow | proposed |
| REQ-AUTH-006 | must | Permit custom widgets and custom drawing without bypassing layout, input, accessibility, damage, or resource contracts | Custom-widget scenario | ratified |
| REQ-AUTH-007 | must | Compile external `.fen` and inline `ui!` through shared typed schemas into specialized construction and style programs without a production parser | EXP-0007 and artifact inspection | ratified |
| REQ-REACT-001 | must | Provide deterministic reactive dependencies, derived values, batching, cycle behavior, cancellation, disposal, and bounded scheduling | EXP-0007 | ratified |
| REQ-REACT-002 | must | Update known property slots directly and limit keyed reconciliation to dynamic structural regions while preserving one mutation protocol | EXP-0001, EXP-0006, and EXP-0007 | ratified |

## Style and layout

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-STYLE-001 | must | Define Fenestra's typed grammar, registered property model, precedence, inheritance, state styling, scoping, and unsupported-syntax behavior | Contract and conformance corpus | ratified |
| REQ-STYLE-002 | must | Classify borrowed web semantics as adopted, adapted, or rejected without making CSS syntax the public contract | Boundary matrix | ratified |
| REQ-STYLE-003 | must | Let components expose typed stylable properties, parts, variants, states, and theme tokens with explicit animation and invalidation metadata | Schema and diagnostic corpus | ratified |
| REQ-STYLE-004 | must | Keep construction and style IRs specialized while linking them through shared component IDs, types, versions, and source maps | EXP-0007 and artifact inspection | ratified |
| REQ-LAYOUT-001 | must | Support the layout behavior ratified for conventional application UI | Geometry conformance tests | proposed |
| REQ-LAYOUT-002 | must | Handle intrinsic measurement, baselines, constraints, overflow, scrolling, RTL, and fractional scale for the supported widget matrix | Cross-platform corpus | proposed |
| REQ-LAYOUT-003 | should | Recompute only affected style and layout data when correctness permits | Full-rebuild oracle and benchmarks | ratified |
| REQ-LAYOUT-004 | must | Support sustained runtime relayout from text, intrinsic, constraint, Flexbox, Grid, structure, window, scale, theme, and animation changes with explicit full-layout fallback | EXP-0006 | ratified |

## Widgets and advanced 2D graphics

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-WIDGET-001 | must | Keep Fenestra-drawn and hosted native controls as explicit families with truthful style, composition, focus, input, and semantic capabilities | UI-001, EXP-0001, EXP-0010, and platform corpus | ratified |
| REQ-DESIGN-001 | must | Pass a versioned design-quality rubric for coherent accessible Fenestra-drawn core controls with complete states, bounded platform adaptation, typed theming, and full custom restyling without behavioral forks or OS-pixel-parity claims | UI-001 and EXP-0010 | ratified |
| REQ-GFX-001 | must | Render paths, strokes, text, raster images, SVG, gradients, patterns, textures, clips, masks, transforms, layers, blend behavior, bounded effects, and render-to-texture | GFX-001 and EXP-0008 | ratified |
| REQ-GFX-002 | must | Provide a bounded custom canvas and material or shader escape hatch that declares bounds, damage, resources, hit testing, semantics, color, and fallback | GFX-001 and EXP-0008 | ratified |

## Text, input, and accessibility

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-TEXT-001 | must | Shape, wrap, align, select, and render the ratified international text corpus correctly | Text corpus and visual oracle | proposed |
| REQ-TEXT-002 | must | Define conversions among Rust storage, scalar, grapheme, and native range units | Property and platform tests | proposed |
| REQ-IME-001 | must | Support preedit, commit, surrounding text, replacement, candidate geometry, focus, dead keys, compose, and layout changes on claimed environments | EXP-0005 | proposed |
| REQ-INPUT-001 | must | Define event ordering, capture, bubbling, focus, high-rate pointer input, pointer capture, touch, pen, multiple seats, multitouch and gesture arbitration or cancellation, keyboard navigation, clipboard, drag-and-drop, and reentrancy | Event corpus and EXP-0001 | proposed |
| REQ-INPUT-002 | should | Discover, register, activate, revoke, and report global shortcuts as an explicit optional platform capability, including conflicts and focus, layout, sandbox, portal, compositor, identity, and lifecycle behavior | Platform shortcut corpus in EXP-0005 | proposed |
| REQ-A11Y-001 | must | Publish the ratified semantic role, state, action, relation, and text-range matrix | Provider contract tests | proposed |
| REQ-A11Y-002 | must | Interoperate end to end with named assistive technologies on claimed environments | EXP-0005 | proposed |

## Trees, scheduling, and rendering

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-TREE-001 | must | Give logical, semantic, style, layout, scene, and render responsibilities explicit ownership and lifecycle | Architecture review and probes | proposed |
| REQ-INV-001 | must | Classify invalidation for style, intrinsic size, layout, paint, hit testing, semantics, and composition | Full-rebuild oracle | proposed |
| REQ-HIT-001 | must | Hit-test correctly under clipping, transforms, scrolling, opacity, input regions, and ordering | Geometry and event corpus | proposed |
| REQ-FRAME-001 | must | Integrate input, async work, timers, animation, VSync, occlusion, and multiple windows without unbounded work | Scheduler stress tests | proposed |
| REQ-RENDER-001 | must | Render the ratified primitive, text, image, layer, clip, transform, opacity, and effect set | Visual corpus | proposed |
| REQ-RENDER-002 | must | Preserve declared color and alpha semantics through presentation | Color reference tests | proposed |
| REQ-RENDER-003 | should | Use granular damage only when measured cheaper than full redraw | EXP-0006 | proposed |
| REQ-RESOURCE-001 | must | Bound queues, caches, allocations, frames in flight, and retired resources | Budgets and soak tests | proposed |
| REQ-RECOVERY-001 | must | Recover or terminate cleanly after surface, device, monitor, export-consumer, or compatible-lease loss | Fault-injection matrix | proposed |

## Platform UI backends

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-PLAT-001 | must | Provide native windows, presentation, input, text, accessibility, DPI, and monitor lifecycle on each claimed backend | Platform capability matrix | proposed |
| REQ-PLAT-002 | must | Expose capability discovery without pretending parity across Windows, Wayland, native X11, and XWayland | API and behavior tests | proposed |
| REQ-PLAT-003 | must | Keep input modality, touch, density, safe areas, lifecycle suspension, memory pressure, and surface recreation explicit without promising a mobile backend | EXP-0009 architecture audit | ratified |
| REQ-WIN-001 | must | Present opaque and per-pixel-alpha Fenestra windows on supported Windows environments | EXP-0001 | proposed |
| REQ-WIN-002 | should | Support independently modeled topmost, non-activating, and input-transparent behavior where available | Platform spikes | proposed |
| REQ-LINUX-001 | must | Present opaque and per-pixel-alpha Fenestra windows on claimed Wayland and X11-family environments | EXP-0001 | proposed |
| REQ-LINUX-002 | should | Discover optional overlay and input-region protocols and report unavailable behavior honestly | Platform spikes | proposed |

## Owned-surface export and deferred adapters

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-NOTIFY-001 | should | Report notification action, persistence, replacement, identity, and activation capabilities per environment | Notification matrix | proposed |
| REQ-EXPORT-001 | must | Export only Fenestra-owned offscreen and safely shareable presentable resources through typed, bounded leases | EXP-0002 | ratified |
| REQ-EXPORT-002 | must | Define descriptor, format, color, alpha, extent, damage, generation, device, handle, acquire and release synchronization, return, cancellation, and loss semantics | Contract fixtures and EXP-0002 | ratified |
| REQ-EXPORT-003 | must | Prevent a stalled or malicious export consumer from blocking UI, presentation, recovery, shutdown, or bounded resource retirement | EXP-0002 stall and abuse tests | ratified |
| REQ-CAP-001 | may | Keep platform capture source classes separate in a future external-adapter goal | Deferred source matrix | deferred |
| REQ-CAP-002 | may | Define permission-correct native capture lifecycle in a future external-adapter goal | Deferred EXP-0003 | deferred |
| REQ-FRAMEABI-001 | may | Define raw video, audio, and encoded access-unit contracts in a future external media goal | Deferred contract fixtures | deferred |
| REQ-COPY-001 | must | Produce a per-edge copy and wait ledger from renderer output through a synthetic lease consumer, with bounded fallback | EXP-0002 | ratified |
| REQ-COLOR-001 | must | Ratify alpha, color, HDR, scaling, and format behavior for presented and exported Fenestra-owned surfaces | Visual reference corpus and EXP-0002 | ratified |
| REQ-ENC-001 | may | Evaluate hardware encoding and software fallback in a future external media goal | Deferred EXP-0004 | deferred |
| REQ-AUDIO-001 | may | Evaluate microphone, system, and per-application audio in a future external media goal | Deferred audio matrix | deferred |
| REQ-AV-001 | may | Evaluate A/V timing in a future external media goal | Deferred EXP-0004 | deferred |
| REQ-BP-001 | must | Bound core mailboxes, frame queues, and exported leases in items, bytes, and residence time and define blocking, coalescing, cancellation, and recovery | EXP-0001, EXP-0002, and EXP-0006 | ratified |
| REQ-MEDIA-001 | must | Keep native capture and audio as separate external source paths and downstream media conversion, encoding, codecs, transport, remote sessions, and product authority outside the Fenestra core | ADR-0001 boundary review | ratified |

## Safety, maintenance, and delivery

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-SEC-001 | must | Export only initialized authorized pixels, apply declared redaction before sharing, use least privilege, and fail closed on lease cancellation or invalidation | Threat model and fault tests | proposed |
| REQ-SEC-002 | must | Validate all shared handles, descriptors, dimensions, formats, offsets, lengths, synchronization, and lifetime | Fuzz and abuse tests | proposed |
| REQ-DEP-001 | must | Record feature fit, maintenance, governance, MSRV, unsafe surface, security history, license, patents, distribution, and replacement cost for each selected dependency | Dependency matrix | proposed |
| REQ-OBS-001 | must | Trace update, reactive fanout, style, relayout, render, input, GPU, surface export, lease lifecycle, queues, and memory where applicable | Instrumented probes | proposed |
| REQ-TEST-001 | must | Continuously reproduce every support guarantee on an owned or explicitly delegated test environment | CI matrix and ownership review | proposed |

## Budget register

Numeric values must be ratified before an experiment is interpreted as pass or
fail. Research defaults may define workloads, but they are not product promises.

| ID | Budget | Required dimensions | Provisional research workload | Ratified value |
| --- | --- | --- | --- | --- |
| BUD-UI-001 | UI frame work | refresh, p50/p95/p99 update-to-submit, missed deadlines | 60 Hz baseline plus high-refresh stress | pending |
| BUD-INPUT-001 | Input latency | event timestamp to presented result, p50/p95/p99 | Pointer and keyboard interaction | pending |
| BUD-START-001 | Startup | process start to first interactive frame, cold and warm | Conventional application | pending |
| BUD-MEM-001 | UI memory | host, GPU, allocations, cache growth, steady and peak | Small, typical, and stress scenes | pending |
| BUD-BIN-001 | Binary footprint | stripped size by feature set and packaging model | Minimal and conventional application | pending |
| BUD-POWER-001 | Power | idle, reactive animation, rich canvas, and surface-export modes | Representative hardware | pending |
| BUD-CAP-001 | Owned-surface export | renderer completion, copy, wait, handoff, lease age, and fallback distributions | Typical surface plus cross-adapter and stalled-consumer stress | pending |
| BUD-STREAM-001 | End-to-end media | sender input to receiver presentation, quality, recovery | Future external media goal | deferred by ADR-0001 |
| BUD-QUEUE-001 | Core boundedness | maximum items, bytes, residence time, and frame or lease age | Slow renderer, hidden window, and stalled export consumer | pending |
| BUD-AV-001 | A/V timing | drift, lip sync, discontinuity, and recovery | Future external media goal | deferred by ADR-0001 |
| BUD-RECOVERY-001 | Recovery | detection, cleanup, reinitialization, or clean termination | Fault matrix | pending |
| BUD-BUILD-001 | Authoring workflow | clean build, incremental build, reload, diagnostic delay | Representative app edits | pending |

## Feasibility gates

The evidence ledger remains the status source of truth. These definitions state
what each gate must prove.

### FG-0001: Authoring and native-widget boundary

Pass when `.fen`, `ui!`, the typed schemas, reactive update model, and explicit
control families satisfy the ratified ergonomic, diagnostic, extension,
lifecycle, performance, and browser-boundary requirements at acceptable cost.

### FG-0002: Style and layout

Pass when the typed Fenestra style contract and dynamic layout satisfy the
ratified application scenarios, have testable semantics, and have viable
incremental relayout plus full-rebuild strategies.

### FG-0003: Text, input, and accessibility

Pass per environment only when the ratified script, editing, IME, event, semantic,
and assistive-technology matrix succeeds end to end.

### FG-0004: UI engine and renderer

Pass when ownership, high-churn reactivity, invalidation, relayout, scheduling,
rich 2D rendering, resources, recovery, mobile-awareness constraints, and
owned-surface export are correct and meet all ratified budgets.

### FG-0005: Windows

Pass when every required Windows scenario has a concrete versioned API path,
runtime detection, permission and identity behavior, fallback, and reproducible
evidence on the claimed build and execution-context matrix.

### FG-0006: Linux

Pass when Wayland, native X11, and XWayland results are separate and every
required scenario has honest commitment, availability, observed result,
fallback, and reproducible environment evidence.

### FG-0007: Owned-surface export

Pass when required offscreen and presentable-resource export rows have complete
typed descriptors, least-privilege lifetime and synchronization, copy ledgers,
bounded fallbacks, cancellation, stalled-consumer isolation, and fault behavior.

### FG-0008: Deferred external media pipeline

This gate is deferred by ADR-0001 and cannot block the initial core decision.
Native capture, video, audio, encoded-unit, encoding, adaptation, and transport
require a future external ecosystem goal.

### FG-0009: Resilience, security, and privacy

Pass when critical threats and failure paths have tested mitigations, accepted
residual risk, explicit owners, and no unbounded or fail-open behavior.

### FG-0010: Sustainable ownership

Pass when dependencies, licenses, unsafe boundaries, packaging, testing, CI,
hardware coverage, and replacement plans fit the ratified ownership budget.

### FG-0011: Final decision

Pass when every preceding gate is `supported`, `conditional`, `failed`, or
explicitly deferred and the conclusion preserves all platform and capability
conditions.

## Remaining WS-00 baseline blockers

- Ratify the proposed scenario fixtures and their existing classifications.
- Select minimum Windows and Linux environment candidates for investigation.
- Choose small, typical, and stress hardware profiles.
- Fill numeric budget values and measurement boundaries.
- Decide the required initial widget and accessibility matrix.
- Assign accountable owners and exact fixtures for EXP-0001, EXP-0002, and
  EXP-0005 to EXP-0010.
