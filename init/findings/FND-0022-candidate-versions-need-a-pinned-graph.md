# FND-0022: Candidate versions need a pinned integration graph

Status: complete
Questions: RQ-0037, RQ-0038
Platform scope: cross-platform dependencies and verification
Confidence: medium

## Statement

The recorded candidate snapshots have different release stages, MSRVs, license
expressions, and dependency generations. A reproducible integration graph must
pin package versions, VCS commits, features, toolchain, and license evidence
before compatibility or maintenance conclusions are made.

## Evidence

- SRC-0106 to SRC-0109 record Rust 1.85 through 1.89 across Parley, cosmic-text,
  AccessKit core, and AccessKit adapters.
- SRC-0110 records Dioxus Core stable and alpha lines with different MSRVs and a
  package-license documentation inconsistency.
- SRC-0111 records a Blitz beta package without a matching repository tag.
- SRC-0112 and SRC-0113 record Xilem and Masonry at nominal version 0.4.0 with
  Rust 1.88 in the release and Rust 1.92 on the inspected main snapshot.

## Analysis

These facts show version skew and moving inputs, not proven dependency conflicts.
Cargo may resolve multiple generations, or an experiment may pin a coherent
subset. The cost in binary size, duplicate caches, type adapters, maintenance,
and security updates remains unmeasured.

## Counterevidence and limitations

- A resolved Cargo graph has not been generated for any candidate architecture.
- Some dependency versions may converge before implementation begins.
- MSRV and license metadata alone do not establish technical incompatibility.

## Architecture impact

- Produce one lockfile, feature inventory, `cargo tree`, duplicate report,
  license report, and MSRV record per candidate probe.
- Pin moving main-branch sources by commit and keep stable and prerelease lanes
  separate.
- Treat version coherence as experiment evidence, not as a reason to select or
  reject Parley, AccessKit, Dioxus Core, Blitz, Xilem, or Masonry in advance.
