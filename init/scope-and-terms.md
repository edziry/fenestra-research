# Scope and terms

Status: active
Ratification: product boundary complete under ADR-0001; exact support remains open
Workstream: WS-00
Questions: RQ-0001, RQ-0002, RQ-0003, RQ-0041, RQ-0051 to RQ-0054

This document defines project terms used by the initial feasibility study. These
are normative research definitions, not claims about current platform support.
Platform facts require source or experiment records.

## Scope statement

Fenestra is intended to be a Rust UI and advanced 2D graphics framework. The
initial Tier A backend families are Windows, native Wayland, and native X11;
XWayland is a distinct compatibility environment. Fenestra borrows selected
authoring ideas from HTML and CSS but owns runtime semantics, trees, layout,
rendering, native surfaces, input, accessibility, and lifecycle.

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
- Canvas, vector, image, SVG, texture, layer, effect, and custom-material
  contracts for advanced 2D graphics.
- Safe export of Fenestra-owned offscreen and presentable surfaces.
- Resource lifetime, recovery, diagnostics, and testing seams.

Core surface-export responsibility ends at the owned-surface export lease. It
does not extend to native capture, audio, downstream media conversion, encoding,
codecs, or transport.

## Optional adapters

Optional adapters integrate capabilities that are not required by every UI:

- Notifications and desktop identity.
- Platform capture of owned or external content as a separate source path.
- Audio capture.
- Downstream media conversion after an exported or captured frame exists.
- Hardware and software encoding.
- Media transport stacks.
- Packaging-specific activation and system integration.

Adapters may be first-party in a later goal without becoming part of the core
runtime contract. The architecture must keep them replaceable and
capability-discoverable.

## Native

`Native` means all of the following:

- The application is an OS process using native window, input, accessibility,
  graphics, and system APIs.
- Fenestra presents pixels through native surfaces or swapchains.
- A browser, WebView, DOM implementation, JavaScript runtime, VM, and web
  renderer are not embedded or required to execute the initial UI core.
- Platform permissions, security models, event-loop restrictions, and lifecycle
  remain visible.

Fenestra-drawn and hosted real OS controls are explicit families. Fenestra
controls own their drawing and participate in the complete style and scene
model. Hosted controls expose their actual platform composition and styling
limits and are never transparent substitutes.

## Native-quality drawn controls

`Native-quality` is a bounded design-quality target for Fenestra-drawn controls,
not a promise of OS-owned widgets or pixel parity with an operating system. It
means a versioned review and conformance rubric demonstrates coherent visual
hierarchy and states, familiar platform interaction conventions where chosen,
accessibility, adaptation, complete public theming, and bounded runtime resource
cost. EXP-0010 must ratify the exact rubric, thresholds, reviewers, fixtures,
and representative-user tasks before it can issue a pass verdict.

## HTML-like

`HTML-like` describes authoring ergonomics, not compatibility. Candidate traits:

- Nested declarative components.
- Named elements and properties.
- Text and child content.
- Event bindings and conditional composition.
- Familiar inspection of a logical tree.

The primary syntax family is an external `.fen` component format and an inline
Rust `ui!` macro. Both compile AOT through shared typed component schemas and
specialized construction and style programs. It does not imply an HTML parser,
DOM, browser element catalog, custom elements API, navigation, or web scripting.

## Fenestra style language

The Fenestra style language is a component-scoped, typed authoring contract. It
may adopt or adapt selected CSS ideas and algorithms:

- Registered stylable properties and typed values.
- Explicit inheritance for selected properties.
- Documented precedence and scoped matching.
- Named component parts, variants, and state-dependent styling.
- Typed theme tokens and environment conditions.
- Familiar layout concepts where they meet product requirements.
- Animation and a declared invalidation class for each property.

It does not imply CSS syntax, CSSOM, arbitrary token substitution, browser error
recovery, historical quirks, arbitrary website layout, or pixel compatibility
with browsers. Unknown syntax is diagnosed instead of ignored.

## AOT and reactive

`AOT` means component structure, schemas, style programs, bindings, and source
maps are compiled before production execution. It does not mean fixed geometry
or pixels.

`Reactive` means runtime state can update typed property slots and local dynamic
structure. Those updates enter a bounded transaction, propagate typed
invalidation, recompute as much style and layout as correctness requires, and
publish one coherent generation. Keyed reconciliation is localized to dynamic
structural regions rather than applied to the whole application by default.

## UI representations

- `Logical tree`: component-visible structure and stable identity.
- `Semantic tree`: roles, names, states, actions, relations, and text ranges
  exposed to accessibility and automation.
- `Style data`: declared and computed style values plus dependency information.
- `Layout tree`: geometry, intrinsic measurements, scroll state, and baselines.
- `Scene`: retained visual primitives, clips, transforms, layers, and ordering.
- `Render graph`: GPU or CPU work and resource dependencies for a frame.
- `Platform surface`: native window, offscreen target, or presentation surface.
- `Construction IR`: compiled typed instructions for component structure,
  bindings, keys, child slots, events, and source mapping.
- `Style program IR`: compiled typed style rules, properties, tokens, states,
  dependencies, invalidation classes, and source mapping.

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

## Owned-surface export

Core export conclusions remain separate for:

1. A Fenestra-owned offscreen render target.
2. A Fenestra-owned resource associated with a presentable surface where the
   backend permits safe sharing.

An export lease describes resource identity, format, color, alpha, dimensions,
damage, synchronization, adapter, lifetime, release, and fallback. It is not a
screen-capture, video-frame, audio, encoder, or transport contract.

Platform capture of a window, monitor, region, or desktop composition belongs to
external adapters. The retained capture source taxonomy remains historical
research and cannot imply a core support promise.

Native platform capture is parallel to owned-surface export: it obtains frames
from an operating-system source API rather than by treating a Fenestra lease as
a captured window or desktop. An external application may later combine both
source families, but their authority and evidence remain separate.

## Real time

`Real time` for core UI means the update-to-present path meets a predeclared
workload, latency distribution, correctness, recovery, and bounded-resource
budget. A demonstration that merely appears interactive is not sufficient.

## Zero-copy

`Zero-copy` is not used as an absolute feasibility claim. Research records each
edge as one of:

- CPU mapping or pixel readback.
- GPU blit.
- GPU format conversion.
- Cross-adapter transfer.
- Cross-process import or export.

A core export fast path may claim `zero CPU pixel copies` only when its copy
ledger supports that statement. It still reports known GPU work and all
fallbacks. Downstream encoder behavior is outside that claim.

A future external media goal may classify opaque encoder behavior as documented,
measured, inferred, or unobservable in its own downstream ledger. That category
is not part of the core export measurement boundary.

## Mobile-aware

`Mobile-aware` means shared contracts avoid unnecessary assumptions about a
mouse, hover, desktop decorations, unrestricted filesystem access, one density,
or uninterrupted foreground execution. Input modality, touch, safe areas,
scale, lifecycle suspension, and platform surface ownership remain explicit.

It does not mean Android or iOS implementation, CI coverage, packaging, a VM,
or a mobile support promise in the initial study.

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
- JavaScript or a VM required for core UI behavior. A future optional runtime
  requires a new scope, ownership, and threat-model decision.
- Navigation or arbitrary website rendering.
- Complete CSS conformance or historical browser quirks.
- Browser networking, storage, origin, or sandbox semantics.
- A compatibility layer whose cost is comparable to adopting a browser engine.

Reusing a bounded standard algorithm or library is allowed when its contract can
remain smaller than these tripwires.
