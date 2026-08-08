# SRC-0118: VA-API encoding and surface export

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: maintained source code and API documentation
Publisher: libva contributors
Version: 2.24.1 at commit 710eb465c6277ee2cac3e6948767b01eebe7e77a
License: MIT-style
Accessed: 2026-08-07
URLs:

- https://github.com/intel/libva/tree/710eb465c6277ee2cac3e6948767b01eebe7e77a
- https://intel.github.io/libva/group__api__core.html
- https://github.com/intel/libva/blob/710eb465c6277ee2cac3e6948767b01eebe7e77a/va/va_drmcommon.h
- https://github.com/intel/libva/blob/710eb465c6277ee2cac3e6948767b01eebe7e77a/COPYING

## Relevance

VA-API is a Linux hardware video adapter candidate for discovering encoder
capabilities and exchanging surfaces with DRM-based pipelines.

## Documented facts

- Applications query supported profiles, entrypoints, configuration attributes,
  and surface attributes at runtime before creating a codec context.
- The API represents video operations over driver-managed surfaces. Actual codec
  and format support comes from the selected vendor driver.
- `vaExportSurfaceHandle` can export a surface through a requested memory type
  and descriptor representation, including DRM PRIME descriptors where
  implemented.
- The export operation performs no implicit synchronization. The caller must
  finish producer work before external reads, finish external writes before VA
  reuse, and close exported file descriptors it owns.

## Inferences for a future external integration

- VA-API is a Linux platform adapter rather than a cross-platform pipeline or
  transport abstraction.
- An exportable surface is only a candidate shared-memory edge. Driver support,
  format, modifier, synchronization, and the consumer import path must be tested.

## Limitations

- Drivers may reject profiles, entrypoints, attributes, formats, export modes,
  or representations even when another system supports them.
- The API does not provide an external coordinator's queue, clock, congestion,
  permission, or software-fallback policy.
- Hardware codec availability does not establish codec distribution or patent
  authorization.
