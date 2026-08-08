# Initial security and privacy threat model

Status: proposed
Workstreams: WS-06 to WS-10
Questions: RQ-0034, RQ-0035, RQ-0047
Requirements: REQ-SEC-001, REQ-SEC-002
Risks: RSK-0013, RSK-0020, RSK-0022, RSK-0023, RSK-0027
Last updated: 2026-08-07

This model covers Fenestra core UI, native platform backends, optional capture,
audio, encoder, and media adapters. It prepares security gates and experiments;
it does not claim that the proposed controls are implemented or sufficient.

## Security objectives

- Display only initialized pixels belonging to the intended UI generation.
- Deliver input only according to the committed hit-test, focus, and native
  capability policy.
- Expose only ratified semantic and text data to native accessibility clients.
- Start capture only through the declared local authorization path.
- Stop sensitive delivery on revocation, source loss, or policy change without
  leaking queued or reference-frame content.
- Import native handles, file descriptors, buffers, images, text, and media only
  after validating type, size, rights, lifetime, device, and synchronization.
- Keep resource use bounded under malformed input and stalled consumers.
- Keep optional media transport mechanics and channel security outside the
  trusted UI core behind a replaceable adapter, including DTLS-SRTP when WebRTC
  is used, and keep applicable product signaling and authority in the application
  or service.
- Produce useful diagnostics without recording secrets or user content.

## Assets

- UI state, text, credentials, clipboard data, images, and semantic content.
- Pixels before and after redaction, including GPU allocations and padding.
- Input events, focus, accessibility actions, and automation data.
- Native window, surface, display, capture, audio, and notification authority.
- Portal handles, restore tokens, shared handles, file descriptors, fences, and
  device identities.
- Raw video and audio frames, encoded access units, timestamps, metadata, and
  encryption or session material owned by media adapters.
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
        -> optional frame lease
           -> capture, conversion, audio, and encoder adapters
              -> maintained media stack and remote-session boundary

portal, OS policy, desktop services, assistive technology, codecs, drivers,
and third-party consumers cross process or privilege boundaries
```

Important classifications:

- Application code is trusted to use its own in-process data, but a malformed
  declarative resource or plugin is not trusted automatically.
- A native handle or file descriptor is a capability, not proof of correct type,
  owner, adapter, allocation, content, or lifetime.
- GPU drivers, codecs, portal backends, desktop services, and accessibility
  clients are external components with privileged or reentrant behavior.
- Native X11 authority is broader than Wayland or portal-mediated authority and
  must not be normalized into one permission result.
- A media adapter is not trusted to hold an unbounded Fenestra frame lease.
- A remote peer and network are outside the Fenestra trust boundary.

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

### Capture and media

- Source classes remain distinct; owned export authority is not evidence of
  third-party window or desktop authority.
- Capture session state is monotonic and explicit:

```text
idle -> requesting -> authorized -> running -> revoking -> stopped
                  \-> denied ---------------------------> stopped
