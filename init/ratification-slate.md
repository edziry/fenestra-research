# Initial research ratification slate

Status: proposed
Workstream: WS-00
Questions: RQ-0001, RQ-0002, RQ-0041, RQ-0042
Last updated: 2026-08-07

This slate turns the open choices in
[requirements-and-gates.md](requirements-and-gates.md) into one reviewable
proposal. Nothing in this file is a product support promise until it is accepted
and copied into the normative registers with a version and owner.

Reference runs may validate probes before ratification. They cannot pass or fail
a feasibility gate.

## Decisions requested

| Area | Recommended research selection | If rejected |
| --- | --- | --- |
| Core product | Fenestra-drawn controls with native window, input, IME, and accessibility adapters | A hosted native-control architecture requires a separate scene and styling study |
| Native-control escape hatch | Explicit hosted-control interop, never a transparent substitute for a Fenestra widget | Rejecting the escape hatch raises risk for specialized controls |
| Authoring | Compare Rust macro, typed builder, bounded external markup, and hybrid routes against one typed IR | Selecting syntax now skips diagnostics, tooling, and build evidence |
| Style scope | Typed bounded declarations, selected inheritance, states, tokens, Flexbox, Grid, intrinsic sizing, scrolling, and explicit positioning | A smaller subset must still satisfy UI-001; broader CSS triggers a scope review |
| Core UI scenarios | UI-001, UI-002, WIN-001, RES-001, and DEV-001 are release-feasibility gates | Removing one narrows the definition of a credible native UI framework |
| Capture architecture | CAP-001 and CAP-002 are architecture gates because owned-surface sharing must constrain the renderer early | Deferral allows a renderer decision that may make later capture expensive |
| Optional adapters | WIN-002, WIN-003, SYS-001, CAP-003, CAP-004, MEDIA-001, and MEDIA-002 are Tier B targets | Promote individual rows only with their environment and CI cost |
| Full composition | CAP-005 remains exploratory and platform-defined | Requiring it now expands permission and platform scope substantially |
| Transport | Fenestra owns bounded frame and feedback adapters; a maintained stack owns selected transport mechanics and channel security, including DTLS-SRTP when WebRTC is used; the application or service owns applicable product signaling and authority | Moving transport mechanics into Fenestra or product authority into the transport stack requires a new goal and threat model |
| Linux tiers | Wayland and native X11 are investigated as separate Tier A candidates; XWayland is a separate compatibility candidate | A narrower first release reduces CI cost but must be explicit |

## Proposed ownership roles

Assigning a person or accountable agent to each role is part of ratification.
One person may hold several roles initially, but no critical risk or experiment
may remain owned only by `unassigned` when execution begins.

| Role | Accountable scope |
| --- | --- |
| OWN-RESEARCH | Goal, question state, evidence quality, gates, and final synthesis |
| OWN-CORE | Authoring, components, style, layout, trees, invalidation, and scheduler |
| OWN-TEXT | Text, editing, IME, input, semantics, and accessibility |
| OWN-RENDER | Scene, raster, GPU, presentation, resources, and recovery |
| OWN-WINDOWS | Windows backend, identity, notifications, capture, and platform tests |
| OWN-LINUX | Wayland, native X11, XWayland, portals, desktop services, and platform tests |
| OWN-MEDIA | Capture contracts, audio, encoding, backpressure, and media adapters |
| OWN-SECURITY | Threat model, privacy, permissions, shared resources, and abuse tests |
| OWN-DELIVERY | Dependencies, licenses, build, packaging, CI, benchmarks, and releases |

After acceptance, replace every `unassigned` question, risk, experiment, and
threat owner with one of these roles plus a named accountable person or
automation owner.

## Proposed web-semantics boundary

The first conformance corpus should include:

- Nested typed components and text children.
- Typed properties and event bindings.
- Component state, stable identity, keys, conditional content, and repeated
  content.
- A bounded declaration grammar with typed values.
- Explicit inheritance for typography, color, direction, and named selected
  properties.
