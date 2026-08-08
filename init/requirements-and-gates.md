# Requirements and feasibility gates

Status: proposed
Workstream: WS-00
Questions: RQ-0001 to RQ-0003, RQ-0040 to RQ-0042

This register translates the goal and scenarios into testable requirements. A
requirement is `proposed`, `ratified`, `deferred`, or `rejected`. All entries are
proposed until product scope and budgets are explicitly ratified.

## Requirement levels

- `must`: failure changes the initial go decision.
- `should`: expected unless evidence shows disproportionate cost or risk.
- `may`: useful extension that must not distort the core architecture.

## Authoring and runtime

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-AUTH-001 | must | Express nested typed components, properties, text, state, events, and conditional composition without a browser or JavaScript runtime | Representative authoring study | proposed |
| REQ-AUTH-002 | must | Produce actionable compile or load diagnostics with source locations | Invalid-example corpus | proposed |
| REQ-AUTH-003 | must | Preserve stable node identity and deterministic lifecycle across updates | State-transition tests | proposed |
| REQ-AUTH-004 | should | Support inspection of logical, semantic, style, layout, and scene data | Inspector probe | proposed |
| REQ-AUTH-005 | should | Meet ratified clean-build, incremental-build, and reload budgets | Measured workflow | proposed |
| REQ-AUTH-006 | must | Permit custom widgets and custom drawing without bypassing input or accessibility contracts | Custom-widget scenario | proposed |

## Style and layout

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-STYLE-001 | must | Define a bounded grammar, typed value model, cascade behavior, inheritance, state styling, and unsupported-syntax behavior | Contract and conformance corpus | proposed |
| REQ-STYLE-002 | must | Classify borrowed web semantics as adopted, adapted, or rejected | Boundary matrix | proposed |
| REQ-LAYOUT-001 | must | Support the layout behavior ratified for conventional application UI | Geometry conformance tests | proposed |
| REQ-LAYOUT-002 | must | Handle intrinsic measurement, baselines, constraints, overflow, scrolling, RTL, and fractional scale for the supported widget matrix | Cross-platform corpus | proposed |
| REQ-LAYOUT-003 | should | Recompute only affected style and layout data when correctness permits | Full-rebuild oracle and benchmarks | proposed |

## Text, input, and accessibility

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-TEXT-001 | must | Shape, wrap, align, select, and render the ratified international text corpus correctly | Text corpus and visual oracle | proposed |
| REQ-TEXT-002 | must | Define conversions among Rust storage, scalar, grapheme, and native range units | Property and platform tests | proposed |
| REQ-IME-001 | must | Support preedit, commit, surrounding text, replacement, candidate geometry, focus, dead keys, compose, and layout changes on claimed environments | EXP-0005 | proposed |
| REQ-INPUT-001 | must | Define event ordering, capture, bubbling, focus, pointer capture, keyboard navigation, clipboard, drag-and-drop, and reentrancy | Event corpus | proposed |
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
| REQ-RECOVERY-001 | must | Recover or terminate cleanly after surface, device, monitor, permission, and source loss | Fault-injection matrix | proposed |

## Platform UI backends

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-PLAT-001 | must | Provide native windows, presentation, input, text, accessibility, DPI, and monitor lifecycle on each claimed backend | Platform capability matrix | proposed |
| REQ-PLAT-002 | must | Expose capability discovery without pretending parity across Windows, Wayland, native X11, and XWayland | API and behavior tests | proposed |
| REQ-WIN-001 | must | Present opaque and per-pixel-alpha Fenestra windows on supported Windows environments | EXP-0001 | proposed |
| REQ-WIN-002 | should | Support independently modeled topmost, non-activating, and input-transparent behavior where available | Platform spikes | proposed |
| REQ-LINUX-001 | must | Present opaque and per-pixel-alpha Fenestra windows on claimed Wayland and X11-family environments | EXP-0001 | proposed |
| REQ-LINUX-002 | should | Discover optional overlay and input-region protocols and report unavailable behavior honestly | Platform spikes | proposed |

