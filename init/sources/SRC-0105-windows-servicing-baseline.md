# SRC-0105: Windows client servicing baseline

Status: complete
Source tier: official platform lifecycle and release documentation
Publisher: Microsoft
Accessed: 2026-08-07
URLs:

- https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information
- https://learn.microsoft.com/en-us/windows/release-health/release-information
- https://learn.microsoft.com/en-us/lifecycle/products/windows-11-home-and-pro

## Relevance

Fenestra needs to distinguish the oldest build on which an API exists from a
serviced operating-system release that can support a product and CI promise.

## Documented claims

- Windows 11 uses an annual feature-update cadence. The release-information page
  documents 24 months of support for Home and Pro-family editions and 36 months
  for Enterprise and Education editions.
- On the access date, Microsoft lists Windows 11 versions 24H2, 25H2, and 26H1
  as serviced release rows.
- The page lists 25H2 support through 2027-10-12 for Home and Pro-family editions
  and through 2028-10-10 for Enterprise and Education-family editions.
- The page lists 24H2 Home and Pro-family support ending 2026-10-13.
- Microsoft describes 26H1 as a release for new devices and not an in-place
  feature update for existing 24H2 or 25H2 devices.
- Microsoft records general Windows 10 support ending on 2025-10-14. LTSC and
  Extended Security Update cases follow separate lifecycle rules.

## What this source does not establish

- Fenestra's product minimum, edition support, or willingness to support LTSC,
  ESU, virtual, or embedded Windows configurations.
- Availability or correctness of an individual graphics, capture, audio,
  notification, or input API on every serviced release.
- GPU driver, DWM, packaging, identity, session, and hardware behavior.
- Whether Fenestra users require an older compatibility lane strongly enough to
  fund it.

## Volatility

The release-health pages change with monthly updates and lifecycle transitions.
Every experiment must record its exact edition, feature version, build, update,
and access date. Revalidate the reference lane immediately before a support or
release decision.
