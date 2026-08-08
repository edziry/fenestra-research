# Provisional support policy

Status: proposed
Workstream: WS-00
Questions: RQ-0002, RQ-0022 to RQ-0025, RQ-0044 to RQ-0048

This policy defines how support claims will be made. It intentionally does not
choose exact minimum versions until primary-source and experiment evidence is
recorded.

## Product support versus research coverage

- `Research coverage` means an environment is investigated or measured.
- `Product support` means a named capability has an owner, CI coverage, runtime
  detection, fallback, documentation, and release policy for that environment.

Research coverage is broader than the first product support tier. Testing a
combination does not automatically promise it.

## Backend candidates

### Windows

Research as separate dimensions:

- Exact Windows edition and build.
- Packaged and unpackaged application identity.
- Unelevated and elevated process integrity.
- Local interactive, remote, locked, and secure-desktop session behavior where
  relevant.
- DWM, graphics driver model, GPU vendor, driver, and adapter topology.
- Opaque, transparent, topmost, tool, popup, non-activating, and input-region
  window behavior.

The initial product tier should prefer currently serviced environments, but the
minimum cannot be selected until API availability and user requirements are
compared.

### Wayland

Research as separate dimensions:

- Core and versioned protocols.
- Compositor and desktop environment.
- Portal implementation and version.
- PipeWire and session-manager versions.
- Native host and sandboxed packaging.
- Optional compositor protocols for layers, capture, input, scaling, and
  synchronization.

A compositor-specific capability is never labeled portable.

### Native X11

Research native X11 with named server, window manager, compositor, extensions,
input stack, and desktop environment. Its global observation and input behavior
must be evaluated against the product security model rather than treated only as
additional capability.

### XWayland

Record XWayland separately from native X11 for:

- Scaling and coordinate spaces.
- Input and text integration.
- Window-manager interaction.
- Composition and presentation.
- Capture and global observation.
- Security and permission behavior.

Native X11 results are not inherited by XWayland.

## Capability support record

Every matrix row includes:

- Capability and scenario IDs.
- Commitment, availability, and observed-result axes.
- Exact environment and versions.
- `documented`, `measured`, or `inferred` evidence state.
- Confidence and last validation date.
- Runtime detection.
- Permission, consent, identity, and sandbox requirements.
- Thread, apartment, event-loop, and callback constraints.
- Fallback and user-visible degradation.
- Direct source, finding, experiment, and decision links.
- Test owner and CI environment.

Unknown behavior remains `unknown`.

## Initial investigation matrix

Exact rows remain pending source research, but the investigation must include:

| Family | Required distinctions |
| --- | --- |
| Windows | Current serviced builds, packaged/unpackaged, local/remote, integrity, integrated/discrete/hybrid GPU |
| Wayland | Representative GNOME, KDE, and wlroots environments with named portal and PipeWire stacks |
| Native X11 | Named X server, window manager, compositor, desktop, and required extensions |
| XWayland | Named Wayland compositor and XWayland version, recorded separately from native X11 |
| Hardware | Intel, AMD, and NVIDIA candidates; integrated, discrete, hybrid, same-adapter, and cross-adapter paths where claimed |
| Display | Single and multiple monitors, integer and fractional scale, mixed refresh, orientation, SDR, and HDR where claimed |
| Packaging | Native host and sandboxed Linux application; Windows identity modes needed by selected capabilities |

This matrix is a research requirement, not a promise to support every row.

## Support tiers

### Tier A: Core UI support

Must pass the ratified conventional UI, text, accessibility, presentation,
recovery, and authoring scenarios. A release cannot claim the backend without
continuous verification.

### Tier B: Optional first-party adapters

Capabilities such as notifications, overlays, capture, audio, and encoding may
have narrower environment matrices. They must expose runtime discovery and
cannot silently degrade a security or privacy guarantee.

### Tier C: Experimental integrations

Useful protocol, compositor, driver, or packaging paths may ship without a stable
guarantee only when clearly labeled and isolated from the Tier A contract.

### Unsupported

An unsupported result is explicit and versioned. It is not inferred from missing
tests, and it must not be hidden behind a no-op that appears successful.

## Fallback policy

A fallback is acceptable only when it:

- Preserves correctness, permission, privacy, and lifecycle semantics.
- Is discoverable before or at the capability request.
- Has a bounded performance and memory cost.
- Reports user-visible degradation where relevant.
- Has its own tests and support record.

Examples to investigate include software rendering, CPU or shared-memory frame
transfer, flattened alpha, portal-mediated selection, and capability absence.
These are candidates, not approved fallbacks.

## Version and evidence lifecycle

- Record source access date and platform or dependency version.
- Revalidate a capability when its API, compositor, portal, driver, package,
  dependency, or minimum support policy changes.
- Preserve negative results and superseded decisions.
- Remove a product support claim when its CI owner or reproducible environment no
  longer exists.

## Open policy decisions

- Minimum supported Windows build and packaging modes.
- Whether Wayland and native X11 are both Tier A at first release.
- Whether XWayland is a product tier or only a tested compatibility environment.
- Required Linux desktops, compositors, portals, and sandbox model.
- Software-rendering requirement.
- Minimum accessibility widget and pattern matrix.
- Required GPU vendors and hybrid configurations.
- Which optional adapters are first-party release commitments.
