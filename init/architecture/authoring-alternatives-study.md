# Authoring alternatives study

Status: proposed
Workstreams: WS-00, WS-01, WS-02, WS-10
Questions: RQ-0003 to RQ-0007, RQ-0041, RQ-0042
Scenarios: UI-001, DEV-001
Budgets: BUD-BIN-001, BUD-BUILD-001
Last updated: 2026-08-07

This study compares how developers describe Fenestra interfaces. It deliberately
separates familiar markup ergonomics from runtime architecture. No candidate may
require general DOM or Web API compatibility, browser-compatible HTML parsing
and error recovery, JavaScript, or browser-compatible CSS behavior. A bounded
internal reconciliation tree called a virtual DOM is not itself a compatibility
promise when Fenestra's committed logical tree remains authoritative.

## Decision being prepared

Choose an authoring route and runtime update model that:

- expresses nested components, typed properties, text, state, events, keyed
  repetition, conditional content, portals, and multiple windows;
- preserves source spans through diagnostics and inspection;
- supports custom widgets, custom drawing, native semantics, and accessibility;
- compiles or loads within ratified workflow budgets;
- maps into stable Fenestra-owned logical nodes;
- does not make authoring syntax the authoritative runtime representation.

The authoring route and update model are related but separate decisions. A Rust
macro can emit either reconciliation instructions or direct stable-node
mutations. External markup can compile to either the same typed IR or generated
Rust.

## Alternatives

### A: Rust macro syntax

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

### B: Typed Rust builders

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

### C: External bounded markup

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

- Is build-time code generation sufficient, or is a runtime loader required?
- How are Rust expressions, generic components, imports, and lifetimes bounded?
- Can editor tooling, formatting, rename, and jump-to-definition be maintained?
- Does reload justify owning a parser, schema, source map, and language tooling?

### D: Hybrid markup and typed Rust

Use external or macro markup for structure and styles, with typed Rust component
definitions, behavior, and escape hatches.

Questions:

- Does the hybrid remove repetition or merely create two debugging models?
- Is there one canonical typed IR and diagnostic path?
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

## Runtime update alternatives

| Route | Mechanism | Potential benefit | Primary risk |
| --- | --- | --- | --- |
| Reconciliation | Re-evaluate a description and diff stable keyed nodes | Familiar declarative composition and simple state-to-view model | Diff cost, identity surprises, lifecycle coupling |
| Direct reactive mutation | Signals update registered properties or child ranges | Granular work and stable object identity | Dependency complexity and hidden update ordering |
| Explicit messages | Components reduce messages into state and request updates | Deterministic sequencing and replay | Boilerplate and coarse invalidation |
| Hybrid | Structural reconciliation with direct property subscriptions | May bound diff work while retaining composition | Two update paths can diverge or complicate debugging |

Each route must use the same committed-generation, invalidation, semantics, and
reentrancy rules from
[feasibility-spine-contract.md](feasibility-spine-contract.md).

## Common typed IR hypothesis

The study should test whether every viable frontend can lower into a compact,
versioned construction IR containing:

- component or widget type identity;
- stable explicit key when required;
- typed property slots and values;
- child structure and portal or surface target;
- event or message bindings;
- style references and inline typed declarations;
- semantic overrides permitted by the widget contract;
- source file, byte span, expansion origin, and component call stack;
- frontend and schema version.

The IR must not contain a general DOM node API or arbitrary string property bag.
It may be transient build output rather than runtime storage.

## Representative fixture

Implement the same `Notes` application in every viable alternative:

- Main window plus a modal or secondary window.
- Toolbar, form fields, button, status, image, scroll area, and virtualized list.
- Conditional validation message.
- Keyed insert, move, update, and delete operations.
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
8. Unsupported selector or web syntax.
9. Event callback or message type mismatch.
10. Recursive component or lifecycle misuse.
11. Portal or surface target misuse.
12. Runtime resource or component-load failure where applicable.

Score whether the diagnostic identifies the source span, component context,
expected contract, actual value, actionable correction, and expansion origin.

## Measurements

Budgets remain pending in `requirements-and-gates.md`. Record raw values for:

- source lines and tokens for each fixture task;
- clean build and no-op rebuild;
- incremental property, text, structure, and style edits;
- time to usable diagnostics for each invalid fixture;
- debug and release binary contribution by feature set;
- runtime parse or load time and retained syntax memory, if any;
- reload time and which state survives;
- allocations and nodes visited for each update type;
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
accessibility, capture, and compositing consequences. A hosted control that
cannot participate in the declared scene contract is not a transparent drop-in
replacement.

## Entry criteria

- Scenario classifications and measurement workloads are ratified.
- The initial widget, script, accessibility, and custom-drawing matrix exists.
- Candidate frontends and component runtimes have primary-source records with
  versions and licenses.
- The common IR hypothesis and runtime update alternatives have disposable probe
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

Until that evidence exists, authoring alternatives remain open and no example
syntax is a compatibility promise.
