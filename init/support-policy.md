# Provisional support policy

Status: active
Ratification: backend families complete under ADR-0001; exact rows remain open
Workstream: WS-00
Questions: RQ-0002, RQ-0022 to RQ-0025, RQ-0044, RQ-0045, RQ-0047,
RQ-0048, RQ-0051, RQ-0052

This policy defines how support claims will be made. It intentionally does not
choose exact minimum versions until primary-source and experiment evidence is
recorded.

## Product support versus research coverage

- `Research coverage` means an environment is investigated or measured.
- `Product support` means a named capability has an owner, CI coverage, runtime
  detection, fallback, documentation, and release policy for that environment.

Research coverage is broader than the first product support tier. Testing a
combination does not automatically promise it.

## Tier A backend families

Windows, native Wayland, and native X11 are ratified Tier A research targets.
Their exact versions, environments, packaging modes, hardware rows, and eventual
support minima remain evidence-dependent.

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
- Desktop service and portal versions required by active UI integrations.
- Native host and sandboxed packaging.
- Optional compositor protocols for layers, input, scaling, resource export,
  and synchronization.

A compositor-specific capability is never labeled portable.

### Native X11

Research native X11 with named server, window manager, compositor, extensions,
input stack, and desktop environment. Its global observation and input behavior
must be evaluated against the product security model rather than treated only as
additional capability.

### XWayland compatibility

Record XWayland separately from native X11 for:

- Scaling and coordinate spaces.
- Input and text integration.
- Window-manager interaction.
- Composition and presentation.
- Global observation and input-injection authority.
- Security and permission behavior.

Native X11 results are not inherited by XWayland.

XWayland is a separately measured compatibility environment, not an initial
Tier A family. A later decision may promote exact rows only with owned CI and a
bounded support cost.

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
| Wayland | Representative GNOME, KDE, and wlroots environments with named desktop-service and portal stacks |
| Native X11 | Named X server, window manager, compositor, desktop, and required extensions |
| XWayland | Named Wayland compositor and XWayland version, recorded separately from native X11 |
| Hardware | Intel, AMD, and NVIDIA candidates; integrated, discrete, hybrid, same-adapter, and cross-adapter paths where claimed |
| Display | Single and multiple monitors, integer and fractional scale, mixed refresh, orientation, SDR, and HDR where claimed |
| Packaging | Native host and sandboxed Linux application; Windows identity modes needed by selected capabilities |

This matrix is a research requirement, not a promise to support every row.

## Support tiers

### Tier A: Core UI support

Must pass the ratified conventional UI, text, accessibility, presentation,
advanced 2D graphics, high-churn reactivity, owned-surface export, recovery, and
authoring scenarios. A release cannot claim the backend without continuous
verification.

### Tier B: Optional first-party adapters

Capabilities such as notifications and platform-specific overlay integration
may have narrower environment matrices. Native capture, audio, encoding, and
transport require a separate external-adapter goal and cannot acquire a Tier B
promise from the initial core research.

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

Examples to investigate include software rendering, a bounded CPU or
shared-memory surface-export path, integer scaling when fractional scaling is
unavailable, and full redraw when partial damage is unavailable. These are
candidates, not approved fallbacks.

Portal-mediated capture selection is retained only as deferred adapter evidence;
it is not a core fallback.

## Mobile horizon

Android and iOS have no initial support tier. Core architecture reviews still
record assumptions about input modality, touch, density, safe areas, lifecycle
suspension, memory pressure, and surface recreation so a later mobile study can
evaluate the design without inheriting hidden desktop-only constraints.

## Version and evidence lifecycle

- Record source access date and platform or dependency version.
- Revalidate a capability when its API, compositor, portal, driver, package,
  dependency, or minimum support policy changes.
- Preserve negative results and superseded decisions.
- Remove a product support claim when its CI owner or reproducible environment no
  longer exists.

## Open policy decisions

- Minimum supported Windows build and packaging modes.
- Required Linux desktops, compositors, portals, and sandbox model.
- Software-rendering requirement.
- Minimum accessibility widget and pattern matrix.
- Required GPU vendors and hybrid configurations.
- Whether exact XWayland rows should be promoted beyond compatibility coverage.
- Which optional system adapters, excluding deferred capture and media, are
  first-party release commitments.
