# SRC-0121: libvpx VP8 and VP9 software codecs

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: maintained source code and project documentation
Publisher: WebM project contributors
Version: 1.16.0 at commit 1024874c5919305883187e2953de8fcb4c3d7fa6
License: BSD-3-Clause-style license plus a separate patent grant
Accessed: 2026-08-07
URLs:

- https://chromium.googlesource.com/webm/libvpx/+/1024874c5919305883187e2953de8fcb4c3d7fa6/
- https://chromium.googlesource.com/webm/libvpx/+/1024874c5919305883187e2953de8fcb4c3d7fa6/README
- https://chromium.googlesource.com/webm/libvpx/+/1024874c5919305883187e2953de8fcb4c3d7fa6/LICENSE
- https://chromium.googlesource.com/webm/libvpx/+/1024874c5919305883187e2953de8fcb4c3d7fa6/PATENTS
- https://chromium.googlesource.com/webm/libvpx/+/1024874c5919305883187e2953de8fcb4c3d7fa6/vpx/vpx_encoder.h

## Relevance

libvpx is a portable CPU fallback candidate for VP8 and VP9 encoding and
decoding when a future external integration's hardware route is absent or fails.

## Documented facts

- The project supplies VP8 and VP9 encoder and decoder implementations for
  platforms including Windows and Linux.
- The encoder API exposes configuration updates, deadlines, keyframe controls,
  timestamps, durations, and encoded packet output.
- Real-time deadline and rate-control options exist, but their cost and quality
  depend on codec, resolution, frame rate, CPU, and configuration.
- The repository includes a permissive software license and a separate patent
  grant with its own scope and termination language.

## Inferences for a future external integration

- libvpx can provide one bounded software-fallback lane, not a universal fallback
  for every negotiated codec or receiver.
- A future external coordinator must translate its timestamps, keyframe
  requests, frame-age policy, and bitrate targets explicitly into the encoder
  API.

## Limitations

- Software real-time performance and thermal cost remain unmeasured on the
  proposed minimum hardware.
- VP8 or VP9 interoperability does not satisfy a product requirement that
  mandates another codec.
- License and patent files require distribution review; this record does not
  assert that a codec is legally authorized in any jurisdiction or product.