## Optional system and media adapters

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-NOTIFY-001 | should | Report notification action, persistence, replacement, identity, and activation capabilities per environment | Notification matrix | proposed |
| REQ-CAP-001 | must | Keep owned offscreen export, direct export and platform capture of owned presented windows, third-party window capture, monitor capture, OS-selected regions, post-capture crops, and complete-composition results separate | Source matrix review | proposed |
| REQ-CAP-002 | must | Define permission-correct source lifecycle, revocation, protected-content, and failure behavior | EXP-0002 and EXP-0003 | proposed |
| REQ-FRAMEABI-001 | must | Define raw video, audio, and encoded access-unit contracts with complete format, timing, ownership, synchronization, renegotiation, and termination semantics | Contract fixtures | proposed |
| REQ-COPY-001 | must | Produce a per-edge copy ledger and bounded fallback for every claimed source path | EXP-0002 and EXP-0003 | proposed |
| REQ-COLOR-001 | must | Ratify alpha, color, HDR, conversion, and encoder-format behavior for transparent sharing | Visual reference corpus | proposed |
| REQ-ENC-001 | should | Discover and prove active hardware encoding with a bounded software fallback for claimed environments | EXP-0004 | proposed |
| REQ-AUDIO-001 | should | Report microphone, system, and per-application audio availability and permission separately | Audio capability matrix | proposed |
| REQ-AV-001 | should | Meet ratified clock, drift, lip-sync, discontinuity, and recovery budgets | EXP-0004 | proposed |
| REQ-BP-001 | must | Bound media queues in frames, bytes, and time and define blocking, dropping, coalescing, and recovery | EXP-0004 | proposed |
| REQ-MEDIA-001 | must | Keep selected transport mechanics and channel security in a replaceable transport stack, applicable product signaling and authority in the application or service, and bounded frame, access-unit, and feedback adapters in Fenestra; when WebRTC is used, its stack owns RTP and RTCP, ICE, STUN and TURN mechanics, DTLS-SRTP, pacing, congestion, and loss recovery | Architecture and adapter tests | proposed |

## Safety, maintenance, and delivery

| ID | Level | Requirement | Verification | Status |
| --- | --- | --- | --- | --- |
| REQ-SEC-001 | must | Preserve platform consent, least privilege, protected-content behavior, redaction, and fail-closed session termination | Threat model and fault tests | proposed |
| REQ-SEC-002 | must | Validate all shared handles, descriptors, dimensions, formats, offsets, lengths, synchronization, and lifetime | Fuzz and abuse tests | proposed |
| REQ-DEP-001 | must | Record feature fit, maintenance, governance, MSRV, unsafe surface, security history, license, patents, distribution, and replacement cost for each selected dependency | Dependency matrix | proposed |
| REQ-OBS-001 | must | Trace update, style, layout, render, input, GPU, capture, encode, audio, queues, and memory where applicable | Instrumented probes | proposed |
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
| BUD-POWER-001 | Power | idle, animation, capture, and stream modes | Representative hardware | pending |
| BUD-CAP-001 | Capture pipeline | acquire, copy, conversion, queue, encode, and frame-age distributions | Owned 1080p60 baseline plus stress tiers | pending |
| BUD-STREAM-001 | End-to-end media | sender input to receiver presentation, quality, recovery | Controlled local and impaired network | pending |
| BUD-QUEUE-001 | Backpressure | maximum frames, bytes, residence time, and stale-frame age | Slow encoder and bandwidth steps | pending |
| BUD-AV-001 | A/V timing | drift, lip sync, discontinuity, and recovery | Long-running mixed audio/video | pending |
| BUD-RECOVERY-001 | Recovery | detection, cleanup, reinitialization, or clean termination | Fault matrix | pending |
| BUD-BUILD-001 | Authoring workflow | clean build, incremental build, reload, diagnostic delay | Representative app edits | pending |

## Feasibility gates

The evidence ledger remains the status source of truth. These definitions state
what each gate must prove.

### FG-0001: Authoring and native-widget boundary

Pass when one authoring and control model satisfies the ratified ergonomic,
diagnostic, extension, lifecycle, and browser-boundary requirements with an
acceptable implementation and maintenance cost.

### FG-0002: Style and layout

Pass when the bounded contract satisfies the ratified application scenarios,
has testable semantics, and has a viable incremental or full-rebuild strategy.

### FG-0003: Text, input, and accessibility

Pass per environment only when the ratified script, editing, IME, event, semantic,
and assistive-technology matrix succeeds end to end.

### FG-0004: UI engine and renderer

Pass when ownership, invalidation, scheduling, rendering, resources, recovery,
and owned-surface interop are correct and meet all ratified budgets.

### FG-0005: Windows

Pass when every required Windows scenario has a concrete versioned API path,
runtime detection, permission and identity behavior, fallback, and reproducible
evidence on the claimed build and execution-context matrix.

### FG-0006: Linux

Pass when Wayland, native X11, and XWayland results are separate and every
required scenario has honest commitment, availability, observed result,
fallback, and reproducible environment evidence.

### FG-0007: Capture sources

Pass separately for every required source class. A source passes only with
permission-correct lifecycle, complete raw-frame metadata, copy ledger, bounded
fallback, and fault behavior.

### FG-0008: Media pipeline

Pass when video, audio, encoded-unit, encoding, backpressure, adaptation, and
media-adapter contracts meet ratified timing, quality, resource, and recovery
budgets without absorbing transport-stack responsibilities.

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

## Immediate ratification blockers

- Assign first-release versus architectural-extension status to each scenario.
- Select minimum Windows and Linux environment candidates for investigation.
- Choose small, typical, and stress hardware profiles.
- Fill numeric budget values and measurement boundaries.
- Decide whether third-party capture and live transport are release requirements
  or optional adapter feasibility requirements.
- Decide the required initial widget and accessibility matrix.
