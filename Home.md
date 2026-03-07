<p align="center">
  <img src="https://raw.githubusercontent.com/imxdemetri/build-with-ekstra/main/site/assets/ekstra-logo.png" alt="Ekstra logo" width="180" />
</p>

# Build with Ekstra

Ekstra exists because motion is already everywhere, but software still treats it as a one-off feature.

Phones carry IMUs. Cameras track faces, hands, and pose. XR hardware tracks space. Radios can sense presence and movement through CSI. Machines move through factories and homes. Vehicles move through networks and cities. Weather, ocean, and transit systems publish live state that can become motion-relevant context. Devices are not the missing piece. The missing piece is the layer that turns all of that sensing and live state into a stable, developer-friendly capability that products can actually build on.

That is what Ekstra.OS is intended to be: a local-first motion runtime layer that sits between sensing and software.

It is not a general-purpose operating system. It is an OS-grade motion subsystem with a strict job:

- ingest motion from heterogeneous providers
- normalize it into canonical runtime data
- turn raw motion into higher-order semantics when needed
- route those semantics into surfaces, actions, automations, and receivers
- let developers build products without coupling themselves to one device or one tracking stack

## Why This Matters

The world already contains an extraordinary amount of sensing hardware. What it does not have is a shared motion layer. Most motion systems today are trapped inside a single app, a single headset, a single demo, or a single vendor's API. That fragmentation is why so much useful motion input still feels temporary.

Ekstra is an attempt to fix that at the layer level.

Our belief is simple:

- motion should be a primitive, not a novelty
- surfaces should not depend on provider type
- providers should not emit app actions
- the same motion substrate should be able to power web apps, kiosks, desktops, robots, buildings, and ambient environments

## Beyond Human Input

The first public starter path is human-centered because it is the fastest thing a developer can try with hardware they already have. A phone and a browser are enough to prove the loop.

That is not the total scope.

Ekstra is intended to support motion and motion-relevant state from:

- people
- machines
- rooms and buildings
- vehicles and fleets
- ambient and environmental sensing
- public real-time feeds such as weather, transit, and ocean data

The matching receiver side is also broader than the current browser wedge:

- web applications
- presentations and dashboards
- doors, lighting, and room systems
- smart homes and building automations
- robots and IoT systems
- city-scale and infrastructure-facing control surfaces

The core idea is simple. Not all useful actions come from a human gesture. Some come from machine state, environmental change, or system-level motion that should be routed into a valid receiver.

## What Is Real Today

This public developer surface is honest about current state.

Available now:

- a hosted sandbox for evaluation and prototyping
- a browser-first phone IMU path with no native app install
- a reference starter, `web-phone-pointer`
- a second supported starter, `presentation-remote`
- a self-hosted Docker path
- a public controls package surface

Also present in the broader platform source tree:

- phone IMU providers
- camera face and pose/hands providers
- XR baselines including OpenXR hands and VisionOS pose
- CSI baseline work as part of the longer ambient sensing direction

Not every modality is equally productized yet. Public onboarding is centered on phone IMU because it is the fastest path for developers to try the system with real hardware they already have.

## What We Are Building Toward

The longer arc is larger than cursor control.

We are building toward a motion layer that can:

- ingest from phones, cameras, XR devices, CSI, public real-time feeds, and future providers
- fuse multiple providers around one actor or one environment
- produce reusable interaction semantics instead of app-specific hacks
- support control profiles for pointer, presentation, navigation, 3D inspection, accessibility, media control, and more
- let ambient environments, machines, and larger systems respond without every product rebuilding the sensing stack from scratch

That includes routing toward more than a browser tab. Over time the receiver side can include homes, doors, displays, robots, transit surfaces, and other valid action targets.

If this succeeds, the result is not "another gesture app." The result is a missing software layer becoming available to developers.

## AI-Native By Design

We want to be explicit about this: Ekstra would not exist in its current form without AI-assisted development, and we are fully aligned with that future.

We support developers building with AI. We optimize for it. We want motion to become a primitive that human developers and AI coding systems can target just as naturally as HTTP, storage, or graphics.

That means our direction favors:

- legible contracts
- explicit schemas
- clean runtime boundaries
- replayable inputs and events
- starter slices that are easy for humans and coding agents to extend

We do not think this should be hidden. We think it is the right way to build.

## Public Reality

The current public repo is not the whole platform. It is the first external developer surface.

That surface is intentionally narrower than the internal runtime:

- two supported starters
- one hosted browser sandbox
- one explicit browser-facing contract
- one public control-profile package surface

The browser wedge is the easiest public entry point. It is not the total architectural scope.

If you want the exact supported boundary, read:

- [Public Contract](Public-Contract)
- [Support Status](Support-Status)

## Read This Wiki In Order

If you are new to Ekstra, read in this order:

1. [Why Ekstra OS](Why-Ekstra-OS)
2. [Getting Started](Getting-Started)
3. [Public Contract](Public-Contract)
4. [Support Status](Support-Status)
5. [Core Concepts](Core-Concepts)
6. [Architecture](Architecture)
7. [Control Profiles](Control-Profiles)
8. [Web Phone Pointer](Web-Phone-Pointer)
9. [Presentation Remote](Presentation-Remote)
10. [Signals Beyond Human Input](Signals-Beyond-Human-Input)
11. [Future Direction](Future-Direction)
12. [AI-Native Development](AI-Native-Development)

## Public Surfaces

- Repo: `https://github.com/imxdemetri/build-with-ekstra`
- Developer landing: `https://ekstra.ai/build-with-ekstra`
- Wiki: `https://github.com/imxdemetri/build-with-ekstra/wiki`
- Project board: `https://github.com/users/imxdemetri/projects/1`

## Community

- Email: `info@ekstra.ai`
- Telegram: `https://t.me/ekstraai`
- X: `https://x.com/ekstraai`
- GitHub issues: `https://github.com/imxdemetri/build-with-ekstra/issues`
