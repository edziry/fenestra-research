# FND-0006: The candidate Windows custom-text route combines TSF and UIA

Status: complete
Questions: RQ-0011, RQ-0012, RQ-0043
Platform scope: Windows text and accessibility
Confidence: medium

## Statement

The recorded candidate route for a custom-drawn editable Fenestra control uses a
TSF text-store integration for editing and IME plus a UI Automation provider for
semantic and assistive-technology access. The documented responsibilities are
distinct; neither candidate contract replaces the other.

## Evidence

- SRC-0022 to SRC-0024 document TSF architecture, application text-store
  responsibilities, text and selection access, geometry, and lock behavior.
- SRC-0025 and SRC-0026 document UI Automation provider and tree
  responsibilities for custom controls.

## Analysis

The authoritative text model must support native range conversion, surrounding
text, selection, caret and range geometry, lock-scoped callbacks, semantic text
ranges, and reentrancy. Text and accessibility cannot be adapters added after the
widget model is fixed.

## Counterevidence and limitations

- The documentation does not prove end-to-end behavior with the ratified IME,
  language, Narrator, automation, and virtualized-widget matrix.
- The recorded sources do not eliminate IMM32 compatibility paths, a hosted
  native control, or another bounded text-service integration.
- AccessKit may reduce provider work but still requires separate source and
  experiment evidence.

## Architecture impact

- EXP-0005 is a Windows architecture gate.
- Preserve stable identity and coherent snapshots between text, layout, and the
  semantic tree.
- Compare TSF plus UIA with any retained compatibility or hosted-control route
  before declaring it the only supported implementation.
