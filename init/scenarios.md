# Representative scenarios

Status: active
Ratification: core classifications complete under ADR-0001; exact fixtures remain open
Workstream: WS-00
Questions: RQ-0001, RQ-0002, RQ-0041, RQ-0042, RQ-0051 to RQ-0054

Scenarios anchor requirements and experiment plans or explicit experiment gaps.
ADR-0001 ratifies their current classifications as `required`, `target`, or
`deferred`; none is a support promise until its exact fixture, environment,
budget, evidence, and owner pass a gate.

## UI-001: Conventional desktop application

Build a multi-window application with text, images, forms, scrolling, lists,
menus or equivalents, keyboard navigation, clipboard, drag-and-drop, dialogs,
and accessible custom-drawn controls. Where an environment declares a hosted
native-control candidate, include one whose composition and styling limits
remain visible.

Research value:

- Establishes the minimum credible UI toolkit.
- Exercises authoring, state, style, layout, text, events, focus, semantics, and
  rendering together.
- Provides representative startup, memory, frame, and binary measurements.

Initial classification: required for the drawn-control application. The hosted
native-control subcase is a capability-specific target; a truthful typed
`unsupported` result does not fail the conventional UI scenario.

## UI-002: International editable text

Edit multiline mixed-direction text using keyboard layouts, dead and compose
keys, IME preedit and commit, selection, caret, clipboard, undo, and assistive
technology.

Research value:

- Tests text indices, shaping, range conversion, candidate positioning, semantic
  text ranges, and reentrant callbacks.

Initial classification: required.

## UI-003: High-churn reactive workspace

Build an application whose state changes continuously through input, timers,
asynchronous tasks, and local data streams. Exercise property-only updates,
derived values, conditional branches, keyed insert, move, and removal, nested
Flexbox and Grid reflow, text wrapping, global theme changes, virtualized lists,
continuous resize, and layout-affecting animation.

Research value:

- Tests direct typed updates and local structural reconciliation separately.
- Measures batching, coalescing, dependency fanout, relayout propagation,
  allocation, memory stability, input priority, and frame-age bounds.
- Proves every incremental generation against complete construction, layout,
  semantics, hit-test, scene, and redraw oracles.

Initial classification: required.

## GFX-001: Advanced 2D canvas and custom widget

Render a zoomable, layered canvas containing paths and strokes, text, raster
images, SVG, gradients, patterns, textures, clips, masks, transforms, opacity,
blend behavior, bounded effects, render-to-texture, and one custom material or
shader route. Combine retained and rapidly changing content with pointer, touch,
keyboard, focus, hit testing, and an accessible logical representation.

Research value:

- Establishes that Fenestra is more than a form and box-layout toolkit.
- Exercises scene retention, bounds, damage, cache and GPU lifetime, color,
  scaling, device loss, and reduced-feature fallback.
- Tests that custom drawing cannot bypass input, semantics, or resource limits.

Initial classification: required.

## WIN-001: Transparent utility window

Present per-pixel-alpha content with no unintended opaque background. Exercise
resize, fractional scale, multiple monitors, focus, accessibility, and device
recovery.

Initial classification: required.

## WIN-002: Non-activating overlay

Place an always-visible utility surface where supported. Independently control
visual transparency, input regions, activation, focus, ordering, taskbar or dock
presence, and accessibility.

Initial classification: target. Portability is not assumed.

## WIN-003: Click-through regions

Allow selected pixels or regions to pass pointer input to content beneath while
other regions remain interactive. Keyboard focus, touch, pen, accessibility, and
cross-process behavior are tested separately.

Initial classification: target. Environment-specific absence is acceptable if
detected and documented.

## SYS-001: Notification with activation

Post a notification with title, body, action, update or replacement, and process
activation behavior. Record application identity and packaging requirements.

Initial classification: target through an optional adapter.

## CAP-001: Export a Fenestra-owned surface