running -> source_lost | device_lost | policy_changed -> revoking
```

- Only `authorized` may transition to `running`.
- Revocation closes new acquisition first, invalidates queued leases, flushes or
  replaces encoder reference state, and emits no stale frame afterward.
- Redaction occurs before an untrusted consumer or encoder can retain the frame.
- Restore tokens are confidential, single-use where defined by the platform,
  excluded from logs, and bound to the intended local application identity.
- Protected or secure content failure is explicit and fail-closed.
- Capture permission never implies remote-control or input-injection authority.
- Video and audio queues are bounded in objects, bytes, and residence time.
- When a WebRTC adapter is used, RTP and RTCP, ICE, STUN and TURN mechanics,
  DTLS-SRTP, pacing, congestion, and loss recovery belong to the selected
  maintained transport stack, not an ad hoc Fenestra protocol. Across every
  adapter, the selected stack owns transport mechanics and channel security; the
  application or service owns applicable product signaling, authentication,
  authorization, credential issuance, and trust policy; and Fenestra owns
  bounded frame and access-unit adapters plus the feedback bridge to capture and
  encoder controls.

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
| TM-0007 | unassigned | Application or adapter starts capture without the intended user or OS authorization | Platform picker or documented programmatic permission, explicit local policy, visible state | EXP-0003 consent and denial matrix | open |
| TM-0008 | unassigned | Restore token, portal handle, or source identity leaks through logs or reuse | Secret storage, redaction, single-use lifecycle, identity binding | Log scan, replay, expiration, and process-restart tests | open |
| TM-0009 | unassigned | Revocation, redaction, or policy change leaves stale pixels in queues or codec references | Stop acquisition, invalidate leases, flush queues and reference state, force clean frame | EXP-0003 and EXP-0004 stale-pattern oracle | open |
| TM-0010 | unassigned | Protected content or secure desktop is captured or reported as safely excluded without proof | Preserve platform restriction, fail closed, record unknown separately | Platform protected-content and session-state tests | open |
| TM-0011 | unassigned | Native X11 or XWayland observation and injection exceeds the declared product permission model | Separate authority classification, least-capability backend, explicit unsupported result | Hostile-client and server-type matrix | open |
| TM-0012 | unassigned | Click-through, no-activate, focus, or ordering combination exposes input to the wrong target | Orthogonal capability model and combined behavior tests | EXP-0001 plus platform overlay probes | open |
| TM-0013 | unassigned | Accessibility or inspection exposes password, hidden, redacted, or stale semantic data | Sensitive semantic policy and committed-generation projection | EXP-0005 assistive-technology and inspector tests | open |
| TM-0014 | unassigned | Notification action or activation is spoofed or dispatched to stale application state | Validate identity, action ID, arguments, lifecycle, and platform activation context | Packaged, unpackaged, portal, and direct-server tests | open |
| TM-0015 | unassigned | Capture, encoder, audio, or transport consumer stalls and exhausts memory or UI threads | Bounded pools, lease timeout, nonblocking callbacks, drop and recovery policy | EXP-0002 to EXP-0004 stall and soak tests | open |
| TM-0016 | unassigned | Codec, font, image, GPU driver, or native library receives attacker-controlled complex input | Minimize trusted input, sandbox where practical, patch policy, limits, replaceable boundary | Dependency audit, fuzzing, malformed media tests | open |
| TM-0017 | unassigned | Compromised dependency, build input, or generated artifact enters the release | Locked provenance, review, reproducible build evidence, advisory and license policy | WS-10 supply-chain process | open |
| TM-0018 | unassigned | Diagnostic or research artifact becomes a durable privacy leak | Data-minimized schema, synthetic fixtures, retention policy, checksum without payload exposure | Artifact audit before commit or publication | open |

## Platform-specific questions

### Windows

- Which integrity, identity, packaging, AppContainer, session, desktop, and
  capture contexts change authority?
- Which shared-handle rights and cross-adapter paths are necessary?
- What do session lock, RDP, protected content, DWM restart, and elevated windows
  do to presentation and capture?
- Can display-affinity requests be represented honestly without implying DRM?

### Wayland

- Which authority comes from the portal, its backend, PipeWire permissions, the
  session manager, and optional compositor protocols?
- How are permission revocation, portal restart, compositor restart, source
  closure, and restore-token invalidation observed?
- Which optional layer, capture, DMA-BUF, and synchronization globals are safe to
  bind and how are versions negotiated?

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
- Denied, canceled, revoked, expired, and replayed permission flows.
- Known sensitive patterns queued before revocation or redaction changes, with
  encoder reference-frame and receiver checks.
- X11 hostile-client observation and injection compared with XWayland and
  portal-mediated Wayland behavior.
- Slow consumer, never-returned lease, encoder stall, audio xrun, portal or
  compositor restart, GPU reset, adapter move, hotplug, and memory pressure.
- Log, trace, crash, screenshot, and raw-artifact scans for prohibited content.

## Evidence required to close the security gate

- Every threat has an owner, affected requirements, implementation control,
  experiment or proof, residual risk, and revisit trigger.
- Platform permission and capability rows distinguish documented, inferred, and
  measured behavior.
- Negative and unavailable results are preserved.
- No required path has an unbounded queue, unchecked imported resource, stale
  post-revocation payload, or fail-open protected-content behavior.
- The media adapter contract identifies the external stack that owns selected
  transport mechanics and channel security, including DTLS-SRTP when WebRTC is
  used; the application or service that owns applicable product signaling and
  authority; and the bounded adapters that Fenestra owns.
- Critical residual risks are accepted explicitly or remove the affected
  support claim.

This model must be revised after the authoring, renderer, capture, and media
boundaries narrow. A final threat model cannot be completed from API
documentation alone.
