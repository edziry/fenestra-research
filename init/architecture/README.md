# Architecture research

This directory stores architecture alternatives, subsystem contracts, diagrams,
and the final evidence-backed recommendation.

## Required views

The reference architecture must describe:

1. Product and environment context.
2. Authoring, compilation, and runtime boundaries.
3. Logical, semantic, style, layout, scene, render, and platform representations.
4. Update and frame sequence from input or state mutation to presentation.
5. Invalidation dependencies and full-rebuild fallbacks.
6. Thread affinity, snapshots, queues, synchronization, and cancellation.
7. CPU and GPU memory ownership, caching, leases, and resource retirement.
8. Focused UI backend boundaries for Windows, Wayland, native X11, and XWayland.
9. Optional adapters for notifications, capture, audio, encoding, identity,
   packaging, and other system integrations.
10. Text, IME, input, accessibility, and desktop integration paths.
11. Surface presentation, capture tee, audio, encoder, and transport adapter
    boundaries.
12. Resize, hotplug, suspend, permission revocation, source loss, and device-loss
    recovery.
13. Observability, testing seams, unsafe boundaries, and security zones.

## Alternative record

Every architecture alternative records:

- Requirements and questions addressed.
- Data ownership and lifecycle.
- Platform-specific branches.
- Reusable dependencies and replacement boundaries.
- Correctness and performance hypotheses.
- Failure modes, security implications, and operational cost.
- Experiments needed to distinguish it from competing alternatives.
- Evidence that supports or eliminates it.

## Artifact categories

- Context, requirements, and constraints.
- Architecture alternatives.
- Authoring and runtime contract.
- Tree and update model.
- Frame lifecycle and invalidation model.
- Threading, ownership, and resource lifecycle.
- Platform backend and optional adapter contracts.
- Capture extension contract.
- Failure and recovery model.
- Reference architecture and implementation sequence.

## Current artifacts

| Artifact | Status | Purpose |
| --- | --- | --- |
| [core-candidate-matrix.md](core-candidate-matrix.md) | active | Compare reusable subsystem candidates and architecture routes |
| [feasibility-spine-contract.md](feasibility-spine-contract.md) | proposed | Make the first vertical slice ownership, update, invalidation, platform, and failure assumptions falsifiable |
| [authoring-alternatives-study.md](authoring-alternatives-study.md) | proposed | Compare markup, macros, builders, update models, diagnostics, tooling, and browser-boundary cost |
| [invalidation-and-scene-alternatives.md](invalidation-and-scene-alternatives.md) | proposed | Compare invalidation, scene, damage, hit-test, scheduling, and GPU-lifetime alternatives |