Render a Fenestra scene into an offscreen or safely exportable presentable
resource that can be leased to another local consumer with explicit ownership,
synchronization, color, alpha, lifetime, release, and fallback behavior.

Initial classification: required architectural gate.

## CAP-002: Present and encode owned content externally

Present a Fenestra scene and encode the same visual result. Compare a shareable
intermediate target with copy or export from the presentation path.

Initial classification: deferred to an external adapter goal. It cannot gate
the initial Fenestra core.

## CAP-003: Capture a native window

Capture a Fenestra-owned window through the platform API, then a third-party
window as a separate capability. Exercise consent, minimization, occlusion,
cursor, resize, protected content, source closure, and revocation.

Initial classification: deferred to an external native-capture adapter goal.

## CAP-004: Capture monitor and region

Capture one monitor, an OS-selected region, and a post-cropped region as separate
paths. Exercise mixed DPI, refresh, rotation, HDR, cursor, hotplug, lock, and
permission behavior.

Initial classification: deferred to an external native-capture adapter goal.

## CAP-005: Complete composition

Capture or construct a precisely defined complete composition. Each platform
must define whether this means an OS desktop image, selected monitor set, or a
Fenestra-owned composition.

Initial classification: deferred. Historical research remains available for a
future goal that defines its meaning and security constraints.

## MEDIA-001: Low-latency visual stream

Feed an owned surface through conversion, hardware encoding, a replaceable media
adapter, decoding, and presentation under normal and impaired conditions.

Research value:

- Tests frame contracts, copy ledger, alpha and color strategy, bounded queues,
  adaptation, recovery, and the media-stack boundary.

Initial classification: deferred to an external media integration goal.

## MEDIA-002: Synchronized audio and video

Combine video with available microphone, system, or per-application audio. Test
clock selection, resampling, drift, default-device changes, discontinuities,
mute, silence, xrun, and long-running lip sync.

Initial classification: deferred to an external media integration goal.

## RES-001: Failure and recovery

Exercise surface loss, GPU reset, resize storms, monitor hotplug, suspend and
resume, exported-lease cancellation, a stalled surface consumer, cache pressure,
and orderly shutdown without corruption or unbounded state.

Initial classification: required.

## DEV-001: Authoring ergonomics

Implement the conventional, high-churn, and rich-graphics fixtures through both
external `.fen` and inline `ui!`. Measure typed-schema parity, diagnostics,
source mapping, incremental build, reload, composition, state updates, local
structural reconciliation, events, custom widgets, inspection, and failure
reporting.

Initial classification: required.

## Scenario traceability

This crosswalk identifies the direct proof route; gate matrices retain the full
cross-cutting requirement, risk, and threat sets. A missing numbered experiment
is recorded as a gap rather than implied coverage.

