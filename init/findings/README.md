# Finding index

Findings turn sources and experiments into bounded statements. Separate what is
documented from what was observed and from what is inferred.

`Status: complete` means the documentary finding is complete; it does not make
the associated product work active. Capture, audio, codec, encoding, and
transport findings retained under ADR-0001 carry an explicit scope disposition
and remain external ecosystem evidence.

## Index

| ID | Question | Finding | Platform scope | Confidence | Status |
| --- | --- | --- | --- | --- | --- |
| FND-0001 | RQ-0014, RQ-0018, RQ-0019, RQ-0037 | The first recorded candidates occupy separate window, GPU, raster, and layout layers rather than one complete UI stack | Cross-platform architecture | high | complete |
| FND-0002 | RQ-0018, RQ-0019, RQ-0020 | Vello documents alpha-stage gaps that require experiments and a fallback comparison before selection | GPU renderer | high | complete |
| FND-0003 | RQ-0007, RQ-0008, RQ-0009 | Taffy can be evaluated as a layout engine but does not resolve the Fenestra style-system decision | Cross-platform layout | high | complete |
| FND-0004 | RQ-0022, RQ-0025 | Windows transparency, input pass-through, activation, ordering, and capture affinity are orthogonal capabilities | Windows | high | complete |
| FND-0005 | RQ-0026, RQ-0027, RQ-0028 | Windows native capture requires source-specific WGC or Desktop Duplication, while owned direct export is a separate path | Windows capture and owned export boundary | high | complete |
| FND-0006 | RQ-0011, RQ-0012, RQ-0043 | The recorded Windows custom-text route combines distinct TSF and UI Automation responsibilities | Windows text and accessibility | medium | complete |
| FND-0007 | RQ-0019, RQ-0027, RQ-0028, RQ-0029 | D3D11 is a documented Windows export-interoperability candidate, not a renderer decision | Windows GPU interop | medium | complete |
| FND-0008 | RQ-0024, RQ-0025, RQ-0044, RQ-0047 | Native Wayland, native X11, and XWayland require separate backend and environment records | Linux display backends | high | complete |
| FND-0009 | RQ-0023, RQ-0024, RQ-0025 | Wayland alpha, input region, keyboard policy, placement, and desktop layer are separately negotiated | Native Wayland surfaces | high | complete |
| FND-0010 | RQ-0026, RQ-0027, RQ-0034 | Wayland desktop capture is portal-mediated and distinct from owned-surface export and audio | Native Wayland capture | high | complete |
| FND-0011 | RQ-0019, RQ-0027, RQ-0028, RQ-0030, RQ-0035 | Linux GPU sharing enables candidate fast paths but zero-copy remains an observed per-edge claim | Linux GPU interop | high | complete |
| FND-0012 | RQ-0024, RQ-0026, RQ-0034, RQ-0044, RQ-0047 | Native X11 and XWayland expose different capture and security boundaries | Native X11 and XWayland | high | complete |
| FND-0013 | RQ-0011, RQ-0012, RQ-0043, RQ-0048 | Linux editable controls need backend-specific IME and a separate AT-SPI provider | Linux text and accessibility | high | complete |
| FND-0014 | RQ-0031, RQ-0032, RQ-0046, RQ-0049 | PipeWire provides media transport while portals and session managers govern authority and policy | Linux media graph | high | complete |
| FND-0015 | RQ-0045 | Linux notification behavior depends on portal or server capabilities and environment | Linux notifications | high | complete |
| FND-0016 | RQ-0002 | Windows API availability floor and serviced product baseline must remain separate | Windows client | medium | complete |
| FND-0017 | RQ-0010, RQ-0011, RQ-0012, RQ-0037, RQ-0043 | Text layout, editing, semantic projection, and native accessibility adapters remain complementary responsibilities | Cross-platform architecture | high | complete |
| FND-0018 | RQ-0010, RQ-0011, RQ-0037, RQ-0043 | Parley and cosmic-text require the same corpus and measurements before either can be selected | Cross-platform architecture | high | complete |
| FND-0019 | RQ-0004, RQ-0005, RQ-0006, RQ-0014, RQ-0037, RQ-0042 | Dioxus Core is a bounded candidate for components and reconciliation above Fenestra-owned state | Cross-platform authoring and runtime | high | complete |
| FND-0020 | RQ-0003, RQ-0007, RQ-0008, RQ-0009, RQ-0037 | Blitz is a Rust-native HTML and CSS viability control, not a production baseline | Cross-platform architecture | high | complete |
| FND-0021 | RQ-0004, RQ-0005, RQ-0006, RQ-0014, RQ-0015, RQ-0016, RQ-0037, RQ-0042 | Xilem and Masonry separate typed view diff from retained runtime passes | Cross-platform architecture | high | complete |
| FND-0022 | RQ-0037, RQ-0038 | Candidate versions need pinned dependency, feature, toolchain, and license graphs | Cross-platform dependencies and verification | medium | complete |
| FND-0023 | RQ-0029, RQ-0031, RQ-0032, RQ-0050 | Pipeline orchestration and codec tooling are separate choices | Cross-platform media architecture | high | complete |
| FND-0024 | RQ-0029, RQ-0031, RQ-0032, RQ-0050 | GStreamer is a pipeline candidate, not a decision | Windows and Linux media pipeline | medium | complete |
| FND-0025 | RQ-0019, RQ-0027, RQ-0028, RQ-0029, RQ-0035, RQ-0037 | Media sharing is conditional at every edge | Windows and Linux GPU media interop | high | complete |
| FND-0026 | RQ-0029, RQ-0050 | Encoding is runtime and distribution specific | Windows and Linux encoding | high | complete |
| FND-0027 | RQ-0032, RQ-0033, RQ-0050 | WebRTC transport and product authority stay separate | WebRTC transport and application security boundary | high | complete |
| FND-0028 | RQ-0032, RQ-0050 | Rust WebRTC candidates need a control-loop comparison | Cross-platform Rust WebRTC adapters | medium | complete |
| FND-0029 | RQ-0029, RQ-0050 | Software fallback is a codec and distribution policy | Cross-platform codec fallback | medium | complete |
| FND-0030 | RQ-0009, RQ-0015, RQ-0016, RQ-0017, RQ-0035, RQ-0037 | Typed invalidation and coalescing are credible candidates | Cross-platform UI pipeline | high | complete |
| FND-0031 | RQ-0015, RQ-0017, RQ-0018, RQ-0020, RQ-0021 | Correct incremental damage needs history and a full fallback | Cross-platform scene and renderer | high | complete |
| FND-0032 | RQ-0014, RQ-0015, RQ-0018, RQ-0020 | Retained UI plus immutable display lists is a candidate | Cross-platform scene architecture | medium | complete |
| FND-0033 | RQ-0013, RQ-0014, RQ-0015, RQ-0017 | Hit-test indexing must beat a correct traversal baseline | Cross-platform input and scene | high | complete |
| FND-0034 | RQ-0019, RQ-0021, RQ-0035, RQ-0036 | GPU retirement depends on observed completion | GPU resource lifecycle | high | complete |
| FND-0035 | RQ-0017, RQ-0018, RQ-0036, RQ-0038 | Engine heuristics are evidence to measure, not constants to copy | Cross-platform performance policy | high | complete |
| FND-0036 | RQ-0041, RQ-0054 | Native-looking and customizable controls are separate strategies | Cross-platform control design | high | complete |
| FND-0037 | RQ-0004 to RQ-0007, RQ-0037, RQ-0042 | Compiled dual authoring and reactive bindings are credible controls | Cross-platform Rust authoring and runtime | high | complete |

## Record template

```markdown
# FND-0000: Finding title

Status: proposed
Questions: RQ-0000
Platform scope: Explicit environments
Confidence: low, medium, or high

## Statement

One bounded finding.

## Evidence

- SRC-0000: documented fact.
- EXP-0000: observed result.

## Analysis

Explain the inference without hiding uncertainty.

## Counterevidence and limitations

- Known conflict, missing environment, or unsupported generalization.

## Architecture impact

- Constraint, option eliminated, or follow-up question.
```

A finding may say only `observed on tested systems`. Product support requires a
separate decision backed by the required platform matrix.
