# Initial security and privacy threat model

Status: active
Decision: ADR-0001
Primary workstreams: WS-06 to WS-10
Cross-cutting workstreams: WS-01 to WS-05
Primary questions: RQ-0034, RQ-0035, RQ-0047, RQ-0048, RQ-0051
Primary requirements: REQ-SEC-001, REQ-SEC-002,
REQ-EXPORT-001 to REQ-EXPORT-003
Primary risks: RSK-0012, RSK-0013, RSK-0020, RSK-0022, RSK-0023, RSK-0027,
RSK-0028, RSK-0031
Last updated: 2026-08-07

This model covers the Fenestra core UI, native platform backends, renderer, and
owned-surface export through delivery to a local external consumer. Native
capture, audio, codecs, encoding, transport, and remote sessions are outside
this threat model and require a future goal. The model prepares security gates
and experiments; it does not claim the controls are implemented or sufficient.

[control-traceability.md](control-traceability.md) records affected requirements,
related risks, proof plans, and explicit gaps for every threat. Gate ownership is
recorded in [../gate-traceability.md](../gate-traceability.md).

## Security objectives

- Display only initialized pixels belonging to the intended UI generation.
- Deliver input only according to the committed hit-test, focus, and native
  capability policy.
- Expose only ratified semantic and text data to native accessibility clients.
- Export only through the declared local consumer authorization and capability
  path.
- Stop new sensitive delivery on lease cancellation, consumer loss, or policy
  change without leaking framework-owned queued resources.
- Import native handles, file descriptors, buffers, images, and text only
  after validating type, size, rights, lifetime, device, and synchronization.
- Keep resource use bounded under malformed input and stalled consumers.
- Keep native capture and audio as separate external source paths, and keep
  downstream codec, encoder, transport, and remote-session mechanics beyond the
  owned-surface lease and outside the trusted UI core.
- Produce useful diagnostics without recording secrets or user content.

## Assets

- UI state, text, credentials, clipboard data, images, and semantic content.
- Pixels before and after redaction, including GPU allocations and padding.
- Input events, focus, accessibility actions, and automation data.
- Native window, surface, display, resource-export, notification, and
  global-shortcut registration or activation authority.
- Portal session handles, shared handles, file descriptors, fences, and device
  identities. Capture restore tokens belong to deferred TM-0008.
- Exported image resources, descriptors, generations, damage, synchronization,
  and local-consumer identity.
- Process availability, UI responsiveness, GPU memory, host memory, handles,
  threads, queues, and caches.
- Research traces, screenshots, dumps, crash reports, and experiment artifacts.

## Trust boundaries

```text
application components and authoring inputs
  -> Fenestra typed core and committed UI generations
     -> native platform backend and accessibility or IME callbacks
     -> renderer and graphics driver
        -> native presentation surface and compositor
        -> optional owned-surface lease
           -> local external consumer boundary

OS policy, desktop services, assistive technology, drivers, and external
consumers cross process or privilege boundaries
```

Important classifications:

- Application code is trusted to use its own in-process data, but a malformed
  declarative resource or plugin is not trusted automatically.
- A native handle or file descriptor is a capability, not proof of correct type,
  owner, adapter, allocation, content, or lifetime.
- GPU drivers, desktop services, and accessibility clients are external
  components with privileged or reentrant behavior.
- Native X11 authority is broader than Wayland or portal-mediated authority and
  must not be normalized into one permission result.
- An external consumer is not trusted to hold an unbounded Fenestra surface
  lease or return valid metadata.
- Native capture, media adapters, remote peers, and networks are beyond this
  model rather than implicitly trusted.

## Security invariants

### UI and callback state

- Foreign callbacks observe the last committed immutable generation.
- No mutable tree, text, semantic, render, or resource lock is held across a
  foreign callback.
- Reentrant mutations are deferred or use a separately proven transaction.
- Stable IDs include a generation so a recycled slot rejects stale references.
- Password and sensitive widget contents are absent from accessibility text,
  tracing, snapshots, and default inspection output.

### Native resources

- Validate object type, dimensions, plane count, offsets, strides, lengths,
  format, modifier, color metadata, adapter, allocation extent, access rights,
  and synchronization before import.
- Use overflow-checked arithmetic for dimensions, planes, offsets, byte counts,
  timestamps, and queue accounting.
- Shared handles and file descriptors are least-privilege, non-inheritable where
  supported, closed exactly once, and tied to an explicit lease generation.
