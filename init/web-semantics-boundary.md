# Web semantics boundary

Status: active
Ratification: language ownership complete under ADR-0001; feature semantics open
Workstream: WS-00, WS-01, WS-02
Questions: RQ-0003, RQ-0004, RQ-0007, RQ-0041, RQ-0042

This matrix prevents familiar syntax from becoming an implicit browser
compatibility promise. ADR-0001 fixes the Fenestra-owned language boundary;
individual feature semantics remain open until their conformance evidence and a
more detailed ADR exist.

## Classification meanings

- `adopt`: preserve the useful concept and its explicitly named semantics.
- `adapt`: preserve the ergonomic idea but define Fenestra-specific semantics.
- `reject`: do not implement the browser concept as part of Fenestra.
- `open`: compare alternatives before choosing.

## Initial matrix

| Web concept | Posture | Fenestra boundary to investigate |
| --- | --- | --- |
| Nested elements | adapt | Typed component or node composition without a DOM requirement |
| Element names | adapt | Framework widgets and user components, not the HTML element catalog |
| Attributes and properties | adapt | Typed Rust values with explicit update behavior |
| Text children | adopt | Text content with native shaping, editing, and semantics |
| Event handlers | adapt | Rust callbacks or messages with a documented event model |
| Event capture and bubbling | open | Retain only if it improves composability without harmful reentrancy |
| Component-local state | adapt | Rust-owned reactive dependencies and transactions, not browser custom-element lifecycle |
| DOM | reject | No general browser document API or compatibility layer |
| HTML parsing | reject | No general parser, error recovery, quirks, or arbitrary page input |
| Rust macro authoring | adopt | Inline `ui!` lowers through the shared typed schema and runtime contract |
| Text markup authoring | adapt | External `.fen` is a compiled component DSL, not HTML or a production runtime document |
| CSS declaration blocks | adapt | Fenestra syntax uses registered typed properties and values |
| Construction and style IR | adapt | Specialized typed programs share schemas and source maps without forming a DOM or CSSOM |
| Cascade | adapt | Define explicit bounded precedence for defaults, themes, components, instances, and state |
| Specificity | reject | Do not inherit browser specificity; use scoped, documented precedence |
| Inheritance | adopt | Only for an explicit property set |
| Selectors | adapt | Prefer component-scoped parts, variants, states, and bounded theme matching |
| Pseudo-states | adapt | Framework interaction and semantic state, such as hover or disabled |
| CSS custom-property token substitution | reject | No arbitrary token streams, dynamic property names, or stringly typed inheritance |
| Fenestra typed properties and tokens | adopt | Registered value types, scope, inheritance, animation, and invalidation metadata |
| Media queries | adapt | Capability and environment conditions, not browser viewport compatibility |
| Box model | adapt | Explicit geometry semantics chosen for application UI |
| Flex layout | adapt | Required concept with Fenestra-owned semantics; exact subset and engine remain open |
| Grid layout | adapt | Required concept for dynamic application UI; exact subset and engine remain open |
| Block and inline formatting | open | Use bounded application semantics, not arbitrary document layout |
| Positioned layout | open | Define stacking, containing blocks, and overflow only as required |
| Scrolling | adopt | Native application behavior with explicit ownership and accessibility |
| Animations and transitions | adapt | Required concept integrated with frame scheduling, relayout, cancellation, and reduced motion; exact subset remains open |
| Filters and effects | adapt | Required bounded graphics concept with Fenestra semantics, not CSS compatibility; exact subset remains open |
| Browser pixels as oracle | reject | Fenestra has its own conformance and visual tolerances |
| CSSOM | reject | No public runtime stylesheet mutation or browser computed-style object model |
| JavaScript | reject | Rust owns initial core behavior and state; any future runtime is optional and separately scoped |
| Web APIs | reject | No general browser APIs, storage, workers, or timers contract |
| Navigation and URL loading | reject | Outside the UI framework runtime |
| Browser networking | reject | External integrations use maintained native stacks with their own contracts |
| Origin and browser sandbox | reject | Follow native process, OS permission, and integration-specific security models |
| Arbitrary website rendering | reject | Explicitly outside scope |

## Decision tests

A web-derived concept is retained only if it:

- Solves a ratified application scenario.
- Has semantics small enough to document and test completely.
- Maps coherently to Rust ownership and typed values.
- Works with incremental invalidation, text, accessibility, and native input.
- Does not require browser parsing, scripting, networking, or compatibility
  infrastructure.
- Can be implemented or reused at an acceptable maintenance cost.
- Preserves specialized typed construction and style representations rather
  than introducing dynamic node or property bags.

## Scope escalation rule

Any proposal that crosses a browser-engine tripwire in
[scope-and-terms.md](scope-and-terms.md) requires an explicit goal change before
research or implementation continues.

Unbounded structural matching such as unrestricted ancestor-dependent queries,
dynamic property names, arbitrary token streams, or public CSSOM mutation also
triggers a scope and invalidation-cost review even when no browser is embedded.
