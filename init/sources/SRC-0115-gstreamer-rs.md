# SRC-0115: GStreamer Rust bindings

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: maintained source code and project documentation
Publisher: GStreamer project contributors
Version: 0.25.3 at commit 4e20c0caa0100421080f081065e51f9341ba4693
License: MIT OR Apache-2.0; linked GStreamer libraries have separate terms
Accessed: 2026-08-07
URLs:

- https://gitlab.freedesktop.org/gstreamer/gstreamer-rs/-/tree/4e20c0caa0100421080f081065e51f9341ba4693
- https://gitlab.freedesktop.org/gstreamer/gstreamer-rs/-/blob/4e20c0caa0100421080f081065e51f9341ba4693/README.md
- https://gitlab.freedesktop.org/gstreamer/gstreamer-rs/-/blob/4e20c0caa0100421080f081065e51f9341ba4693/gstreamer/Cargo.toml
- https://gitlab.freedesktop.org/gstreamer/gstreamer-rs/-/tree/4e20c0caa0100421080f081065e51f9341ba4693/gstreamer-app

## Relevance

These crates are the maintained Rust access path to GStreamer and its
application-facing source and sink elements.

## Documented facts

- The workspace provides Rust bindings for the GStreamer framework and plugin
  libraries, including `gstreamer-app` wrappers for application handoff.
- The bindings depend on native GStreamer libraries and do not bundle the media
  runtime or its installed plugin set.
- Cargo features expose API additions from named GStreamer versions, so the
  selected feature floor and native runtime version must remain coherent.
- The Rust crates use MIT or Apache-2.0 terms. Those terms do not replace the
  license obligations of linked GStreamer libraries, plugins, or codecs.

## Inferences for a future external integration

- The bindings permit a Rust adapter without making GStreamer types the future
  integration's raw-frame or encoded-access-unit contract.
- A probe must pin crate versions, native runtime, plugin paths, features, and
  distribution artifacts together.

## Limitations

- Rust type safety does not remove callback-thread, buffer-lifetime, shutdown,
  plugin, or foreign-library failure concerns.
- The bindings do not prove that required hardware memory types and encoders are
  available on a target installation.
- The source does not determine queue policy, transport ownership, or codec
  distribution policy for a future external integration.