- State styling for focus, hover, pressed, checked, disabled, and selected.
- Theme tokens or typed variables.
- Flexbox and Grid cases required by the conventional application fixture.
- Min and max constraints, intrinsic sizing, baselines, overflow, scrolling,
  explicit positioned content, transforms, clipping, opacity, and Z order.
- Logical direction and RTL, integer and fractional scale, and reduced motion.

The first corpus should reject:

- General HTML parsing or unknown-element recovery.
- A public general-purpose DOM.
- Floats, multicolumn layout, browser table layout, print layout, and arbitrary
  document flow unless a ratified scenario later requires them.
- Browser selectors or pseudo-elements not named by the Fenestra contract.
- Browser pixels as a conformance oracle.
- Navigation, Web APIs, JavaScript, and arbitrary web content.

This selection remains proposed until the style alternatives show its ownership
and conformance cost.

## Proposed widget and semantic matrix

### Core fixture widgets

- Window, popup or dialog, and generic container.
- Text, image, icon, separator, and progress indicator.
- Button, checkbox, radio group, toggle, and slider.
- Single-line and multiline editable text.
- Scroll view, selectable list, and virtualized list.
- Menu or an explicitly defined keyboard-accessible command surface.
- One custom-drawn application widget.

### Required semantic behavior

- Role, name, description, state, value, actions, relations, and focus.
- Keyboard traversal, activation, selection, range value, and disabled state.
- Editable text ranges, caret, selection, geometry, and change events.
- List item count, selection, virtualization, and stable identity.
- Dialog and popup ownership plus focus restoration.
- Live status updates.
- Password secrecy.
- High contrast and reduced motion inputs where the platform exposes them.

The first EXP-0001 scene uses a subset. EXP-0005 must exercise the complete
ratified text and semantic rows end to end with native assistive technologies.

## Proposed international text corpus

- Latin with combining marks, dead keys, and compose sequences.
- Arabic and Hebrew mixed-direction paragraphs.
- Japanese input through a selected IME with conversion and reconversion.
- Simplified Chinese input through a selected IME.
- Devanagari shaping and grapheme navigation.
- Emoji, variation selectors, skin tones, and ZWJ sequences.
- Font fallback, missing glyphs, color fonts, and mixed scripts.
- Long lines, multiline wrapping, selection across bidi boundaries, clipboard,
  undo, and surrounding-text replacement.

Exact fonts, strings, IMEs, keyboard layouts, and expected results must be
versioned before execution.

## Proposed environment lanes

These are research lanes, not promises to support every combination.

### Windows

- One broadly deployed, currently serviced Windows 11 release as the primary
  reference lane, pinned to exact edition, build, and update.
- One second serviced Windows 11 release for compatibility and lifecycle
  transition behavior.
- Unpackaged execution first, plus a packaged or identity-bearing lane for
  notifications and capabilities that depend on identity.
- Unelevated local interactive sessions first. Elevation, remote sessions,
  lock, secure desktop, and policy changes are explicit fault or capability
  rows.

General Windows 10 product support is not assumed. API compatibility probes for
older builds remain separate from a serviced product tier.

### Linux

- Native Wayland reference rows for one current GNOME environment, one current
  KDE environment, and one wlroots compositor environment.
- Native X11 reference row with a named Xorg server, window manager, compositor,
  desktop, and extension set.
- XWayland rows paired with the selected Wayland environments and recorded
  independently from native X11.
- Native host first, plus a Flatpak or equivalent sandbox row for portal,
  notification, capture, and permission behavior.
- A Weston or nested compositor reference lane may validate protocol mechanics
  but cannot establish desktop product support by itself.

Each row pins the complete environment fields required by
[support-policy.md](support-policy.md) and the experiment plan.

## Proposed hardware profiles

