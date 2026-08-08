# FND-0014: PipeWire transport does not define capture authority

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Questions: RQ-0031, RQ-0032, RQ-0046, RQ-0049
Platform scope: Linux video and audio media graph
Confidence: high

## Statement

PipeWire defines stream negotiation, buffers, metadata, graph timing, and
transport. It does not by itself grant desktop capture, choose system-audio
sources, or define application permission policy; portals and the session
manager control those concerns.

## Evidence

- SRC-0060 opens a restricted PipeWire remote only after ScreenCast session and
  source selection.
- SRC-0067 and SRC-0068 document stream state, negotiation, process callbacks,
  buffer dequeue and queue, and graph timing.
- SRC-0069 to SRC-0072 document memory and metadata variants.
- SRC-0073 to SRC-0077 document access, object identity, session-manager policy,
  linking, and monitor-port exposure.

## Analysis

For a future external integration with real-time processing enabled, the
documented callback restrictions imply a small, bounded, nonblocking handoff to
downstream work. Replacing obsolete video frames, propagating discontinuities,
and requesting encoder keyframes are retained EXP-0004 proposals, not findings
about optimal queue depth.

## Counterevidence and limitations

- Exact visible nodes and audio monitor sources depend on permissions, desktop
  policy, and WirePlumber configuration.
- DMA-BUF transport does not imply cheap CPU mapping or encoder acceptance.
- Queue depth, frame-drop policy, and A/V drift bounds remain unmeasured.

## Architecture impact

- A future external media architecture must separate capture authorization,
  graph policy, transport, and codec adapters.
- That integration must keep callbacks free of unbounded work, expose buffer
  ownership, and correlate graph timestamps rather than UI-thread arrival time.
