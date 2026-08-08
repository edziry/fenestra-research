# Representative scenarios

Status: proposed
Workstream: WS-00
Questions: RQ-0001, RQ-0002, RQ-0041, RQ-0042

Scenarios anchor requirements and experiments. They are not all promised for the
first release. WS-00 must assign each scenario to `required`, `target`,
`exploratory`, or `deferred` before architecture gates close.

## UI-001: Conventional desktop application

Build a multi-window application with text, images, forms, scrolling, lists,
menus or equivalents, keyboard navigation, clipboard, drag-and-drop, dialogs,
and accessible custom-drawn controls.

Research value:

- Establishes the minimum credible UI toolkit.
- Exercises authoring, state, style, layout, text, events, focus, semantics, and
  rendering together.
- Provides representative startup, memory, frame, and binary measurements.

Initial classification: required.

## UI-002: International editable text

Edit multiline mixed-direction text using keyboard layouts, dead and compose
keys, IME preedit and commit, selection, caret, clipboard, undo, and assistive
technology.

Research value:

- Tests text indices, shaping, range conversion, candidate positioning, semantic
  text ranges, and reentrant callbacks.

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

## CAP-001: Export owned offscreen surface

Render a Fenestra scene into a resource that can be leased to another local
consumer with explicit ownership, synchronization, color, alpha, and fallback
behavior.

Initial classification: required architectural gate.

## CAP-002: Present and encode owned content

Present a Fenestra scene and encode the same visual result. Compare a shareable
intermediate target with copy or export from the presentation path.

Initial classification: required architectural gate if capture remains
first-class.

## CAP-003: Capture a native window

Capture a Fenestra-owned window through the platform API, then a third-party
window as a separate capability. Exercise consent, minimization, occlusion,
cursor, resize, protected content, source closure, and revocation.

Initial classification: target through an optional adapter.

## CAP-004: Capture monitor and region

Capture one monitor, an OS-selected region, and a post-cropped region as separate
paths. Exercise mixed DPI, refresh, rotation, HDR, cursor, hotplug, lock, and
permission behavior.

Initial classification: target through an optional adapter.

## CAP-005: Complete composition

Capture or construct a precisely defined complete composition. Each platform
must define whether this means an OS desktop image, selected monitor set, or a
Fenestra-owned composition.

Initial classification: exploratory until the platform capability study resolves
its meaning and security constraints.

## MEDIA-001: Low-latency visual stream

Feed an owned surface through conversion, hardware encoding, a replaceable media
adapter, decoding, and presentation under normal and impaired conditions.

Research value:

- Tests frame contracts, copy ledger, alpha and color strategy, bounded queues,
  adaptation, recovery, and the media-stack boundary.

Initial classification: target through optional adapters.

## MEDIA-002: Synchronized audio and video

Combine video with available microphone, system, or per-application audio. Test
clock selection, resampling, drift, default-device changes, discontinuities,
mute, silence, xrun, and long-running lip sync.

Initial classification: target where the source is permission-correct and
available.

## RES-001: Failure and recovery

Exercise surface loss, GPU reset, resize storms, monitor hotplug, suspend and
resume, permission revocation, source closure, stalled consumers, cache pressure,
and orderly shutdown without corruption or unbounded state.

Initial classification: required.

## DEV-001: Authoring ergonomics

Implement the conventional UI scenario with each viable authoring alternative.
Measure diagnostics, source mapping, incremental build, reload, composition,
state updates, events, custom widgets, inspection, and failure reporting.

Initial classification: required.

## Scenario ratification questions

- Which scenarios are release blockers versus architectural extension gates?
- Which exact Windows and Linux environments must pass each required scenario?
- Which workloads represent small, typical, and stress tiers?
- Which capability differences are acceptable when detected at runtime?
- Which scenarios require software fallback?
- Which scenarios justify first-party adapters rather than external crates?
