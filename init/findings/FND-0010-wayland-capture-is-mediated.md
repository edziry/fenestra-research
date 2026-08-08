# FND-0010: Wayland desktop capture is mediated and source-specific

Status: complete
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

Portal plus PipeWire is a proposed baseline for desktop-managed Wayland capture,
not a support decision. Direct export of an owned render target belongs to a
renderer tee experiment, while portal-selected windows and monitors belong to a
permission and source lifecycle experiment.

## Counterevidence and limitations

- Desktop portal backends can expose different capabilities and behavior.
- The staging direct-capture protocols may become viable in selected future
  environments.
- No source class is yet measured under revocation, screen lock, restart, or
  sandbox conditions.

## Architecture impact

- Keep owned-surface export and desktop capture as separate source adapters.
- Require source, cursor, permission, restore, close, and stream-identity state
  in the capture contract.
- Never log restore tokens or treat them as permanent authorization.
