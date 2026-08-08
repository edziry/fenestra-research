# Authoring alternatives study

Status: active
Decision: ADR-0001
Workstreams: WS-00, WS-01, WS-02, WS-10
Questions: RQ-0003 to RQ-0007, RQ-0041, RQ-0042
Scenarios: UI-001, UI-003, GFX-001, DEV-001
Budgets: BUD-BIN-001, BUD-BUILD-001
Last updated: 2026-08-07

This study validates how developers describe Fenestra interfaces through the
ratified external `.fen` and inline `ui!` routes. It deliberately separates
familiar markup ergonomics from runtime architecture. No implementation may
require general DOM or Web API compatibility, browser-compatible HTML parsing
and error recovery, JavaScript, or browser-compatible CSS behavior. A bounded
internal reconciliation tree called a virtual DOM is not itself a compatibility
promise when Fenestra's committed logical tree remains authoritative.

## Decision being validated

Validate an authoring and runtime family that:

- expresses nested components, typed properties, text, state, events, keyed
  repetition, conditional content, portals, and multiple windows;
- preserves source spans through diagnostics and inspection;
- supports custom widgets, custom drawing, native semantics, and accessibility;
- compiles or loads within ratified workflow budgets;
- maps into stable Fenestra-owned logical nodes;
- does not make authoring syntax the authoritative runtime representation.

ADR-0001 selects external `.fen` and inline `ui!` as the primary authoring
surfaces. Both must link through shared typed component schemas. The study still
decides their exact grammar, compiler boundary, tooling, diagnostics, source
maps, generated artifacts, and runtime implementation.

## Alternatives

### A: Inline Rust macro syntax

Example shape:

```rust
ui! {
    Window(title: "Notes") {
        Column(class: "content") {
            TextInput(value: state.title)
            Button(on_click: save) { "Save" }
        }
    }
}
```

Questions:

- Can procedural or declarative macro diagnostics point at the exact element,
  property, value, and child rule?
- Can IDE completion and formatting work without a separate language server?
- Does generated code make clean and incremental builds too expensive?
- Can hot reload replace style and structure while preserving safe state?

### B: Generated or low-level typed Rust builders

Example shape:

```rust
Window::new("Notes").child(
    Column::new()
        .class("content")
        .child(TextInput::new(state.title))
        .child(Button::new("Save").on_click(save)),
)
```

Questions:

- Is the syntax readable for deeply nested and conditional interfaces?
- Do ordinary Rust types produce better completion and diagnostics?
- Can source mapping and inspection recover meaningful logical element spans?
- How much type complexity leaks into normal application code?

This is not an equal primary authoring candidate. It may be generated output,
an internal construction substrate, or an explicit advanced escape hatch.

### C: External `.fen` component source

Example shape:

```text
<Window title="Notes">
  <Column class="content">
    <TextInput value={title} />
    <Button on:click={save}>Save</Button>
  </Column>
</Window>
```

This is a Fenestra language, not HTML. The parser accepts only registered
components, properties, expressions, and syntax.

Questions:

- Is build-time code generation sufficient for production, and can development
  reload consume only separately compiled, versioned IR?
- How are Rust expressions, generic components, imports, and lifetimes bounded?
- Can editor tooling, formatting, rename, and jump-to-definition be maintained?
- Does reload justify owning a parser, schema, source map, and language tooling?

### D: Ratified linked language family

Use `.fen` and `ui!` for component structure and Fenestra styles, with typed Rust
component definitions, behavior, and escape hatches. This is the selected
product family; evidence may narrow it but cannot silently replace it.

Questions:

- Does the hybrid remove repetition or merely create two debugging models?
- Is there one canonical schema, linker, and diagnostic path across the two
  specialized IRs?
- Can generated boundaries preserve types without opaque dynamic property maps?

### E: Direct imperative construction

Expose mutation of stable nodes as a low-level API and use declarative layers as
optional frontends.

Questions:

- Is this a useful custom-widget and tooling boundary?
- Can it remain safe without exposing invalid intermediate tree states?
- Does public imperative mutation make lifecycle and invalidation impossible to
  evolve?

This alternative may be an internal substrate even if it is not the primary
application syntax.

## Runtime update experiment lanes

| Route | Mechanism | Potential benefit | Primary risk |
| --- | --- | --- | --- |
| Reconciliation | Re-evaluate a description and diff stable keyed nodes | Familiar declarative composition and simple state-to-view model | Diff cost, identity surprises, lifecycle coupling |
| Direct reactive mutation | Signals update registered properties or child ranges | Granular work and stable object identity | Dependency complexity and hidden update ordering |
| Explicit messages | Components reduce messages into state and request updates | Deterministic sequencing and replay | Boilerplate and coarse invalidation |
| Ratified hybrid boundary | Direct typed property subscriptions plus keyed reconciliation inside dynamic structural fragments | Bounds diff work while retaining dynamic composition | Paths can diverge unless they emit one mutation record and transaction |

Each route must use the same committed-generation, invalidation, semantics, and
reentrancy rules from
[feasibility-spine-contract.md](feasibility-spine-contract.md).

## Shared typed compilation contract

The study must test two compact, versioned, specialized programs linked through
one schema manifest.

The construction IR contains:

- component or widget type identity;
- stable explicit key when required;
- typed property slots and values;
- child structure and portal or surface target;
- event or message bindings;
- style program references and permitted instance overrides;
- semantic overrides permitted by the widget contract;
- source file, byte span, expansion origin, and component call stack;
- frontend and schema version.

