# SRC-0114: GStreamer media pipeline

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: maintained source code and official project documentation
Publisher: GStreamer project
Version: 1.28.6 at commit 2d3e05cbdad68e47d645f548899b432dc9fb4473
License: core and libraries are LGPL-2.1-or-later; plugin and dependency terms vary
Accessed: 2026-08-07
URLs:

- https://gitlab.freedesktop.org/gstreamer/gstreamer/-/tree/2d3e05cbdad68e47d645f548899b432dc9fb4473
- https://gstreamer.freedesktop.org/documentation/frequently-asked-questions/licensing.html
- https://gstreamer.freedesktop.org/documentation/app/appsrc.html
- https://gstreamer.freedesktop.org/documentation/app/appsink.html
- https://gstreamer.freedesktop.org/documentation/application-development/advanced/clocks.html
- https://gstreamer.freedesktop.org/documentation/plugin-development/advanced/negotiation.html
- https://gstreamer.freedesktop.org/documentation/additional/design/dmabuf.html
- https://gstreamer.freedesktop.org/documentation/va/index.html
- https://gstreamer.freedesktop.org/documentation/nvcodec/nvh264enc.html

## Relevance

GStreamer is a candidate media orchestrator for a future external capture,
conversion, encoding, clocking, queueing, packetization, and transport
integration on Windows and Linux.

## Documented facts

- Pipelines use clocks, base time, running time, timestamps, and latency queries
  to schedule media across elements.
- `appsrc` and `appsink` expose bounded queues by buffers, bytes, or time and
  provide blocking or leaky behavior for application handoff.
- Caps negotiation describes media formats. A downstream `RECONFIGURE` event can
  request upstream renegotiation, subject to each element's capabilities.
- DMA-BUF negotiation uses a memory feature plus DRM formats and modifiers. The
  documentation warns that CPU mapping can be slow or impossible.
- The official plugin set documents VA and NVIDIA hardware encoder elements.
  Their presence and supported formats depend on the installed build, plugins,
  drivers, and hardware.
- The licensing FAQ separates the LGPL framework from plugin, external codec,
  patent, and distribution considerations.

## Inferences for a future external integration

- GStreamer can be compared as an off-the-shelf orchestration backend because it
  already exposes clocks, caps, queues, and hardware plugin boundaries.
- Every element and memory edge still needs a measured copy ledger. One element
  that cannot import negotiated GPU memory can introduce a conversion or copy.
- Live caps negotiation does not prove that a selected encoder can change every
  property without drain, restart, or stale output.

## Limitations

- The source does not select GStreamer over a future external coordinator with
  direct platform and codec adapters.
- Plugin discovery, deployment, ABI compatibility, and exact license closure
  remain product and packaging work.
- Queue primitives do not define the external integration's frame-age, drop,
  recovery, or cross-layer congestion policy.
