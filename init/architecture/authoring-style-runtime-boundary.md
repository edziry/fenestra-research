# Authoring, style, and reactive runtime boundary

Status: active
Decision: ADR-0001
Workstreams: WS-01, WS-02, WS-04, WS-05
Questions: RQ-0004 to RQ-0009, RQ-0014 to RQ-0021, RQ-0041, RQ-0042,
RQ-0052 to RQ-0054
Experiments: EXP-0001, EXP-0006 to EXP-0010
Last updated: 2026-08-07

This document turns the ratified product direction into a falsifiable boundary.
It fixes responsibilities while leaving exact syntax, storage, dependencies,
and algorithms open to measured comparison.

## Non-static AOT model

Fenestra compiles authoring declarations and dependency routes ahead of time.
It does not compile a fixed set of pixels or immutable geometry.

```text
`.fen` source             inline `ui!` macro
      \                       /
       component schema and type checking
          |                         |
  construction IR           style program IR
          \                         /
            typed schema linker
                    |
      AOT artifacts: generated Rust and/or
              static typed tables
                    |
         retained reactive UI runtime
```

The two IRs share component type IDs, property schemas, source maps, versioning,
stable schema symbols, and source anchors. The construction IR alone carries
explicit instance keys and structural-region descriptors. Runtime construction
creates component-instance, fragment, and logical-node identities. The IRs
remain specialized so Fenestra does not create a universal DOM-like node and
string-property representation.

Production binaries must not require a `.fen` parser, style parser, VM, or
JavaScript runtime. Development reload may consume separately compiled and
versioned IR only if state preservation, schema migration, diagnostics, and
failure recovery are explicit.

## Construction responsibilities

The component frontend must express:

- typed component invocation, properties, text, and child contracts;
- conditional branches and keyed repeated regions;
- event or message bindings and Rust-owned state dependencies;
- portals, popups, multiple windows, layers, and virtualized content;
- semantic roles or overrides allowed by a component schema;
- custom widgets that still participate in measurement, layout, input, focus,
  semantics, painting, and recovery;
- complete source spans through external files, macro expansion, generated
  Rust, runtime inspection, and diagnostics.

Static structure may lower directly to construction instructions. A dynamic
branch lowers to an explicit structural region with stable keys and lifecycle
rules; it does not require whole-tree reconciliation.

## Style responsibilities

The Fenestra style language is its own typed contract. It may adopt or adapt
proven CSS concepts without accepting arbitrary CSS input or browser behavior.

Each stylable property schema records at least:

- stable property identity and value type;
- default value and whether inheritance is allowed;
- whether the value is animatable and how interpolation is defined;
- whether it affects style matching, intrinsic measurement, layout, semantics,
  hit testing, paint, or composition;
- platform, widget-family, and renderer capability constraints;
- serialization or reload rules when development reload is supported.

Component-defined style properties are registered typed inputs, not arbitrary
token bags. A custom property can feed existing properties or a component's
explicit layout, paint, or material implementation. It cannot silently invent a
new engine phase.

Component internals are scoped by default. A component exposes named parts,
states, variants, and inheritable values deliberately. Global descendant
matching, unrestricted structural selectors, and implicit access to private
children require separate evidence because they enlarge invalidation and
compatibility costs.

Unknown components, properties, values, parts, states, and unsupported syntax
produce actionable diagnostics. They are not ignored through browser-style
error recovery.

## Reactive update contract

Every state mechanism lowers to one mutation protocol:

```text
input, timer, async result, or application state
  -> bounded mutation transaction
  -> direct property updates and local structural reconciliation
  -> typed invalidation propagation
  -> affected style, intrinsic, layout, semantic, hit-test, paint,
     and composition work
  -> atomic immutable generation publication
  -> render and present
```

The default route should update known property slots directly. Keyed
reconciliation is reserved for structural regions whose members or ordering
change. Signals, messages, reducers, or external state stores may be authoring
interfaces, but none bypass transaction, invalidation, generation, or queue
rules.

Multiple mutations before a frame opportunity are coalesced without losing
state transitions. A slow renderer or hidden window cannot create unbounded
pending descriptions, frames, callbacks, or retained resources.

## Relayout contract

Dynamic layout is mandatory. Runtime changes may alter text, intrinsic sizes,
constraints, Flexbox or Grid participation, scroll extents, ordering, window
size, scale, or an entire theme.

Incremental layout is an optimization, not a correctness promise that every
change remains local. The engine must:

- propagate dependencies through the affected ancestors and descendants;
- support explicit layout-containment boundaries where their semantics are
  correct;
- cache intrinsic measurements only with complete dependency keys;
- compare incremental geometry with a clean full-layout oracle;
- choose full recomputation when dependency tracking is invalid or more costly;
- publish layout, hit testing, semantics, and scene data from one generation.

Reading geometry normally observes the last committed generation. Any API that
forces synchronous layout must be explicit and instrumented so application code
cannot cause hidden repeated relayout accidentally.

## Animation and layout shifts

- Composition-only animation should avoid layout when transforms, opacity, or
  a backend layer can preserve the intended semantics.
- Layout-affecting animation is supported and performs the required style,
  intrinsic, and layout work for each committed frame.
- A layout-transition facility may interpolate from old to new committed
  geometry when hit testing, focus, semantics, reduced motion, interruption, and
  cancellation rules are defined.
- Scroll anchoring, focus preservation, and virtualized identity must prevent
  expected reactive changes from becoming accidental visual or semantic jumps.

## Rich graphics boundary

The retained scene and custom drawing contracts must accommodate paths, text,
raster images, SVG, gradients, patterns, textures, clips, masks, filters,
shadows, layers, blend behavior, render-to-texture, and a bounded custom material
or shader escape hatch. Three-dimensional scene authoring is outside the initial
scope.

A custom canvas or material does not bypass declared bounds, resource lifetime,
damage, hit testing, accessibility, color, device-loss, or fallback contracts.
Unknown paint bounds remain correct through a full-damage fallback.

## Native control boundary

Fenestra-drawn controls participate in the complete style, scene, transform,
texture, transparency, and animation model. Hosted native controls use an
explicit family and declare the styling, clipping, composition, focus,
accessibility, and platform limitations they can actually support. Both may
share higher-level semantic actions, but neither is a silent implementation of
the other.

## Mobile-awareness review

The initial runtime targets desktop backends, but shared contracts should avoid
assuming a mouse, hover, desktop window decorations, unrestricted filesystem,
or one fixed density model. Input modality, safe-area and scale inputs,
lifecycle suspension, touch, and backend surface ownership remain explicit.

This review does not add Android, iOS, a VM, or a mobile renderer to the initial
support matrix.

## Evidence required

- The same fixture implemented through `.fen` and `ui!`, with matching typed
  behavior and source mapping.
- A diagnostic corpus for schemas, properties, parts, states, keys, and dynamic
  branches.
- High-churn workloads covering property changes, structural mutations, text
  reflow, Grid and Flexbox changes, continuous resize, animation, virtualization,
  global theme changes, and 60 Hz plus high-refresh presentation.
- Full-construction and full-layout oracles for every incremental lane.
- Allocations, retained memory, nodes visited, dependency propagation, stage
  timing, frame age, input latency, and missed-deadline distributions.
- Rich graphics fixtures with known and unknown bounds, resource churn, device
  loss, and software or reduced-feature fallback.

Until this evidence exists, the boundary is ratified but its implementation is
not selected.
