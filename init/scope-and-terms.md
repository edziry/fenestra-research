# Scope and terms

Status: proposed
Workstream: WS-00
Questions: RQ-0001, RQ-0002, RQ-0003, RQ-0041

This document defines project terms used by the initial feasibility study. These
are normative research definitions, not claims about current platform support.
Platform facts require source or experiment records.

## Scope statement

Fenestra is intended to be a Rust framework for Windows and Linux desktop
applications. It may borrow selected authoring ideas from HTML and CSS, but it
owns runtime semantics, trees, layout, rendering, native surfaces, input,
accessibility, and lifecycle.

The initial study asks whether that proposition is technically and economically
viable for the scenarios in [scenarios.md](scenarios.md). It does not assume that
every scenario must have identical behavior on every environment.

## Core framework

The core framework is responsible for contracts that every Fenestra application
needs:

- Authoring model and component lifecycle.
- Logical and semantic trees.
- Style resolution and supported layout behavior.
- Text, input, focus, events, and accessibility semantics.
- Invalidation, scheduling, scene construction, and rendering.
- Focused UI backends for native windows, surfaces, presentation, and input.
- Resource lifetime, recovery, diagnostics, and testing seams.

## Optional adapters

Optional adapters integrate capabilities that are not required by every UI:

- Notifications and desktop identity.
- Capture of owned or external content.
- Audio capture.
- Hardware and software encoding.
- Media transport stacks.
- Packaging-specific activation and system integration.

Adapters may be first-party without becoming part of the core runtime contract.
The architecture must keep them replaceable and capability-discoverable.

## Native

`Native` means all of the following:

- The application is an OS process using native window, input, accessibility,
  graphics, and system APIs.
- Fenestra presents pixels through native surfaces or swapchains.
- A browser, WebView, DOM implementation, JavaScript runtime, and web renderer are
  not embedded to execute the UI.
- Platform permissions, security models, event-loop restrictions, and lifecycle
  remain visible.

`Native` does not yet decide whether controls are drawn by Fenestra, delegated to
real OS controls, or mixed. RQ-0041 must choose that boundary. The working
hypothesis is Fenestra-drawn controls with native semantics and accessibility,
plus explicit interop when a real OS control is required.

## HTML-like

`HTML-like` describes authoring ergonomics, not compatibility. Candidate traits:

- Nested declarative components.
- Named elements and properties.
- Text and child content.
- Event bindings and conditional composition.
- Familiar inspection of a logical tree.

The syntax may be a Rust macro, typed builder, text format, generated code, or a
hybrid. It does not imply an HTML parser, DOM, browser element catalog, custom
elements API, navigation, or web scripting.

## CSS-inspired

`CSS-inspired` describes a bounded styling model that may reuse selected ideas:

- Declared properties and typed values.
- Inheritance for selected properties.
- A documented cascade and specificity model if selectors are retained.
- State-dependent styling.
- Familiar layout concepts where they meet product requirements.

It does not imply full CSS syntax, browser error recovery, historical quirks,
arbitrary website layout, or pixel compatibility with browsers.

## UI representations

- `Logical tree`: component-visible structure and stable identity.
- `Semantic tree`: roles, names, states, actions, relations, and text ranges
  exposed to accessibility and automation.
- `Style data`: declared and computed style values plus dependency information.
- `Layout tree`: geometry, intrinsic measurements, scroll state, and baselines.
- `Scene`: retained visual primitives, clips, transforms, layers, and ordering.
- `Render graph`: GPU or CPU work and resource dependencies for a frame.
- `Platform surface`: native window, offscreen target, or presentation surface.

These may share storage, but their responsibilities and invalidation rules remain
explicit.

## Capability taxonomy

Every platform capability records three independent axes.

### Commitment

- `core`: required for the stated Fenestra support tier.
- `optional`: supported by a discoverable adapter or feature.
- `experimental`: available for evaluation without a stable support promise.
- `unsupported`: intentionally outside the stated support tier.

### Availability

- `portable`: available through every environment in the stated support tier.
- `platform-specific`: available only on named OS backends.
- `compositor-specific`: available only with named compositor protocols.
- `permission-gated`: requires user consent, identity, policy, or sandbox access.

Multiple availability labels may apply.

### Observed result

- `full`: meets the ratified behavior for the tested environment.
- `partial`: implements only named portions.
- `degraded`: uses a documented fallback with user-visible cost.
- `unavailable`: tested and not available in the named environment.
- `unknown`: evidence is not sufficient.

`Unknown` is not converted to supported or unsupported by assumption.

## Capture source classes

Capture conclusions remain separate for:

1. A Fenestra-owned offscreen render surface.
2. A Fenestra-owned presented window through direct resource export.
3. A Fenestra-owned presented window through a platform capture API.
4. A third-party native window.
5. A monitor.
6. An OS-selected region.
7. A region cropped after monitor capture.
8. A complete desktop composition, once that term is defined per platform.

Success for one class is not evidence for another.

## Real time

`Real time` means the pipeline meets a predeclared workload, latency distribution,
quality, recovery, and bounded-resource budget. A demonstration that merely
appears interactive is not sufficient.

## Zero-copy

`Zero-copy` is not used as an absolute feasibility claim. Research records each
edge as one of:

- CPU mapping or pixel readback.
- GPU blit.
- GPU format conversion.
- Cross-adapter transfer.
- Cross-process import or export.
- Encoder-internal behavior that is documented, measured, inferred, or
  unobservable.

A fast path may claim `zero CPU pixel copies` only when its copy ledger supports
that statement. It still reports known GPU work and all fallbacks.

## Supported

`Supported` is a product guarantee for a named capability and environment. It
requires:

- A concrete implementation path.
- Minimum versions and execution context.
- Runtime detection.
- Permission and identity behavior.
- A documented fallback or explicit absence.
- Reproducible tests on the claimed matrix.
- A maintenance and CI owner.

Documentation or a successful local probe alone may establish a finding, but not
a support guarantee.

## Browser-engine tripwires

The research must stop and request a scope decision if a proposal requires:

- General HTML parsing and browser-compatible error recovery.
- General DOM or Web API compatibility.
- JavaScript execution for UI behavior.
- Navigation or arbitrary website rendering.
- Complete CSS conformance or historical browser quirks.
- Browser networking, storage, origin, or sandbox semantics.
- A compatibility layer whose cost is comparable to adopting a browser engine.

Reusing a bounded standard algorithm or library is allowed when its contract can
remain smaller than these tripwires.
