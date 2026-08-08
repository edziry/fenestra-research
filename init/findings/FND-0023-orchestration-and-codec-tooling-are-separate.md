# FND-0023: Pipeline orchestration and codec tooling are separate choices

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Questions: RQ-0029, RQ-0031, RQ-0032, RQ-0050
Platform scope: cross-platform media architecture
Confidence: high

## Statement

GStreamer and FFmpeg are not interchangeable architecture decisions. GStreamer
makes clocks, negotiation, queues, and graph orchestration first-class runtime
concepts, while FFmpeg exposes lower-level codec, filter, muxing, and
hardware-frame primitives. A future external media integration should preserve
independent frame and access-unit contracts so either model can be evaluated
without coupling its public architecture to both.

## Evidence

- SRC-0114 documents GStreamer clocks, bounded application queues, caps,
  renegotiation, and plugin memory and encoder paths.
- SRC-0115 records the Rust bindings and their native runtime dependency.
- SRC-0116 documents FFmpeg send and receive flow plus hardware frame contexts.
- SRC-0117 records the maintenance scope of the current Rust FFmpeg binding.

## Analysis

A full media graph and a bounded codec adapter solve different responsibilities.
A future external integration can compare a GStreamer lane with direct native
and FFmpeg-backed lanes only if its raw frame, audio frame, encoded access unit,
clock, and cancellation contracts do not expose one candidate's internal types.

## Counterevidence and limitations

- GStreamer also provides codec, muxing, and transport plugins.
- FFmpeg also provides filters, protocols, timestamps, and graph facilities.
- These overlaps do not establish equivalent orchestration, deployment, or
  lifecycle behavior, and no Fenestra comparison has been measured.

## Architecture impact

- A future goal should keep pipeline orchestration and codec selection as
  separate EXP-0004 axes.
- That integration should preserve replaceable capture, encoder, and transport
  adapters.
- Do not select or reject either candidate from documentary feature counts.
