# FND-0016: Windows API floor and serviced baseline are separate

Status: complete
Questions: RQ-0002
Platform scope: Windows client
Confidence: medium

## Statement

As of 2026-08-07, a broadly deployed Windows 11 servicing lane is a more
defensible primary product-research baseline than general Windows 10. An older
Windows build may remain an API compatibility probe, but API availability alone
does not make it a serviced Tier A environment.

## Evidence

- SRC-0105 records current Microsoft release and lifecycle information.
- SRC-0029 to SRC-0035 document optional API version boundaries that may be
  older than the selected product baseline.

## Analysis

Windows 11 25H2 is the proposed primary reference lane because it is broadly
serviced beyond the research date. Windows 11 24H2 remains useful as a second
compatibility row but its Home and Pro lifecycle is near its documented end.
Windows 11 26H1 is relevant to new-device hardware rather than a general upgrade
baseline. These are dated research inferences, not a support decision.

The build at which an API first appeared remains useful for feature detection.
It should not silently become the framework's product minimum when that release
is no longer generally serviced.

## Counterevidence and limitations

- A user study may justify Windows 10 LTSC, ESU, or other older environments.
- Enterprise and Education lifecycle dates differ from Home and Pro-family
  dates.
- Windows servicing and hardware availability will change during the project.

## Architecture impact

- Record `api_floor` and `product_support_floor` separately.
- Use an exact serviced Windows 11 build for the primary reference run.
- Keep older compatibility, LTSC, ESU, 26H1 new-device, remote, and virtual rows
  explicit and separately funded.
- Revalidate lifecycle status before ratifying or publishing a support matrix.
