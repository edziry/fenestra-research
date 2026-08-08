# FND-0029: Software fallback is a codec and distribution policy

Status: complete
Questions: RQ-0029, RQ-0037, RQ-0038, RQ-0039, RQ-0050
Platform scope: cross-platform codec fallback
Confidence: medium

## Statement

A software fallback cannot be specified as a generic encoder switch. libvpx,
OpenH264, and FFmpeg builds differ in codec coverage, latency and CPU cost,
license terms, patent treatment, and permitted distribution channels. Fenestra
must ratify an exact codec, version, build configuration, binary source, and
legal review for every fallback claim.

## Evidence

- SRC-0116 records how FFmpeg build options change license and redistribution
  properties; SRC-0117 records Rust binding maintenance and build features.
- SRC-0121 records libvpx's VP8 and VP9 scope, software license, and separate
  patent grant.
- SRC-0122 records OpenH264's BSD source and the distinction between Cisco's
  binary arrangement and independently built or distributed binaries.
- SRC-0120 separately records that the NVENC SDK does not grant required codec
  patent rights.

## Analysis

Fallback is observable product behavior under missing hardware, device loss,
session exhaustion, or unsupported input. It must remain within CPU, latency,
quality, receiver, security-update, packaging, and distribution gates rather
than existing only as a compile-time codec option.

## Counterevidence and limitations

- Product counsel and distribution review have not been performed.
- Patent scope and obligations can vary by codec, use, jurisdiction, binary
  source, and distribution arrangement.
- No software encoder has met Fenestra's unratified performance budgets.

## Architecture impact

- Define fallback per codec and negotiated receiver capability.
- Test the exact shipped or obtained binary, configuration, notices, update
  route, and failure behavior.
- Do not label any codec legally cleared from these research records.