The style program IR contains:

- registered stylable property, part, state, variant, and token IDs;
- typed values and reactive expressions;
- scoped match plans and explicit precedence;
- inheritance, animation, and invalidation metadata;
- environmental dependencies and source spans.

The shared linker manifest contains component and property schema versions,
source maps, frontend version, and compatibility hashes. Neither IR may expose a
general DOM node API, CSSOM, or arbitrary string property bag. They may be
transient build outputs rather than runtime storage.

## Representative fixture

Implement the same `Notes` application in every viable alternative:

- Main window plus a modal or secondary window.
- Toolbar, form fields, button, status, image, scroll area, and virtualized list.
- Conditional validation message.
- Keyed insert, move, update, and delete operations.
- Sustained direct property churn and a local dynamic-branch reconciliation.
- Local and global typed-token changes that trigger different relayout scopes.
- Shared theme token and local state-dependent style.
- Async save operation with cancellation and error state.
- Custom progress widget with custom drawing, input, focus, and semantics.
- Editable international text fixture used by EXP-0005.
- Intentional authoring errors from the diagnostic corpus.

Do not simplify one candidate by omitting a task that another must express.

## Diagnostic corpus

Every candidate must report:

1. Unknown component.
2. Unknown property.
3. Wrong property type.
4. Missing required property.
5. Invalid child type or cardinality.
6. Duplicate or unstable key.
7. Invalid bounded style property or value.
8. Unsupported selector, out-of-scope part, or web syntax.
9. Event callback or message type mismatch.
10. Recursive component or lifecycle misuse.
11. Portal or surface target misuse.
12. Property declared in styles but not registered as stylable.
13. Typed-token mismatch or reactive dependency cycle.
14. Construction and style schema or version mismatch.
15. Runtime resource or component-load failure where applicable.

Score whether the diagnostic identifies the source span, component context,
expected contract, actual value, actionable correction, and expansion origin.

## Measurements

Budgets remain pending in
[`requirements-and-gates.md`](../requirements-and-gates.md). Record raw values for:

- source lines and tokens for each fixture task;
- clean build and no-op rebuild;
- incremental property, text, structure, and style edits;
- time to usable diagnostics for each invalid fixture;
- debug and release binary contribution by feature set;
- development IR load time and retained compiled-artifact memory, if reload is
  implemented;
- reload time and which state survives;
- allocations and nodes visited for each update type;
- reactive writes and coalesced writes, derived values evaluated, components
  re-evaluated, fragments reconciled, nodes diffed, and property slots changed;
- dependency fanout, changed edges, dirty layout roots, relayout nodes, and
  propagation depth;
- logical-tree source-map completeness;
- inspection steps needed to trace source, state, layout, semantics, and pixels.

Collect distributions across repeated builds after recording toolchain, cache,
machine, filesystem, linker, and feature configuration. Do not compare a warm
macro build with a cold external-codegen build.

## Qualitative review rubric

Use named reviewers and the same tasks. Score with written evidence:

- readability of normal and deeply nested composition;
- refactorability and IDE navigation;
- discoverability of components and properties;
- clarity of ownership, state, events, and async behavior;
- ease of extracting and parameterizing a component;
- ease of implementing a custom widget without bypassing core contracts;
- error recovery and confidence after a failed reload;
- ability to understand stable identity and lifecycle;
- inspection from authoring source to committed logical node.

A preference survey alone cannot pass the gate; measurements and correctness are
also required.

## Browser-boundary rejection tests

Reject or rescope a route if it requires any of the following to satisfy the
fixture:

- general HTML error recovery or unknown element behavior;
- arbitrary DOM mutation as the framework contract;
- JavaScript or a browser execution environment;
- browser CSS as the pixel or layout oracle;
- arbitrary web content, navigation, or Web APIs;
- stringly typed component properties that cannot be validated against a schema;
- a retained parser/runtime whose scope approaches a browser document engine.

## Native-control boundary test

For the custom widget and text field, compare:

1. Fenestra-drawn control with native semantic and IME adapters.
2. Hosted real OS control behind an explicit interop boundary.
3. Hybrid control only if it has a precise responsibility split.

Record styling, layout, focus, clipping, transforms, scaling, input, text,
accessibility, surface export, and compositing consequences. A hosted control that
cannot participate in the declared scene contract is not a transparent drop-in
replacement.

## Entry criteria

- Scenario classifications and measurement workloads are ratified.
- The initial widget, script, accessibility, and custom-drawing matrix exists.
- Candidate frontend implementations and component runtimes have primary-source
  records with versions and licenses.
- The specialized IR contract and runtime update lanes have disposable probe
  implementations or clear mock boundaries.

## Exit evidence

The study may recommend a route only when it provides:

- complete fixture implementations and diagnostic outputs;
- raw build, reload, runtime, allocation, and update measurements;
- stable identity and lifecycle traces;
- source-to-logical-node inspection results;
- custom-widget, text, and accessibility integration results;
- explicit browser-boundary analysis;
- dependency, license, maintenance, and replacement-cost comparison;
- reasons for rejecting or deferring every other route.

Until that evidence exists, exact grammar, tooling, and implementation remain
open and no example syntax is a compatibility promise. The `.fen`, `ui!`, AOT,
typed-schema, and browser-boundary constraints remain fixed by ADR-0001.
