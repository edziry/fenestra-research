# EXP-0007: Typed DSL and reactive runtime

Status: proposed
Owner: unassigned
Questions: RQ-0004 to RQ-0007, RQ-0009, RQ-0037, RQ-0042
Primary requirements: REQ-AUTH-002, REQ-AUTH-003, REQ-AUTH-005,
REQ-AUTH-007, REQ-REACT-001 to REQ-REACT-002, REQ-STYLE-001,
REQ-STYLE-003 to REQ-STYLE-004
Feasibility gates: FG-0001, FG-0002 partial, FG-0009 partial, FG-0010 partial
Decision: ADR-0001

## Hypothesis

External `.fen` and inline `ui!` can share typed component schemas,
construction and style linking, diagnostics, source maps, and one reactive
runtime while keeping production execution AOT and bounding update work and
memory under sustained churn.

## Fixture

Implement the same application through both frontends:

- nested components, typed properties, text, events, slots, and child rules;
- property-only reactive bindings and derived values;
- conditional fragments and keyed insert, remove, move, and update;
- scoped styles, component parts, states, variants, typed tokens, and animation;
- async completion, cancellation, disposal, panic isolation, and reentrancy;
- virtualized content, a popup, a second surface, and a custom widget;
- local and global style changes that trigger different relayout scopes.

The generated component schemas and runtime behavior must be equivalent even
when source syntax and expansion paths differ.

## Strategy lanes

1. Full description re-evaluation and whole-tree reconciliation as a baseline.
2. Direct typed property-slot updates for non-structural dependencies.
3. Direct slots plus keyed reconciliation inside dirty structural fragments.

All lanes emit the same mutation log and use the same downstream invalidation,
layout, semantics, hit-test, scene, and publication contracts.

## Comparison controls

- Pin a minimal Slint 1.17.1 fixture at commit
  `cf62c975c311e7036d599ed8ed0b7e6a8386a934` with Rust 1.92, exact features,
  and a declared license route. Use external `.slint` compilation and inline
  `slint!`, record their syntax differences, and exercise reactive property
  bindings. This is a workflow and architecture control, not a candidate result
  for Fenestra semantics.
- Retain Dioxus Core and Xilem or Masonry as controls for full-description and
  typed-view reconciliation boundaries.
- Generate dependency, feature, license, build, binary, and retained-memory
  reports for every external control before comparing ergonomics or cost.

## Diagnostic and tooling corpus

- Unknown component, property, part, state, variant, token, or event.
- Wrong value, event, child, slot, key, or token type.
- Property not registered as stylable or animatable.
- Out-of-scope style match and unsupported browser syntax.
- Construction and style schema or version mismatch.
- Duplicate or unstable key, recursive component, and dependency cycle.
- Use after component disposal and async completion after cancellation.
- Source mapping through `.fen`, macro expansion, generated Rust, and runtime
  inspection.

## Style semantics conformance

Compile the same versioned style fixtures through `.fen` and `ui!` and compare
their typed style programs and computed results. The corpus covers property
registration and value types, precedence, explicit inheritance, component
scope, parts, variants, states, theme tokens, bounded environment conditions,
documented matching precedence, tie-breaking, animation metadata, invalidation
classes, unsupported syntax, and schema-version mismatch. A complete
expected-value oracle, rather than browser output, decides correctness.

Each mutation records the matched rules, winning declaration, dependency edges,
computed value, animation route, and invalidation class. Local and global token
changes must prove their declared scope; unknown or rejected CSS-like syntax
must produce a source diagnostic instead of browser-style recovery.

## Reactive workloads

- Bursts and sustained writes with low and high fanout.
- Dependency chains, diamonds, equal derived results, and deliberate cycles.
- Subscription creation and removal during conditional and keyed churn.
- Concurrent input, timers, async results, animation, and multiple windows.
- Hidden, occluded, and slow-present states that test bounded backlog.

EXP-0006 owns large tree, relayout, scene, damage, and crossover conclusions.
This experiment isolates authoring, linking, dependency, and local diff cost.

## Measurements

- Clean, no-op, property, structure, and style build or reload distributions.
- Diagnostic latency, span accuracy, schema parity, source-map completeness,
  generated-code size, binary contribution, and retained syntax memory.
- Reactive writes, coalesced writes, derived evaluations, equal results,
  components executed, fragments reconciled, nodes diffed, slots changed, and
  dependency edges created or removed.
- Transaction time, allocations, retained CPU memory, queue depth, mutation age,
  input latency, missed deadlines, and post-disposal activity.

## Success conditions

- Both frontends produce equivalent typed schemas and observable runtime state.
- Both frontends produce equivalent style programs and computed results for the
  complete style corpus, including diagnostics and invalidation metadata.
- Production execution requires no `.fen` parser, style parser, JavaScript
  runtime, or VM.
- Every invalid fixture yields an actionable diagnostic at the originating
  source span.
- Non-structural changes avoid structural reconciliation; structural work stays
  within the owning keyed fragment.
- Cycles, cancellation, disposal, reentrancy, and panic have deterministic
  bounded behavior.
- Sustained churn cannot starve input or grow subscriptions, queues, or memory
  without limit.

## Artifacts

- Both source fixtures, generated artifacts, schemas, and linker manifest.
- Diagnostic corpus and source-map oracle.
- Raw build, update, allocation, memory, and queue traces.
- Runtime state-transition fixtures and minimized failures.
- Findings and ADR input for exact language and runtime contracts.

Documentary basis: SRC-0110, SRC-0112, SRC-0113, SRC-0135, FND-0019,
FND-0021, and FND-0037.
