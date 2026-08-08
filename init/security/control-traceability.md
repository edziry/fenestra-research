# Threat control traceability

Status: active
Decision: ADR-0001
Last updated: 2026-08-07

This matrix maps every threat to affected requirements, related risks, owning
gates, and a planned proof or explicit research gap. Threat statements,
controls, owners, and dispositions remain canonical in
[threat-model.md](threat-model.md).

`none` is an explicit gap, not evidence that no risk exists. Partial experiment
coverage cannot close a threat until the missing work is versioned.

| Threat | Affected requirements | Related risks | Gates | Experiment or proof |
| --- | --- | --- | --- | --- |
| TM-0001 | REQ-AUTH-002; REQ-AUTH-007; REQ-STYLE-001; REQ-GFX-001; REQ-RESOURCE-001 | RSK-0012; RSK-0014; RSK-0029 | FG-0001; FG-0002; FG-0004; FG-0009 | EXP-0007 and EXP-0008 partial; fuzzing gap |
| TM-0002 | REQ-AUTH-003; REQ-REACT-001; REQ-IME-001; REQ-INPUT-001; REQ-A11Y-002; REQ-TREE-001 | RSK-0015 | FG-0001; FG-0003 to FG-0006; FG-0009 | EXP-0001; EXP-0005 |
| TM-0003 | REQ-AUTH-003; REQ-TREE-001; REQ-EXPORT-002; REQ-SEC-002 | RSK-0013 only for resource handles; stale-node risk gap | FG-0001; FG-0004; FG-0007; FG-0009 | EXP-0001 and EXP-0002 partial |
| TM-0004 | REQ-EXPORT-002; REQ-SEC-002; REQ-RESOURCE-001 | RSK-0009; RSK-0012; RSK-0013 | FG-0004 to FG-0007; FG-0009 | EXP-0002 partial; negative cases exist, fuzzing gap |
| TM-0005 | REQ-EXPORT-001; REQ-EXPORT-002; REQ-SEC-001; REQ-SEC-002 | RSK-0013 | FG-0004 to FG-0007; FG-0009 | EXP-0002 |
| TM-0006 | REQ-EXPORT-001; REQ-SEC-001 | RSK-0013 | FG-0004 to FG-0007; FG-0009 | EXP-0002 |
| TM-0007 | REQ-CAP-002 | none; unauthorized-capture risk gap | FG-0008 deferred | EXP-0003 deferred |
| TM-0008 | REQ-CAP-002 partial | none; capture-token secrecy risk gap | FG-0008 deferred | EXP-0003 deferred |
| TM-0009 | REQ-EXPORT-002; REQ-EXPORT-003; REQ-BP-001; REQ-SEC-001 | RSK-0013; RSK-0027 | FG-0007; FG-0009 | EXP-0002 |
| TM-0010 | REQ-CAP-002 partial | RSK-0022; RSK-0019 only for Windows secure desktop | FG-0008 deferred | EXP-0003 deferred |
| TM-0011 | REQ-PLAT-002 | RSK-0020 | FG-0006; FG-0009 | EXP-0001 partial; hostile-client results pending |
| TM-0012 | REQ-HIT-001; REQ-INPUT-001; REQ-WIN-002; REQ-LINUX-002 | RSK-0003 | FG-0003 to FG-0006; FG-0009 | EXP-0001 partial |
| TM-0013 | REQ-AUTH-004; REQ-A11Y-001; REQ-A11Y-002; REQ-TREE-001 | RSK-0004 | FG-0001; FG-0003 to FG-0006; FG-0009 | EXP-0005 partial; sensitive fixtures gap |
| TM-0014 | REQ-NOTIFY-001; REQ-INPUT-002 | RSK-0021 | FG-0003; FG-0005; FG-0006; FG-0009 | EXP-0005 partial for shortcuts; notification spoofing and stale-activation gap |
| TM-0015 | REQ-EXPORT-001; REQ-EXPORT-003; REQ-BP-001; REQ-RESOURCE-001; REQ-RECOVERY-001 | RSK-0012; RSK-0013 | FG-0004; FG-0007; FG-0009 | EXP-0002 |
| TM-0016 | REQ-TEXT-001; REQ-GFX-001; REQ-GFX-002; REQ-DEP-001; REQ-RESOURCE-001 | RSK-0014; RSK-0029 | FG-0003 to FG-0006; FG-0009; FG-0010 | EXP-0008 partial; fuzzing and dependency-audit gap |
| TM-0017 | REQ-DEP-001 | RSK-0014 | FG-0009; FG-0010 | WS-10 supply-chain process; no experiment |
| TM-0018 | REQ-AUTH-004; REQ-OBS-001 | none; artifact-privacy risk gap | FG-0009; FG-0010 | Cross-cutting audit required before publication |
| TM-0019 | REQ-AUTH-003; REQ-REACT-001 to REQ-REACT-002; REQ-FRAME-001; REQ-RESOURCE-001; REQ-BP-001 | RSK-0012; RSK-0028 | FG-0001; FG-0002; FG-0004; FG-0009 | EXP-0006; EXP-0007 |

## Update rules

- Keep gate and threat links reciprocal with
  [gate-traceability.md](../gate-traceability.md).
- Do not replace a missing risk or experiment with a weak association.
- Deferred TM-0007, TM-0008, and TM-0010 remain external to the initial core
  verdict.
- Closing a threat requires a named owner, complete requirement coverage,
  versioned proof, residual risk, and revisit trigger.
