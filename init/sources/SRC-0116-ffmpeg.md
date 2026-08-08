# SRC-0116: FFmpeg libraries and hardware frame APIs

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: maintained source code and official project documentation
Publisher: FFmpeg project
Advertised stable version: 8.1.2 at commit 38b88335f99e76ed89ff3c93f877fdefce736c13
Additional release tag: n9.0 at commit d32b387f2b0a484599d4587d651891f0c63c4238
License: LGPL-2.1-or-later by default; build options can change the result
Accessed: 2026-08-07
URLs:

- https://ffmpeg.org/download.html
- https://github.com/FFmpeg/FFmpeg/tree/38b88335f99e76ed89ff3c93f877fdefce736c13
- https://github.com/FFmpeg/FFmpeg/tree/d32b387f2b0a484599d4587d651891f0c63c4238
- https://ffmpeg.org/legal.html
- https://ffmpeg.org/doxygen/8.0/hwcontext_8h.html
- https://ffmpeg.org/doxygen/7.0/structAVDRMFrameDescriptor.html
- https://ffmpeg.org/doxygen/trunk/group__lavc__decoding.html

## Relevance

FFmpeg is a cross-platform codec, format, filter, protocol, and hardware-frame
toolbox that can sit below a future external media coordinator.

## Documented facts

- The official download page advertised 8.1.2 as stable on the access date,
  while the repository already contained an `n9.0` tag. Both identities are
  recorded so a probe cannot silently mix them.
- The encode send and receive model returns `EAGAIN` when the opposite side must
  be consumed, providing local producer-consumer flow control.
- Hardware device and frame contexts represent backend-specific GPU resources.
  DRM descriptors can carry objects, layers, planes, offsets, and pitches.
- A hardware frame may require mapping or transfer when the next component
  cannot consume its memory type or format.
- FFmpeg is normally LGPL. Enabling GPL components changes the combined build to
  GPL, and enabling nonfree components creates a build that the project says is
  not redistributable under ordinary FFmpeg terms.

## Inferences for a future external integration

- FFmpeg is a strong codec, conversion, and muxing adapter candidate, but its
  low-level APIs do not replace bounded queues, A/V clock policy, session
  lifecycle, or transport congestion ownership.
- Exact configure flags, linked libraries, source offer, and binary provenance
  must be part of each distribution experiment.

## Limitations

- Backend availability and encoder behavior vary by build, driver, device,
  codec, profile, and pixel format.
- `EAGAIN` does not define a complete application backpressure or frame-drop
  policy.
- This record documents upstream terms and technical interfaces; it does not
  establish that any codec or binary is legally authorized for a product.
