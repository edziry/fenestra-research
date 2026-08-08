# EXP-0005: Editable text, IME, and accessibility

Status: proposed
Owner: unassigned
Questions: RQ-0010, RQ-0011, RQ-0012, RQ-0013, RQ-0043, RQ-0048
Primary requirements: REQ-TEXT-001 to REQ-TEXT-002, REQ-IME-001,
REQ-INPUT-001 to REQ-INPUT-002, REQ-A11Y-001 to REQ-A11Y-002
Feasibility gates: FG-0003, FG-0005 partial, FG-0006 partial, FG-0009 partial

## Hypothesis

A stable text and semantic model can keep Rust text storage, grapheme editing,
platform IME ranges, caret geometry, focus, selection, and reentrant native
accessibility queries consistent for the ratified widget and script matrix.

## Required control

Build one custom-drawn editable control with:

- Multiline text, selection, caret, scrolling, clipboard, undo, and focus.
- Complex shaping, bidi, fallback, line breaking, and grapheme navigation cases.
- Preedit, commit, surrounding-text replacement, reconversion, candidate UI,
  layout change, dead and compose keys, and key repeat.
- Semantic role, name, value, state, actions, text ranges, caret, selection, live
  region mutation, and virtualized sibling content.

## Environments

- Windows text services and IME with Narrator and UI Automation clients.
- Wayland text-input with representative IBus or Fcitx and Orca or AT-SPI clients.
- Native X11 XIM and XKB with Orca or AT-SPI clients.
- XWayland recorded separately where it changes behavior.

## Global shortcut adjunct

Global shortcuts are an optional platform capability, not part of in-app key
routing. For every claimed environment, probe one named native registration
path and record registration, activation, conflict, duplicate ownership,
revocation, process restart, layout change, focus independence, identity, and
sandbox or compositor restrictions. Windows, Wayland portal or compositor,
native X11, and XWayland paths remain separate; an unavailable route returns a
typed result.

## Required observations

- Conversions among UTF-8 bytes, scalar values, grapheme clusters, and native
  range units.
- Caret and selection geometry under scale, scroll, bidi, and transforms.
- Candidate-window placement and focus transitions.
- Synchronization among edited text, layout, semantic state, and reentrant
  accessibility callbacks.
- End-to-end assistive-technology behavior, not only inspector output.
- Global-shortcut capability, registration owner, activation source, conflict,
  revocation, and lifecycle behavior independently from focused key events.

## Success conditions

- Every ratified editing and semantic operation has a deterministic model and
  passes on each claimed environment.
- No range conversion splits invalid text or corrupts selection and caret state.
- Reentrant callbacks do not deadlock, observe torn state, or block the UI beyond
  the ratified latency gate.
- Unsupported IME or semantic behavior is detected and scoped explicitly.
- Unsupported global shortcuts, conflicts, and revoked registrations are
  reported without stealing or silently replacing in-application shortcuts.

## Artifacts

- Probe source, text corpus, event traces, and environment manifests.
- Text index and editing contract findings.
- IME and accessibility capability matrices.
- Global-shortcut capability and lifecycle matrix.
- Raw interoperability results with assistive technologies.
