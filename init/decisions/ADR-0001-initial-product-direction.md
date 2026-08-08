# ADR-0001: Ratify the initial Fenestra product direction

Status: complete
Date: 2026-08-07
Questions: RQ-0001 to RQ-0007, RQ-0019, RQ-0020, RQ-0026 to RQ-0034,
RQ-0041, RQ-0042, RQ-0046, RQ-0049 to RQ-0054
Confidence: high for product intent; feasibility remains unproven

## Context

The initial research package intentionally kept authoring, controls, style,
runtime updates, graphics scope, platform tiers, mobile, and media ownership
open. Experiments cannot be interpreted coherently until the product direction
separates required framework behavior from optional ecosystem work.

This record ratifies product constraints. It does not select a renderer, layout
crate, exact grammar, public API, or implementation strategy, and it does not
claim that any feasibility gate has passed.

## Alternatives considered

- Use browser-compatible HTML and CSS with a browser, WebView, or web runtime.
- Use only hosted operating-system controls and accept their composition limits.
- Use a virtual tree and general reconciliation for every update.
- Include capture, codecs, audio, and transport in the framework.
- Make mobile a first-cycle support target.
- Build a Rust-owned, AOT UI engine with bounded web-inspired authoring and
  explicit extension boundaries.

## Decision

Fenestra will investigate the following product direction:

1. The initial product is a Rust-native UI and advanced 2D graphics framework.
   It must support conventional application UI, custom widgets, complex canvas
   content, paths, text, raster images, SVG, textures, layers, clips, effects,
   render-to-texture, and a bounded custom material or shader escape hatch.
2. Windows, native Wayland, and native X11 are separate Tier A candidates.
   XWayland is investigated as a distinct compatibility environment. Mobile is
   not an initial support promise, but core contracts must avoid unnecessary
   desktop-only assumptions so a later mobile study can evaluate AOT native and
   optional-runtime routes.
3. Production UI behavior is Rust AOT. A browser, WebView, DOM, CSSOM,
   JavaScript runtime, and VM are not required. A future optional scripting or
   VM adapter may be studied only behind a boundary that does not own the core
   UI tree or make normal applications depend on it.
4. The primary authoring family contains external `.fen` component files and an
   inline Rust `ui!` macro. Both must use the same typed component schemas,
   diagnostics model, and runtime contracts. Exact syntax remains subject to
   implementation and tooling evidence.
5. Fenestra owns a typed component-scoped style language. It may reuse useful
   CSS concepts and algorithms, but CSS syntax or browser compatibility is not
   the framework contract. Component construction and style programs remain
   specialized representations linked through a shared typed schema rather
   than collapsing into a general DOM-like IR.
6. The runtime must support high-churn reactive applications. Compiled bindings
   and direct property updates are the normal path; keyed reconciliation is
   localized to dynamic structural regions such as lists and conditional
   branches. All paths enter one transactional mutation and invalidation model.
7. Fenestra-drawn and hosted native controls are explicit families. The drawn
   core-control family needs a coherent accessible default design system,
   bounded platform adaptation, typed theming, and full public restyling without
   behavioral forks; this is not a promise to copy operating-system pixels.
   Both families may share semantic behavior, but a hosted native control is
   never substituted silently for a fully styleable Fenestra control.
8. The core exposes safe, bounded export of Fenestra-owned offscreen or
   presentable surfaces, textures, handles, and synchronization leases where a
   backend permits it. Native platform capture is a separate external source
   path. Capturing external windows or monitors, audio capture, downstream media
   conversion, encoding, codecs, transport, and streaming belong to applications
   or external crates. A later first-party adapter requires a new scope decision.

## Consequences

- Reactivity, relayout, custom drawing, and rich graphics become core
  feasibility requirements rather than optional polish.
- A compiled template is not frozen UI. Runtime state can change properties,
  structure, intrinsic sizes, layout, semantics, hit testing, paint, and
  composition.
- The authoring study now compares implementations of a selected language
  family, diagnostics, tooling, and lowering contract rather than reopening a
  browser or runtime-loader route.
- The style study must define typed properties, component parts, states, theme
  tokens, precedence, inheritance, animation, invalidation classes, and unknown
  syntax behavior.
- Native hosted controls require explicit capability and composition limits.
- Drawn controls require a measured default design system; reference pixels or
  subjective preference alone cannot establish its quality.
- Existing capture and media evidence is retained for possible ecosystem work,
  but native capture, audio, encoding, and transport no longer gate the initial
  Fenestra go decision.
- Surface export still constrains renderer resource ownership early enough to
  avoid an unnecessarily closed architecture.
- Mobile awareness is an architectural review criterion, not a promise to ship
  Android or iOS in the initial phase.

## Evidence and ratification artifacts

- [Initial research ratification slate](../ratification-slate.md)
- [Representative scenarios](../scenarios.md)
- [Requirements and feasibility gates](../requirements-and-gates.md)
- [Authoring and style runtime boundary](../architecture/authoring-style-runtime-boundary.md)

This record captures a product direction. Technical claims within that
direction require the sources, findings, experiments, and gates linked by the
evidence ledger.

## Revisit when

- The `.fen` and `ui!` routes cannot share types, source mapping, tooling, or
  runtime behavior within the ratified workflow budgets.
- High-churn workloads cannot remain correct and bounded without a materially
  different update architecture.
- Required graphics or accessibility behavior cannot be provided by
  Fenestra-drawn controls at a sustainable cost.
- A mobile target demonstrates a core assumption that cannot be isolated behind
  platform adapters.
- A concrete product requires first-party native capture or media ownership.
