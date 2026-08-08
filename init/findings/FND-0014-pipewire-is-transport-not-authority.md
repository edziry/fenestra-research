# FND-0014: PipeWire transport does not define capture authority

Status: complete
Questions: RQ-0027, RQ-0031, RQ-0032, RQ-0034, RQ-0035, RQ-0046, RQ-0049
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

With real-time processing enabled, the documented callback restrictions imply a
small, bounded, nonblocking handoff to downstream work. Replacing obsolete video
frames, propagating discontinuities, and requesting encoder keyframes are
proposed policies for EXP-0004, not findings about optimal queue depth.

## Counterevidence and limitations

- Exact visible nodes and audio monitor sources depend on permissions, desktop
  policy, and WirePlumber configuration.
- DMA-BUF transport does not imply cheap CPU mapping or encoder acceptance.
- Queue depth, frame-drop policy, and A/V drift bounds remain unmeasured.

## Architecture impact

- Separate capture authorization, graph policy, transport, and codec adapters.
- Keep callbacks free of unbounded work and expose buffer ownership explicitly.
- Correlate media graph timestamps and clocks rather than UI-thread arrival time.
