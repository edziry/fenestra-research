# Initial research ratification slate

Status: active
Ratification: product direction complete; environments and numeric budgets proposed
Workstream: WS-00
Questions: RQ-0001, RQ-0002, RQ-0041, RQ-0042, RQ-0051 to RQ-0054
Last updated: 2026-08-07

This slate records the product constraints accepted in ADR-0001 and keeps the
remaining environment, corpus, ownership, and numeric choices reviewable.
Ratification defines what research must prove; it is not a product support
promise or evidence that a feasibility gate has passed.

Reference runs may validate probes before ratification. They cannot pass or fail
a feasibility gate.

## Ratified product constraints

| Area | Ratified selection | Evidence still required |
| --- | --- | --- |
| Core product | Native application UI plus advanced 2D graphics, including highly reactive layouts and custom canvas content | Correctness, performance, accessibility, and sustainable ownership |
| Controls | Fenestra-drawn and hosted native controls are explicit families; no silent substitution | Widget, composition, focus, semantics, and platform capability corpus |
| Authoring | External `.fen` and inline Rust `ui!` share typed schemas, diagnostics, and runtime contracts | Exact grammar, source mapping, tooling, code generation, and workflow measurements |
| Execution | Production UI is Rust AOT without a required browser, JavaScript runtime, or VM | Build, binary, reload, lifecycle, and optional-extension boundaries |
| Style | A Fenestra-owned typed, component-scoped DSL linked to a specialized style program | Property schemas, matching, precedence, inheritance, layout, animation, and conformance cost |
| Updates | Direct reactive property updates plus keyed reconciliation local to dynamic structural regions | Transaction ordering, relayout, invalidation, memory, and high-churn measurements |
| Core scenarios | UI-001, UI-002, UI-003, GFX-001, WIN-001, CAP-001, RES-001, and DEV-001 | Exact fixtures, workloads, budgets, and environment results |
| Platform families | Windows, native Wayland, and native X11 are separate Tier A targets; XWayland is separate compatibility coverage | Exact versions, desktops, compositors, packaging, hardware, and CI lanes |
| Mobile horizon | Architecture is mobile-aware; Android and iOS implementation and support are deferred | Desktop-core assumption audit and later mobile research goal |
| Media boundary | Core ends at a safe owned-surface lease; native capture and audio are separate external sources, and downstream media conversion, encoding, codecs, and transport are external | Surface export contract and external-boundary tests only |

## Remaining WS-00 proposals

The widget, text, environment, hardware, workload, and numeric-budget sections
below remain proposed until their exact rows and accountable owners are fixed.
Changing a ratified product constraint requires a superseding ADR.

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
| OWN-WINDOWS | Windows UI backend, identity, notifications, resource export, and platform tests |
| OWN-LINUX | Wayland, native X11, XWayland, desktop services, resource export, and platform tests |
| OWN-ECOSYSTEM | Deferred capture, audio, encoding, and media research outside the core decision |
| OWN-SECURITY | Threat model, privacy, permissions, shared resources, and abuse tests |
| OWN-DELIVERY | Dependencies, licenses, build, packaging, CI, benchmarks, and releases |

After acceptance, replace every `unassigned` question, risk, experiment, and
threat owner with one of these roles plus a named accountable person or
automation owner.

## Proposed Fenestra language boundary

The first conformance corpus should include:

- Nested typed components and text children.
- Typed properties and event bindings.
- Component state, stable identity, keys, conditional content, and repeated
  content.
- A Fenestra-owned declaration grammar with registered typed properties.
- Specialized construction and style programs linked by one typed schema.
- Explicit inheritance for typography, color, direction, and named selected
  properties.
- State styling for focus, hover, pressed, checked, disabled, and selected.
- Component-scoped parts, variants, and typed theme tokens.
- Flexbox and Grid cases required by the conventional application fixture.
- Min and max constraints, intrinsic sizing, baselines, overflow, scrolling,
  explicit positioned content, transforms, clipping, opacity, and Z order.
- Logical direction and RTL, integer and fractional scale, and reduced motion.

The first corpus should reject:

- General HTML parsing or unknown-element recovery.
- A public general-purpose DOM.
- CSSOM, arbitrary string property bags, and token-stream substitution.
- Floats, multicolumn layout, browser table layout, print layout, and arbitrary
  document flow unless a ratified scenario later requires them.
- Browser selectors or pseudo-elements not named by the Fenestra contract.
- Browser pixels as a conformance oracle.
- Navigation, Web APIs, JavaScript, and arbitrary web content.

The ownership boundary is ratified. Its exact grammar and feature corpus remain
proposed until the style study shows their conformance and maintenance cost.

## Proposed widget and semantic matrix

### Core fixture widgets

- Window, popup or dialog, and generic container.
- Text, image, icon, separator, and progress indicator.
- Button, checkbox, radio group, toggle, and slider.
- Single-line and multiline editable text.
- Scroll view, selectable list, and virtualized list.
- Menu or an explicitly defined keyboard-accessible command surface.
- One custom-drawn application widget and one complex canvas widget.
- One explicitly hosted native control with its real composition limits.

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
  notification, resource-export, and permission behavior.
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
| Reactive writes per frame epoch | 1 | 100 | 10,000 |
| Dynamic structural mutations per epoch | 1 | 25 | 2,500 |
| Editable document | 1 KiB | 100 KiB | 5 MiB |
| Retained 2D primitives | 250 | 25,000 | 1,000,000 |
| Exported surfaces in flight | 1 | 2 | 4 plus a stalled consumer |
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
| BUD-CAP-001 | Owned-surface export readiness p95 at or below one 60 Hz frame interval; exact start, end, copy, and wait boundaries remain pending |
| BUD-STREAM-001 | Deferred with the external media goal; not a core verdict budget |
| BUD-QUEUE-001 | Every core mailbox, frame queue, and exported-lease pool has explicit item, byte, and residence-time limits |
| BUD-AV-001 | Deferred with the external media goal; not a core verdict budget |
| BUD-RECOVERY-001 | Surface recreation at or below 1 s, renderer device recovery at or below 3 s when recoverable, and prompt invalidation of incompatible export leases |
| BUD-BUILD-001 | Typical incremental edit to actionable result p95 at or below 2 s; structure or style reload at or below 500 ms when the route supports reload |

Before acceptance, every boundary needs:

- exact start and end events;
- sample count and percentile method;
- exclusion and retry rules;
- instrumentation overhead bounds;
- reference and failure workloads;
- whether OS, driver, network, and external-tool time is included;
- an explicit failure boundary, not only a target.

## Effect of this ratification

ADR-0001 fixes the product constraints above without selecting crates, exact
grammar, storage, renderer, or algorithms. The remaining slate work authorizes:

1. Versioning accepted environment, fixture, and budget rows as WS-00 baseline
   `v1` when their owners and measurement boundaries are complete.
2. Creating exact environment manifests for all Tier A and compatibility lanes.
3. Preparing EXP-0001, EXP-0005, EXP-0006, and the focused DSL, graphics,
   mobile-awareness, and drawn-control design-system probes without interpreting
   pending numeric gates.
4. Interpreting measurements against predeclared gates.
5. Revising a budget only through a versioned decision that preserves previous
   raw results and explains the product tradeoff.

Any rejected proposed row should name its replacement, because leaving it
unspecified keeps the corresponding feasibility gate open.