| Profile | Purpose | Candidate shape |
| --- | --- | --- |
| HW-SMALL | Lower bound and software fallback | Four logical CPU cores, 8 GiB memory, integrated GPU, one 1080p60 display |
| HW-TYPICAL | Primary budget lane | Eight or more logical CPU cores, 16 GiB memory, current integrated or midrange discrete GPU, 1440p60 or 4K60 display |
| HW-STRESS | Interop and capacity | 32 GiB memory, high-refresh display, mixed scale or refresh, discrete or hybrid GPU, multi-monitor |
| HW-XGPU | Resource-sharing risk | Producer and consumer on different adapters where the platform permits it |

Exact processors, GPUs, drivers, firmware, power modes, and display paths remain
pending until owned test machines are assigned. Virtual machines may test
lifecycle and fallback behavior, but do not establish GPU performance support.

## Proposed workload tiers

| Workload | Small | Typical | Stress |
| --- | --- | --- | --- |
| Retained UI nodes | 250 | 5,000 | 100,000 |
| Visible interactive nodes | 50 | 500 | 5,000 |
| Simultaneous windows | 1 | 3 | 16 |
| Localized mutations per frame | 1 | 50 | 5,000 |
| Editable document | 1 KiB | 100 KiB | 5 MiB |
| Owned video | 720p30 | 1080p60 | 4K60 plus resize and format changes |
| Soak duration | 10 minutes | 2 hours | 12 hours |

The workload generator must preserve semantic, text, and visual correctness.
Node count alone is not a representative UI.

## Proposed balanced research budgets

These thresholds are deliberately reviewable starting points, not claims that
the current candidates meet them. Values apply to HW-TYPICAL and the typical
workload unless a row says otherwise.

| Budget | Proposed pass boundary |
| --- | --- |
| BUD-UI-001 | At 60 Hz, update through submit p95 at or below 8 ms and p99 at or below 12 ms; less than 1 percent framework-caused missed deadlines after warmup |
| BUD-INPUT-001 | Calibrated event-to-present p95 at or below 50 ms and p99 at or below 80 ms for local pointer and keyboard actions |
| BUD-START-001 | First interactive frame p95 at or below 750 ms cold and 400 ms warm |
| BUD-MEM-001 | Typical app steady state at or below 192 MiB host and 256 MiB attributable GPU memory; post-warm growth at or below 8 MiB over the two-hour soak |
| BUD-BIN-001 | Stripped conventional core application at or below 35 MiB; optional adapter payloads reported separately |
| BUD-POWER-001 | No numeric pass boundary until the owned hardware and measurement method are named; idle wakeups and utilization must still be recorded |
| BUD-CAP-001 | For 1080p60 owned frames, acquire through encoder-input availability p95 at or below 16.7 ms and p99 at or below 33.3 ms |
| BUD-STREAM-001 | Controlled local sender-input to receiver-present p95 at or below 100 ms, with impaired-network profiles judged against separately ratified recovery bounds |
| BUD-QUEUE-001 | Interactive video holds no more than 3 frames or 50 ms of frame age, whichever is stricter; every queue also has byte limits |
| BUD-AV-001 | Absolute A/V skew p95 at or below 20 ms and maximum at or below 40 ms after warmup, including the two-hour typical soak |
| BUD-RECOVERY-001 | Surface recreation at or below 1 s, renderer device recovery at or below 3 s when recoverable, and no stale frame after permission revocation |
| BUD-BUILD-001 | Typical incremental edit to actionable result p95 at or below 2 s; structure or style reload at or below 500 ms when the route supports reload |

Before acceptance, every boundary needs:

- exact start and end events;
- sample count and percentile method;
- exclusion and retry rules;
- instrumentation overhead bounds;
- reference and failure workloads;
- whether OS, driver, network, and external-tool time is included;
- an explicit failure boundary, not only a target.

## Proposed decision outcome

Accepting this slate would not select crates or architecture. It would authorize:

1. Versioning these values as WS-00 research baseline `v1`.
2. Creating exact environment manifests.
3. Running EXP-0001 and the early EXP-0005 model work.
4. Interpreting measurements against predeclared gates.
5. Revising a budget only through a versioned decision that preserves previous
   raw results and explains the product tradeoff.

Any rejected row should name its replacement, because leaving it unspecified
keeps the corresponding feasibility gate open.