| Scenario | Classification | Direct requirements | Gates | Experiment or gap | Decision |
| --- | --- | --- | --- | --- | --- |
| UI-001 | required; hosted subcase target | REQ-AUTH-001; REQ-WIDGET-001; REQ-DESIGN-001; REQ-LAYOUT-001; REQ-INPUT-001; REQ-A11Y-001; REQ-PLAT-001 | FG-0001 to FG-0006 | EXP-0001; EXP-0005; EXP-0010 | ADR-0001 |
| UI-002 | required | REQ-TEXT-001 to REQ-TEXT-002; REQ-IME-001; REQ-INPUT-001; REQ-A11Y-001 to REQ-A11Y-002 | FG-0003; FG-0005; FG-0006 | EXP-0005 | ADR-0001 |
| UI-003 | required | REQ-REACT-001 to REQ-REACT-002; REQ-LAYOUT-003 to REQ-LAYOUT-004; REQ-INV-001; REQ-FRAME-001; REQ-RESOURCE-001; REQ-BP-001 | FG-0001; FG-0002; FG-0004; FG-0009 | EXP-0001; EXP-0006; EXP-0007 | ADR-0001 |
| GFX-001 | required | REQ-AUTH-006; REQ-GFX-001 to REQ-GFX-002; REQ-HIT-001; REQ-RENDER-001 to REQ-RENDER-002; REQ-RESOURCE-001; REQ-RECOVERY-001 | FG-0004 to FG-0006; FG-0009; FG-0010 | EXP-0008 | ADR-0001 |
| WIN-001 | required | REQ-PLAT-001; REQ-WIN-001; REQ-LINUX-001; REQ-RENDER-002; REQ-COLOR-001 | FG-0004 to FG-0006 | EXP-0001 | ADR-0001 |
| WIN-002 | target | REQ-PLAT-002; REQ-WIN-002; REQ-LINUX-002; REQ-INPUT-001; REQ-HIT-001; REQ-A11Y-001 | FG-0003; FG-0005; FG-0006; FG-0009 | EXP-0001 platform capability lane | ADR-0001 |
| WIN-003 | target | REQ-PLAT-002; REQ-WIN-002; REQ-LINUX-002; REQ-INPUT-001; REQ-HIT-001 | FG-0003 to FG-0006; FG-0009 | EXP-0001 platform capability lane | ADR-0001 |
| SYS-001 | target adapter | REQ-NOTIFY-001; REQ-PLAT-002; REQ-TEST-001 | FG-0005; FG-0006; FG-0010 | No numbered experiment; notification activation and spoofing plan required | ADR-0001 |
| CAP-001 | required | REQ-EXPORT-001 to REQ-EXPORT-003; REQ-COPY-001; REQ-COLOR-001; REQ-BP-001; REQ-SEC-001 to REQ-SEC-002 | FG-0004; FG-0007; FG-0009 | EXP-0002 | ADR-0001 |
| CAP-002 | deferred | REQ-FRAMEABI-001; REQ-ENC-001; REQ-MEDIA-001 boundary | FG-0008 deferred | EXP-0004 deferred | ADR-0001 |
| CAP-003 | deferred | REQ-CAP-001 to REQ-CAP-002; REQ-FRAMEABI-001 | FG-0008 deferred | EXP-0003 deferred | ADR-0001 |
| CAP-004 | deferred | REQ-CAP-001 to REQ-CAP-002; REQ-FRAMEABI-001 | FG-0008 deferred | EXP-0003 deferred | ADR-0001 |
| CAP-005 | deferred | REQ-CAP-001 to REQ-CAP-002; REQ-FRAMEABI-001 | FG-0008 deferred | EXP-0003 deferred | ADR-0001 |
| MEDIA-001 | deferred | REQ-FRAMEABI-001; REQ-ENC-001; REQ-AV-001; REQ-MEDIA-001 boundary | FG-0008 deferred | EXP-0004 deferred | ADR-0001 |
| MEDIA-002 | deferred | REQ-FRAMEABI-001; REQ-ENC-001; REQ-AUDIO-001; REQ-AV-001; REQ-MEDIA-001 boundary | FG-0008 deferred | EXP-0004 deferred | ADR-0001 |
| RES-001 | required | REQ-RESOURCE-001; REQ-RECOVERY-001; REQ-BP-001; REQ-EXPORT-003 | FG-0004; FG-0007; FG-0009 | EXP-0001; EXP-0002; EXP-0006; EXP-0008; EXP-0009 | ADR-0001 |
| DEV-001 | required | REQ-AUTH-002; REQ-AUTH-005; REQ-AUTH-007; REQ-REACT-001 to REQ-REACT-002; REQ-STYLE-004 | FG-0001; FG-0002; FG-0010 | EXP-0007 with UI-001, UI-003, and GFX-001 fixtures | ADR-0001 |

## Scenario ratification questions

- Which exact subcases and corpus sizes instantiate the ratified required
  scenarios?
- Which exact Windows and Linux environments must pass each required scenario?
- Which workloads represent small, typical, and stress tiers?
- Which capability differences are acceptable when detected at runtime?
- Which scenarios require software fallback?
- Which deferred scenarios justify a separate future adapter goal?