- Acquire and release synchronization are distinct and time-bounded.
- Newly allocated or recycled images, padding, and staging memory are cleared
  before crossing a process or trust boundary.
- Device loss, format change, and adapter change invalidate incompatible leases.

### Owned-surface export

- Owned export authority is not evidence of third-party window, monitor, region,
  or desktop capture authority.
- Export lease state is monotonic and follows the canonical lifecycle in
  [owned-surface-export-boundary.md](../architecture/owned-surface-export-boundary.md):

```text
available -> authorizing -> ready -> handed_off -> acquired
          -> releasing -> returned -> retired_or_reused
authorizing -> denied -> retired
ready | handed_off | acquired -> canceled | consumer_lost | device_lost
                              -> invalidating -> retired
```

- Only an authorized compatible consumer may receive a lease.
- Cancellation stops new lease delivery, invalidates compatible framework
  access, and does not reuse the resource before all valid owners finish.
- Redaction and memory initialization occur before an external consumer can
  retain the resource.
- Handle values and consumer tokens are excluded from logs and bound to the
  intended local process or identity where the platform permits it.
- Export permission never implies native capture, remote-control, or
  input-injection authority.
- Lease pools and handoff queues are bounded in objects, bytes, and residence
  time. A consumer cannot block UI or presentation indefinitely.
- Once a valid consumer owns copied pixels outside the lease contract, Fenestra
  cannot revoke that external copy. The API and documentation must not claim
  otherwise.

### Telemetry and artifacts

- Default telemetry excludes pixels, audio samples, typed or preedit text,
  clipboard and notification content, window titles, tokens, handle values, and
  remote identifiers.
- Synthetic fixtures are the default for screenshots, frame dumps, and raw
  media artifacts.
- Sensitive artifacts require an explicit retention path, access owner, expiry,
  and cleanup verification.
- Crash reporting records dimensions, formats, IDs, states, and error domains,
  not payload content.

## Threat register

| ID | Owner | Threat and affected boundary | Required control | Verification | Initial disposition |
| --- | --- | --- | --- | --- | --- |
| TM-0001 | unassigned | Malformed markup, style, image, font, or serialized resource causes memory corruption or resource exhaustion | Bounded parser, typed schema, size and recursion limits, fuzzing | Parser and asset fuzz corpora | open |
| TM-0002 | unassigned | Reentrant native, IME, accessibility, or application callback observes torn state or deadlocks | Immutable committed snapshots, no foreign callback under mutable lock, bounded callback time | EXP-0001 and EXP-0005 nested-callback tests | open |
| TM-0003 | unassigned | Stale node or resource handle aliases a recycled object | Generational IDs and explicit retirement | Property tests and lifetime abuse | open |
| TM-0004 | unassigned | Malicious or malformed shared resource causes overflow, out-of-bounds access, device confusion, or excessive allocation | Complete import validation and checked arithmetic before allocation or GPU import | Fuzzed frame descriptors and negative interop tests | open |
| TM-0005 | unassigned | Shared handle or file descriptor grants excessive rights or survives its lease | Least privilege, non-inheritance, duplicate-right review, exact close and revoke behavior | EXP-0002 handle-rights and lifecycle trace | open |
| TM-0006 | unassigned | Uninitialized GPU or host memory leaks previous pixels | Clear allocations and padding before sharing, verify recycle paths | Pattern poisoning and cross-process readback | open |
| TM-0007 | OWN-ECOSYSTEM | A future adapter starts native capture without intended user or OS authorization | Future platform permission model | Deferred EXP-0003 | deferred by ADR-0001 |
| TM-0008 | OWN-ECOSYSTEM | A future capture restore token or portal source identity leaks through logs or reuse | Future secret lifecycle | Deferred EXP-0003 | deferred by ADR-0001 |
| TM-0009 | unassigned | Cancellation, redaction, or policy change leaves sensitive pixels in framework-owned pending leases | Stop new delivery, initialize or redact before export, invalidate compatible access, bound retention | EXP-0002 stale-pattern and cancellation oracle | open |
| TM-0010 | OWN-ECOSYSTEM | Protected content or secure desktop is captured or reported as excluded without proof | Future capture goal must preserve platform restrictions | Deferred EXP-0003 | deferred by ADR-0001 |
| TM-0011 | unassigned | Native X11 or XWayland observation and injection exceeds the declared product permission model | Separate authority classification, least-capability backend, explicit unsupported result | Hostile-client and server-type matrix | open |
| TM-0012 | unassigned | Click-through, no-activate, focus, or ordering combination exposes input to the wrong target | Orthogonal capability model and combined behavior tests | EXP-0001 plus platform overlay probes | open |
| TM-0013 | unassigned | Accessibility or inspection exposes password, hidden, redacted, or stale semantic data | Sensitive semantic policy and committed-generation projection | EXP-0005 assistive-technology and inspector tests | open |
| TM-0014 | unassigned | Notification action or global-shortcut activation is spoofed or dispatched to stale application state | Validate identity, action or registration ID, arguments, conflict ownership, revocation, lifecycle, and platform activation context | EXP-0005 shortcut adjunct plus packaged, unpackaged, portal, and direct-server notification tests | open |
| TM-0015 | unassigned | Export consumer stalls and exhausts memory, resources, or UI threads | Bounded pools, lease timeout, nonblocking callbacks, cancellation and recovery | EXP-0002 stall and soak tests | open |
| TM-0016 | unassigned | Font, image, SVG, shader, GPU driver, or native library receives attacker-controlled complex input | Minimize trusted input, sandbox where practical, patch policy, limits, replaceable boundary | Dependency audit and malformed graphics fuzzing | open |
| TM-0017 | unassigned | Compromised dependency, build input, or generated artifact enters the release | Locked provenance, review, reproducible build evidence, advisory and license policy | WS-10 supply-chain process | open |
| TM-0018 | unassigned | Diagnostic or research artifact becomes a durable privacy leak | Data-minimized schema, synthetic fixtures, retention policy, checksum without payload exposure | Artifact audit before commit or publication | open |
| TM-0019 | unassigned | Reactive cycles, update storms, stale subscriptions, or effects after disposal exhaust resources or corrupt state | Bounded epochs, cycle rules, disposal, cancellation, input priority, and backlog limits | EXP-0007 and EXP-0006 sustained-churn tests | open |

