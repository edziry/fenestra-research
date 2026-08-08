# SRC-0122: OpenH264 software codec

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: maintained source code and official project documentation
Publisher: Cisco and OpenH264 contributors
Version: 2.6.0 at commit 652bdb7719f30b52b08e506645a7322ff1b2cc6f
License: BSD-2-Clause source; binary and patent conditions require separate review
Accessed: 2026-08-07
URLs:

- https://github.com/cisco/openh264/tree/652bdb7719f30b52b08e506645a7322ff1b2cc6f
- https://github.com/cisco/openh264/blob/652bdb7719f30b52b08e506645a7322ff1b2cc6f/README.md
- https://github.com/cisco/openh264/blob/652bdb7719f30b52b08e506645a7322ff1b2cc6f/LICENSE
- https://www.openh264.org/faq.html

## Relevance

OpenH264 is a CPU H.264 fallback candidate for a future external real-time
communication and screen-content integration.

## Documented facts

- The project implements H.264 encoding and decoding and documents real-time,
  screen-content, bitrate, frame-rate, and resolution controls.
- Encoder rate control can exceed the target under some configurations; the
  project documents frame skipping as one relevant control.
- The source is BSD-2-Clause.
- The project's FAQ distinguishes Cisco-distributed binary modules from binaries
  built or distributed by others. It says parties that build or distribute the
  source themselves are responsible for applicable patent-license obligations.

## Inferences for a future external integration

- OpenH264 can be tested as a technical H.264 fallback only in the exact binary
  acquisition and redistribution model proposed for the product.
- Dynamic settings still require measurement for output ordering, keyframes,
  latency, frame skipping, quality, and receiver interoperability.

## Limitations

- Cisco's published binary arrangement cannot be generalized to a modified,
  self-built, statically linked, mirrored, or independently distributed binary.
- CPU cost and supported H.264 profiles may not meet every product workload.
- This source records upstream statements and does not provide legal advice or
  assert patent clearance.
