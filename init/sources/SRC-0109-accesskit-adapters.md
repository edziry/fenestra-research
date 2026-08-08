# SRC-0109: AccessKit Windows, Unix, and winit adapters

Status: complete
Source tier: maintained source code and project documentation
Publisher: AccessKit contributors
Version: accesskit_windows 0.34.0, accesskit_unix 0.22.1, accesskit_winit 0.33.2
Snapshot: commit c88605b96d04431f9c3c792464a0f2f253480e94
MSRV: Rust 1.85
License: Windows and Unix MIT OR Apache-2.0; winit Apache-2.0
Accessed: 2026-08-07
URLs:

- https://github.com/AccessKit/accesskit/blob/c88605b96d04431f9c3c792464a0f2f253480e94/platforms/windows/README.md
- https://github.com/AccessKit/accesskit/blob/c88605b96d04431f9c3c792464a0f2f253480e94/platforms/windows/Cargo.toml
- https://github.com/AccessKit/accesskit/blob/c88605b96d04431f9c3c792464a0f2f253480e94/platforms/unix/README.md
- https://github.com/AccessKit/accesskit/blob/c88605b96d04431f9c3c792464a0f2f253480e94/platforms/unix/Cargo.toml
- https://github.com/AccessKit/accesskit/blob/c88605b96d04431f9c3c792464a0f2f253480e94/platforms/winit/README.md
- https://github.com/AccessKit/accesskit/blob/c88605b96d04431f9c3c792464a0f2f253480e94/platforms/winit/Cargo.toml

## Relevance

These adapters are candidates for translating Fenestra semantic updates and
actions to Windows UI Automation and Linux AT-SPI.

## Documented facts

- `accesskit_windows` exposes an adapter for Windows UI Automation.
- `accesskit_unix` exposes an adapter for AT-SPI. Its blocking API starts async
  work and supports an async-io or Tokio runtime integration.
- `accesskit_winit` wraps supported platform adapters for winit windows and is a
  no-op on unsupported targets.
- At the inspected snapshot the published adapter versions are 0.34.0, 0.22.1,
  and 0.33.2 respectively, with Rust 1.85 as the workspace MSRV.
- The Windows and Unix manifests use MIT or Apache-2.0. The winit adapter
  manifest declares Apache-2.0 only.

## Inferences for Fenestra

- Direct platform adapters may preserve clearer backend ownership than the winit
  wrapper if Fenestra needs focused Win32, Wayland, and X11 integration.
- The Unix runtime choice must be reconciled with event-loop ownership and the
  committed-generation scheduler.
- EXP-0005 should compare direct and winit adapter paths for focus, actions,
  text, teardown, and assistive-technology behavior.

## Limitations

- Adapter presence does not prove parity between UI Automation and AT-SPI.
- The sources do not establish Fenestra widget semantics or native IME behavior.
- The winit wrapper's supported-window assumptions may not cover every custom
  surface or event-loop route under study.