## Platform-specific questions

### Windows

- Which integrity, identity, packaging, AppContainer, session, and desktop
  contexts change window or resource-export authority?
- Which shared-handle rights and cross-adapter paths are necessary?
- What do session lock, RDP, DWM restart, and elevated windows do to
  presentation and resource export?
- Can display-affinity requests be represented honestly without implying DRM?

### Wayland

- Which optional layer, DMA-BUF, and synchronization globals are safe to bind
  and how are versions negotiated?
- How are compositor restart, surface loss, and exported-resource invalidation
  observed?

### Native X11 and XWayland

- Which ordinary connection capabilities permit observation or injection across
  clients?
- Does XSECURITY or deployment policy offer a supportable reduced-authority
  mode?
- How is XWayland detected, and which resources are visible only inside its X
  server rather than the native Wayland desktop?

## Abuse and fault experiments

The experiment plan must include:

- Integer-boundary frame descriptors, invalid planes, aliases, oversized
  dimensions, mismatched modifiers, wrong-device handles, stale generations,
  duplicate release, and missing fences.
- Callback nesting, slow or malicious accessibility clients, IME reentrancy,
  shutdown during callbacks, and application panic.
- Denied, canceled, expired, and replayed export authorization or lease flows.
- Known sensitive patterns pending before cancellation or redaction changes,
  checked through the synthetic consumer.
- X11 hostile-client observation and injection in native-Xorg and XWayland
  environments compared with ordinary native-Wayland client isolation.
- ScreenCast portal authorization, restore-token, and protected-content abuse
  tests remain deferred under TM-0007, TM-0008, and TM-0010.
- Slow consumer, never-returned lease, compositor restart, GPU reset, adapter
  move, hotplug, update storm, subscription churn, and memory pressure.
- Log, trace, crash, screenshot, and raw-artifact scans for prohibited content.

## Evidence required to close the security gate

- Every threat has an owner, affected requirements, implementation control,
  experiment or proof, residual risk, and revisit trigger.
- Platform permission and capability rows distinguish documented, inferred, and
  measured behavior.
- Negative and unavailable results are preserved.
- No required core UI or owned-surface export path has an unbounded queue,
  unchecked imported resource, stale framework-owned post-revocation payload,
  or fail-open sensitive-content policy.
- Native-capture protected-content behavior belongs to deferred TM-0010 and a
  future external capture goal; it cannot block or pass the core gate.
- The owned-surface contract ends at the local consumer boundary and does not
  imply native capture, codec, transport, remote-session, or revocation of
  consumer-owned copies.
- Critical residual risks are accepted explicitly or remove the affected
  support claim.

This model must be revised after the authoring, renderer, and surface-export
boundaries narrow. A final threat model cannot be completed from API
documentation alone.
