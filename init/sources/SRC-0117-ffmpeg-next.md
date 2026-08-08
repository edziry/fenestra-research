# SRC-0117: ffmpeg-next Rust bindings

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: maintained source code and project documentation
Publisher: rust-ffmpeg contributors
Version: 9.0.0 at commit 3751e2800d5d2f0215d69031285aadebac5db8fc
License: WTFPL for the Rust crate; linked FFmpeg terms remain separate
Accessed: 2026-08-07
URLs:

- https://github.com/zmwangx/rust-ffmpeg/tree/3751e2800d5d2f0215d69031285aadebac5db8fc
- https://github.com/zmwangx/rust-ffmpeg/blob/3751e2800d5d2f0215d69031285aadebac5db8fc/README.md
- https://github.com/zmwangx/rust-ffmpeg/blob/3751e2800d5d2f0215d69031285aadebac5db8fc/Cargo.toml

## Relevance

`ffmpeg-next` is a Rust binding candidate for selected FFmpeg codec and format
operations.

## Documented facts

- Version 9.0.0 targets the FFmpeg 9 API generation and exposes both higher-level
  wrappers and the underlying FFI crate.
- The project README says that the binding is in maintenance mode and receives
  mostly maintenance work. Significant new FFmpeg API coverage may require a
  contributor pull request without a guaranteed review schedule.
- Build features include options related to static builds and GPL or nonfree
  FFmpeg configurations.
- The Rust crate uses the WTFPL. That license does not alter the licenses of the
  FFmpeg build and external libraries selected underneath it.

## Inferences for a future external integration

- The binding is suitable for a bounded experiment only after proving that all
  required hardware-frame, encoder, reconfiguration, and error paths are
  exposed or can be isolated behind a small reviewed FFI adapter.
- Maintenance status is an architecture and security-update risk if a future
  integration makes this crate its only route to new FFmpeg APIs.

## Limitations

- Publication of a matching major version does not prove complete FFmpeg API
  coverage or compatibility with every patch and configure option.
- FFI safety, thread ownership, buffer lifetime, and shutdown remain adapter
  responsibilities.
- This source does not select FFmpeg or this binding as the future integration's
  orchestrator.
