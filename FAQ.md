# FAQ

## Is this the full Ekstra runtime source tree?

No. This is the public developer surface.

The full runtime and platform source work live in a broader internal source tree. This repo and wiki are meant to be the cleaner public entry point for developers building on Ekstra.

## Is Ekstra a full operating system?

Not in the sense of a general-purpose kernel like Linux.

Ekstra is an OS-grade motion layer. It is closer to a hardened subsystem for motion, sensing, and interaction than to a replacement desktop operating system.

## Does the runtime need to run somewhere?

Yes.

Ekstra requires runtime services, whether hosted by Ekstra or self-hosted by you.

## Do users need to install a native app?

Not for the current browser-first phone IMU flow.

That is one of the key reasons the first public starter uses a phone browser.

## Is Ekstra only for web apps and phone gestures?

No.

The public repo is browser-first because that is the lowest-friction way for developers to try the platform. The larger platform direction is broader:

- human motion
- machine motion
- ambient and environmental sensing
- public real-time feeds
- routing into applications, devices, homes, buildings, and other receivers

The browser wedge is the current public entry point, not the complete system boundary.

## Are the current public starters the whole product?

No.

`web-phone-pointer` and `presentation-remote` are public reference slices. They prove the hosted browser path and the control-profile model. They are not the full product catalog.

## Are all named control profiles fully shipped today?

No.

The current public surface includes a real first starter plus a broader control-profile direction. Some profiles are current package definitions and planned starter lanes, not fully productized public starters yet.

## Is CSI part of the vision?

Yes.

CSI matters to the long-term ambient sensing and multi-provider direction. There is baseline CSI work in the broader platform source, but the public developer flow today is centered on phone IMU because that is the lowest-friction path.

## How much of Ekstra was built with AI assistance?

A great deal of it.

We do not hide that. We support AI-native development and believe motion should become a primitive that human developers and AI coding systems can use directly.

## Where should I ask questions or report problems?

- Email for general contact: `info@ekstra.ai`
- GitHub issues for bugs and docs corrections
- Telegram for community support: `https://t.me/ekstraai`
- X for public updates: `https://x.com/ekstraai`
