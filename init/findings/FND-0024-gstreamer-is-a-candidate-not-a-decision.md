# FND-0024: GStreamer is a pipeline candidate, not a decision

Status: complete
Questions: RQ-0027, RQ-0028, RQ-0029, RQ-0031, RQ-0032, RQ-0037,
RQ-0038, RQ-0039, RQ-0050
Platform scope: Windows and Linux media pipeline
Confidence: medium

## Statement

GStreamer's documented clocks, caps, bounded application queues,
renegotiation, DMA-BUF negotiation, hardware plugins, and Rust bindings make it
the strongest recorded full-pipeline candidate. Native runtime and plugin
deployment, element-specific live reconfiguration, license composition,
latency, and end-to-end memory sharing remain unproved, so EXP-0004 must compare
it rather than treating it as selected.

## Evidence

- SRC-0114 documents the pipeline, queue, clock, negotiation, memory, hardware
  plugin, and licensing boundaries.
- SRC-0115 documents the Rust binding version, native dependency, and feature
  relationship.

## Analysis

Existing orchestration primitives can reduce implementation scope, particularly
for A/V timing and graph transitions. Their value depends on whether a pinned
runtime and plugin set can meet Fenestra's deployment, queue, latency, recovery,
and sharing gates on the complete support matrix.

## Counterevidence and limitations

- The recorded APIs do not prove a zero-CPU-copy encoder path.
- Caps renegotiation does not prove that every encoder can reconfigure without
  drain, recreation, or stale output.
- Plugin packages and external dependencies differ across distributions and
  Windows deployment models.

## Architecture impact

- Add a pinned GStreamer and gstreamer-rs lane to EXP-0004.
- Compare it with direct Media Foundation, VA-API, vendor, and codec adapters.
- Require plugin, feature, native dependency, and license inventories with every
  result.
