# FND-0005: Windows capture has distinct source paths

Status: complete
Questions: RQ-0026, RQ-0027, RQ-0028
Platform scope: Windows capture
Confidence: high

## Statement

Windows.Graphics.Capture, Desktop Duplication, and direct export of a
Fenestra-owned target solve different source classes and expose different
metadata and lifecycle. No one path establishes universal window, monitor,
region, and owned-surface capture.

## Evidence

- SRC-0029 to SRC-0031 document a session and D3D11 frame-pool model for window
  or monitor capture.
- SRC-0032 and SRC-0033 document per-output Desktop Duplication with dirty, move,
  cursor, wait, timeout, and invalidation behavior.
- SRC-0036 to SRC-0039 document resource sharing and synchronization primitives
  needed by a separate direct-export path.

## Analysis

The capability matrix and experiments must retain separate rows for direct owned
export, platform capture of an owned window, third-party window, monitor, output
duplication, and region strategies.

## Counterevidence and limitations

- The sources do not establish behavior for every minimized, occluded, protected,
  HDR, multi-adapter, or remote-session case.
- An OS-selected arbitrary region remains an open capability question.

## Architecture impact

- Keep source adapters behind a common raw-frame contract, not a common promise
  of source semantics.
- Run EXP-0002 and EXP-0003 independently.
