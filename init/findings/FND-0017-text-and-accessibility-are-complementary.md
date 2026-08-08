# FND-0017: Text and accessibility remain complementary responsibilities

Status: complete
Questions: RQ-0010, RQ-0011, RQ-0012, RQ-0037, RQ-0043
Platform scope: cross-platform architecture
Confidence: high

## Statement

The recorded text engines and AccessKit solve adjacent but separate parts of an
editable control. A text engine can shape, lay out, edit, and sometimes
rasterize text; AccessKit carries stable semantic nodes and updates to native
adapters. Neither responsibility supplies the other or the platform IME bridge.

## Evidence

- SRC-0106 records Parley's layout and editing APIs plus optional AccessKit
  text-run output, while leaving root semantics and platform adapters to the
  application.
- SRC-0107 records cosmic-text layout, editing, and optional rasterization but no
  documented semantic or native IME adapter.
- SRC-0108 records AccessKit's retained semantic schema, stable IDs, actions, and
  update protocol rather than text shaping or widget semantics.
- SRC-0109 records separate Windows UI Automation and Unix AT-SPI adapters.

## Analysis

Fenestra needs an explicit text contract, semantic projection, and native IME
bridge even if it reuses all of these crates. Selection of a text engine cannot
implicitly select index units, text-range semantics, focus ordering, or native
adapter lifecycle.

## Counterevidence and limitations

- Parley's optional AccessKit output may reduce integration work for text runs.
- A higher-level widget system may already combine these responsibilities, but
  that combination has not been validated against Fenestra's contracts.
- No end-to-end assistive-technology or IME experiment has run.

## Architecture impact

- Keep shaping and layout, editing state, semantic projection, and platform
  adapters as named interfaces in EXP-0005.
- Treat Parley plus AccessKit as a candidate integration hypothesis, not a
  dependency decision.
- Trace one committed UI generation through text geometry, semantic updates,
  native actions, and reentrant callbacks.
