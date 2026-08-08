# FND-0010: Wayland desktop capture is mediated and source-specific

Status: complete
Scope disposition: retained external capture evidence; implementation
recommendations deferred by ADR-0001
Questions: RQ-0026, RQ-0027, RQ-0034
Platform scope: Native Wayland desktop capture
Confidence: high

## Statement

The documented XDG ScreenCast path creates a permission-mediated session,
selects advertised source classes, starts through the desktop portal, and opens
a restricted PipeWire remote. It does not establish direct export of a
Fenestra-owned surface, universal programmatic source selection, or system-audio
capture.

## Evidence

- SRC-0060 documents ScreenCast source and cursor modes, session lifecycle,
  restore tokens, PipeWire stream identity, and the restricted remote.
- SRC-0061 to SRC-0064 document asynchronous request, parent-window, backend,
  and related remote-desktop contracts.
- SRC-0057 and SRC-0058 document separate staging image-capture protocols.
- SRC-0045 does not give an ordinary Wayland client access to other clients'
  surface contents.

## Analysis

Portal plus PipeWire is a candidate for a future desktop-managed Wayland capture
goal, not a core support decision. Active direct export of an owned render
target belongs to EXP-0002; portal-selected windows and monitors belong to a
future permission and source-lifecycle experiment.

## Counterevidence and limitations

- Desktop portal backends can expose different capabilities and behavior.
- The staging direct-capture protocols may become viable in selected future
  environments.
- No source class is yet measured under revocation, screen lock, restart, or
  sandbox conditions.

## Architecture impact

- Keep owned-surface export in core and desktop capture in a future external
  adapter; neither is evidence for the other.
- A future capture contract must include source, cursor, permission, restore,
  close, and stream-identity state.
- Never log restore tokens or treat them as permanent authorization.
