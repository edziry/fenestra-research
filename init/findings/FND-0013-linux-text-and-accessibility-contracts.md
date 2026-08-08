# FND-0013: Linux text input and accessibility need distinct contracts

Status: complete
Questions: RQ-0011, RQ-0012, RQ-0043, RQ-0048
Platform scope: Native Wayland, native X11, XWayland, and AT-SPI desktops
Confidence: high

## Statement

A custom-drawn editable control needs backend-specific IME integration through
Wayland text-input or X11 XIM and a separate AT-SPI semantic provider. The
authoritative Fenestra text model must reconcile UTF-8 byte offsets, character
offsets, grapheme editing, selection, geometry, focus, and incremental events.

## Evidence

- SRC-0056 documents seat-scoped Wayland text-input state, UTF-8 surrounding
  text indexes, preedit, commit, delete, geometry, and atomic `done` batches.
- SRC-0093 documents XIM input methods, input contexts, focus, filtering,
  preedit, and lookup.
- SRC-0094 to SRC-0102 document the AT-SPI bus, provider object tree, roles,
  relations, cache, events, and character-offset text interface.

## Analysis

Keyboard mapping and compose handling do not replace IME. IME does not replace
the semantic provider. Because the protocols use different range units and may
query or mutate around focus changes, text, layout, and semantics need coherent
snapshots and explicit conversion rules.

## Counterevidence and limitations

- `text-input-v3` is unstable and may not be advertised in every target
  compositor or input-method environment.
- Source contracts do not prove behavior with IBus, Fcitx, Orca, Accerciser,
  virtualized controls, complex scripts, or password fields.
- A maintained abstraction may reduce integration work but needs its own source
  and experiment evidence.

## Architecture impact

- Make EXP-0005 a Linux architecture gate.
- Preserve a semantic tree with stable identity independently of visual nodes.
- Test Wayland, native X11, and XWayland IME paths separately.
