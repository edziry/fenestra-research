# FND-0005: Windows capture has distinct source paths

Status: complete
Scope disposition: owned-resource export informs core; native capture evidence
is deferred by ADR-0001
Questions: RQ-0026, RQ-0027, RQ-0028
Platform scope: Windows capture and owned export boundary
Confidence: high

## Statement

Windows.Graphics.Capture, Desktop Duplication, and direct export of a
Fenestra-owned target solve different source classes and expose different
metadata and lifecycle. No one path establishes universal window, monitor, or
region capture together with owned-resource export.

## Evidence

- SRC-0029 to SRC-0031 document a session and D3D11 frame-pool model for window
  or monitor capture.
- SRC-0032 and SRC-0033 document per-output Desktop Duplication with dirty, move,
  cursor, wait, timeout, and invalidation behavior.
- SRC-0036 to SRC-0039 document resource sharing and synchronization primitives
  needed by a separate direct-export path.

## Analysis

The active core matrix retains direct owned export as its own row. A future
external capture goal must retain separate rows for platform capture of an owned
window, third-party window, monitor, output duplication, and region strategies.

## Counterevidence and limitations

- The sources do not establish behavior for every minimized, occluded, protected,
  HDR, multi-adapter, or remote-session case.
- An OS-selected arbitrary region remains an open capability question.

## Architecture impact

- Run EXP-0002 only for the owned-resource export contract.
- A future external goal may define raw-frame source adapters and run EXP-0003
  without treating EXP-0002 as capture evidence.
