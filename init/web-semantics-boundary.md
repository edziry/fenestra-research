# Web semantics boundary

Status: proposed
Workstream: WS-00, WS-01, WS-02
Questions: RQ-0003, RQ-0004, RQ-0007, RQ-0041, RQ-0042

This matrix prevents familiar syntax from becoming an implicit browser
compatibility promise. `Adopt`, `adapt`, and `reject` are research postures until
an ADR records the final contract.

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
| Component-local state | adapt | Rust-owned state or signals, not browser custom-element lifecycle |
| DOM | reject | No general browser document API or compatibility layer |
| HTML parsing | reject | No general parser, error recovery, quirks, or arbitrary page input |
| Rust macro authoring | open | Compare typed syntax, diagnostics, source mapping, and build cost |
| Text markup authoring | open | Compare reload and tooling benefits against runtime parser cost |
| CSS declaration blocks | adapt | Bounded grammar and typed values |
| Cascade | open | Keep only a documented bounded order needed by product scenarios |
| Specificity | open | Compare familiar selector rules with simpler scoped alternatives |
| Inheritance | adopt | Only for an explicit property set |
| Selectors | open | Compare bounded selectors, component scoping, and direct style binding |
| Pseudo-states | adapt | Framework interaction and semantic state, such as hover or disabled |
| Custom properties | open | Compare typed variables and token systems with CSS-like variables |
| Media queries | adapt | Capability and environment conditions, not browser viewport compatibility |
| Box model | adapt | Explicit geometry semantics chosen for application UI |
| Flex layout | open | Reuse if candidate engines meet ratified conformance cases |
| Grid layout | open | Include only if required scenarios justify cost |
| Block and inline formatting | open | Use bounded application semantics, not arbitrary document layout |
| Positioned layout | open | Define stacking, containing blocks, and overflow only as required |
| Scrolling | adopt | Native application behavior with explicit ownership and accessibility |
| Animations and transitions | open | Integrate with frame scheduler and reduced-motion semantics if retained |
| Filters and effects | open | Renderer capability, not CSS compatibility |
| Browser pixels as oracle | reject | Fenestra has its own conformance and visual tolerances |
| JavaScript | reject | Rust owns behavior and state |
| Web APIs | reject | No general browser APIs, storage, workers, or timers contract |
| Navigation and URL loading | reject | Outside the UI framework runtime |
| Browser networking | reject | Media adapters use maintained native stacks with their own contracts |
| Origin and browser sandbox | reject | Follow native process, OS permission, and adapter security models |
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

## Scope escalation rule

Any proposal that crosses a browser-engine tripwire in
[scope-and-terms.md](scope-and-terms.md) requires an explicit goal change before
research or implementation continues.
