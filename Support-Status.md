# Support Status

This page separates what is supported now from what is public preview, directional, or still internal.

That distinction matters because the internal Ekstra platform is broader than the current public onboarding wedge.

## Status Definitions

- `Supported`
  - current public onboarding path
  - documented as a public interface
  - expected to receive compatibility notes before breaking changes
- `Preview`
  - public and usable, but not yet a fully stabilized external dependency or starter
- `Directional`
  - publicly described because it is part of the platform direction
  - not yet a supported public build target in this repo
- `Internal`
  - implemented or explored in the broader platform, but not part of this public repo's supported surface

## Public Surface Matrix

| Surface | Status | Notes |
| --- | --- | --- |
| Hosted sandbox at `ekstra.ai` | Supported | Current evaluation path for browser developers |
| Browser bridge at `wss://ekstra.ai/ws` | Supported | Part of the current browser contract |
| Phone IMU ingest at `https://ekstra.ai/api/phone-imu/ingest` | Supported | Current no-download onboarding path |
| `web-phone-pointer` starter | Supported | Primary public starter |
| `presentation-remote` starter | Supported | Second public starter proving a discrete command pattern |
| `@ekstra/controls-web` metadata API | Preview | Public source exists, first npm release still pending |
| `pointer.basic` profile | Supported | Primary current profile |
| `pointer.precision` profile | Supported | Public metadata profile, no dedicated starter yet |
| `presentation.remote` profile | Supported | Backed by a public starter |
| `orbit.3d` profile | Preview | Public metadata, starter not shipped yet |
| `kiosk.nav` profile | Preview | Public metadata |
| `media.remote` profile | Preview | Public metadata |
| `accessibility.nav` profile | Experimental | Directional public metadata |
| `doc.scroll` profile | Experimental | Directional public metadata |
| `model.inspect` profile | Experimental | Directional public metadata |
| `pointer.relaxed` profile | Experimental | Directional public metadata |
| `orbit-3d` starter | Directional | Planned next public starter |

## Modality Coverage

| Modality | Public Status | Notes |
| --- | --- | --- |
| Phone IMU in browser | Supported | Primary public onboarding path |
| Browser-consumed motion stream | Supported | Current wedge for web developers |
| Camera-based motion | Internal | Broader platform capability, not this repo's public onboarding path yet |
| XR motion providers | Internal | Broader platform capability, not yet this repo's public starter path |
| CSI and ambient motion sensing | Internal / exploratory | Long-term platform direction, not a public starter today |

## Safe Claim Today

The safe external claim today is:

- Ekstra has a real public browser wedge
- that wedge is centered on phone IMU plus browser motion consumption
- that wedge now includes both pointer and presentation flows
- the profile layer is real, but not all profiles are equally productized yet

## Read Next

- [Public Contract](Public-Contract)
- [Control Profiles](Control-Profiles)
- [Hosted Sandbox](Hosted-Sandbox)
