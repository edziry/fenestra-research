# Source index

This directory stores one source record per external source. A grouped platform
catalog may hold multiple independently identified rows when they share
publisher and snapshot metadata. A source record does not establish a conclusion
by itself; findings cite the exact claims it supports.

## Source tiers

Prefer sources in this order:

1. Official specification or platform documentation.
2. Maintained source code, API schema, or project documentation.
3. Peer-reviewed paper or first-party engineering material.
4. Reproducible local measurement.
5. Secondary analysis used only to discover stronger evidence.

## Index

| ID | Title | Tier | Version or date | Accessed | Status |
| --- | --- | --- | --- | --- | --- |
| SRC-0001 | winit repository and README | Maintained project source | commit 4e6525b4 | 2026-08-07 | complete |
| SRC-0002 | wgpu repository and README | Maintained project source | commit 41bac0df | 2026-08-07 | complete |
| SRC-0003 | Vello repository and README | Maintained project source | commit 7073a85d | 2026-08-07 | complete |
| SRC-0004 | Taffy repository and README | Maintained project source | commit 9d9dcff2 | 2026-08-07 | complete |
| SRC-0005 to SRC-0044 | Microsoft Windows official documentation catalog | Official platform documentation | live pages; revision capture pending for decisions | 2026-08-07 | active |
| SRC-0045 to SRC-0104 | Linux desktop official specifications and project documentation catalog | Official specifications and maintained project documentation | project snapshots and runtime-negotiated protocols | 2026-08-07 | complete |
| SRC-0105 | Windows client servicing baseline | Official platform lifecycle and release documentation | current release-health and lifecycle pages | 2026-08-07 | complete |
| SRC-0106 | Parley text layout and editing | Maintained project source | 0.11.0 at commit 033e0b00 | 2026-08-07 | complete |
| SRC-0107 | cosmic-text layout, editing, and rasterization | Maintained project source | 0.19.0 at commit c24886c2 | 2026-08-07 | complete |
| SRC-0108 | AccessKit core schema | Maintained project source | 0.24.1 at commit a55d3e1a | 2026-08-07 | complete |
| SRC-0109 | AccessKit Windows, Unix, and winit adapters | Maintained project source | adapters at commit c88605b9 | 2026-08-07 | complete |
| SRC-0110 | Dioxus Core virtual DOM and component runtime | Maintained project source | 0.7.10 stable and 0.8.0-alpha.1 | 2026-08-07 | complete |
| SRC-0111 | Blitz HTML and CSS renderer | Maintained project source | 0.3.0-beta.1 package VCS snapshot | 2026-08-07 | complete |
| SRC-0112 | Xilem and Masonry 0.4 release | Maintained project source | 0.4.0 at commit 001282df | 2026-08-07 | complete |
| SRC-0113 | Xilem and Masonry main-branch architecture | Maintained project source | commit 7819435e | 2026-08-07 | complete |
| SRC-0114 | GStreamer media pipeline | Maintained source and official documentation | 1.28.6 at commit 2d3e05cb | 2026-08-07 | complete |
| SRC-0115 | GStreamer Rust bindings | Maintained project source | 0.25.3 at commit 4e20c0ca | 2026-08-07 | complete |
| SRC-0116 | FFmpeg libraries and hardware frame APIs | Maintained source and official documentation | 8.1.2 advertised stable; n9.0 also tagged | 2026-08-07 | complete |
| SRC-0117 | ffmpeg-next Rust bindings | Maintained project source | 9.0.0 at commit 3751e280 | 2026-08-07 | complete |
| SRC-0118 | VA-API encoding and surface export | Maintained source and API documentation | 2.24.1 at commit 710eb465 | 2026-08-07 | complete |
| SRC-0119 | Vulkan Video encoding interfaces | Official specification | Vulkan 1.4.359 at commit 7227da10 | 2026-08-07 | complete |
| SRC-0120 | NVIDIA Video Codec SDK and NVENC | Official vendor documentation and samples | SDK 13.1; samples commit aa3544dc | 2026-08-07 | complete |
| SRC-0121 | libvpx VP8 and VP9 software codecs | Maintained project source | 1.16.0 at commit 1024874c | 2026-08-07 | complete |
| SRC-0122 | OpenH264 software codec | Maintained source and official documentation | 2.6.0 at commit 652bdb77 | 2026-08-07 | complete |
| SRC-0123 | str0m sans-I/O WebRTC stack | Maintained project source | 0.21.0 at commit 8e710426 | 2026-08-07 | complete |
| SRC-0124 | webrtc-rs WebRTC stack | Maintained project source | 0.20.0 at commit 97081d75 | 2026-08-07 | complete |
| SRC-0125 | WebRTC transport and security requirements | Official Internet standards | RFC 8825, 8827, 8834, and 8836 | 2026-08-07 | complete |
| SRC-0126 | Qt Quick scene graph invalidation and rendering | Maintained project documentation and source | Qt 6.11.1 and 6.8.8; commit 0d889348 | 2026-08-07 | complete |
| SRC-0127 | Flutter framework rendering pipeline | Maintained project source | commit 4ff86d44 | 2026-08-07 | complete |
| SRC-0128 | Flutter engine damage and raster-cache model | Maintained project source | commit ae5c3603 | 2026-08-07 | complete |
| SRC-0129 | WebRender incremental scene and hit testing | Maintained project source | 0.62.0 at commit e1c924eb | 2026-08-07 | complete |
| SRC-0130 | Skia pictures, bounding hierarchy, and resource cache | Maintained project source | commit 70eb7b04 | 2026-08-07 | complete |
| SRC-0131 | Salsa incremental computation | Maintained project source and documentation | 0.28.2 at commit 3c5786ab | 2026-08-07 | complete |
| SRC-0132 | Original R-tree paper | Original research paper and institutional archive | UCB report 1983 and ACM SIGMOD paper 1984 | 2026-08-07 | complete |
| SRC-0133 | Qt Quick control styles and customization | Maintained project documentation | Qt 6.11.1 | 2026-08-07 | complete |
| SRC-0134 | Fluent 2 design tokens and control guidance | Official versioned design-system source and documentation | React Components 9.74.5 at commit ed4755cc | 2026-08-07 | complete |
| SRC-0135 | Slint compiled language and reactive runtime | Maintained project documentation and source | 1.17.1 at commit cf62c975 | 2026-08-07 | complete |
| SRC-0136 | GNOME design principles and adaptiveness | Official platform design documentation | HIG snapshot at commit 97028eac | 2026-08-07 | complete |

## Record template

```markdown
# SRC-0000: Title

Status: proposed
Source tier: official documentation
Publisher: Organization or project
Version or publication date: YYYY-MM-DD or version
Accessed: YYYY-MM-DD
URL: Stable URL

## Relevance

Why this source is relevant.

## Claims supported

- Exact claim and relevant section.

## Limitations

- Platform, version, ambiguity, or missing behavior.
```

Quotes must be short and necessary. Prefer a precise paraphrase plus a section
link. Record archived or versioned URLs when documentation can change.
