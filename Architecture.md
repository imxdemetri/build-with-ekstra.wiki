# Architecture

Ekstra is easiest to understand as a layered motion subsystem, not as a single app or single library.

## The Layer Stack

```text
Applications, automations, and receivers
  -> web apps, kiosks, dashboards, robots, homes, doors, infrastructure

Control profiles and surface packs
  -> pointer, presentation, orbit, accessibility, product defaults

Composition and semantics
  -> atomic events, gesture matching, reusable motion patterns

Motion state and fusion
  -> normalization, smoothing, confidence, actor and frame handling

Providers and perception
  -> phone IMU, camera, XR, CSI, machine signals, public feeds, future sensors

Runtime transport and policy
  -> registration, sessions, security, audit, routing, recording
```

Each layer has a clear job. The system becomes extensible only if those jobs stay separate.

## The Core Browser Flow

The simplest public path today is:

```text
Phone browser
  -> phone_imu_provider
  -> motiond
  -> ws_bridge
  -> web app
```

This is enough for direct motion-driven products that want to interpret `motion.samples` themselves.

It is the easiest public wedge, not the full platform boundary.

## The Higher-Level Gesture Flow

When you want reusable gesture semantics and action routing, the flow extends:

```text
motion.samples
  -> detection pipeline
  -> events.composition
  -> surface pack
  -> surface.actions
  -> application or connector
```

This is how the platform can support reusable controls without hardwiring app behavior into providers.

## Source Horizon

The source side of the platform is broader than human gesture.

Over time the runtime can accept motion and motion-relevant state from:

- people
- machines
- rooms and buildings
- vehicles
- ambient sensing systems
- public real-time feeds such as transit, weather, or ocean data

Some of these enter as direct physical observations. Some enter as live operational streams. The runtime job is still the same: normalize, route, and preserve legibility.

## Why The Runtime Exists

Without a runtime layer, every product has to solve the same problems repeatedly:

- device connection
- sample normalization
- timestamps and liveness
- permission boundaries
- event routing
- multi-provider coordination
- safety and confirmation
- replay and diagnostics

Those are platform concerns. They do not belong inside every app team.

## Current Provider Coverage

The broader platform source tree already includes baseline work for:

- phone IMU
- camera face
- camera pose and hands
- OpenXR hands
- VisionOS pose
- CSI

Public onboarding today emphasizes phone IMU because it is the most accessible path. It does not require custom hardware, app store distribution, or specialized capture setup.

## CSI And Ambient Sensing

CSI matters because the long-term motion layer cannot be limited to handheld devices.

Phones, cameras, and XR cover explicit interaction well. CSI and related ambient sensing directions matter for:

- room presence
- corroboration of movement
- passive environmental understanding
- multi-actor context

This is part of the future direction, not a claim that every CSI workflow is already polished for public developers today.

## Receiver Horizon

The receiver side is also broader than web UI.

Ekstra can be thought of as provider-to-receiver infrastructure, where the receiver may be:

- a browser product
- a smart-home scene
- a door or room control
- a robot or actuator
- a signage or dashboard surface
- a building or city-facing service

That matters because the platform is not just about seeing motion. It is about routing motion into action safely and coherently.

## Core Versus Extension

Core should remain small, stable, and strict.

Core owns:

- runtime contracts
- canonical schemas
- detector and composition primitives
- routing, policy, audit, and transport

Extensions own:

- provider implementations
- gesture packs
- surface packs
- control profiles
- app-specific behavior

This rule is what lets Ekstra grow without collapsing into a pile of vertical hacks.

## Deployment Model

Ekstra is local-first by design.

That does not mean cloud is unimportant. It means the motion plane should stay close to sensors and surfaces when latency, privacy, and reliability matter.

In practice, that leads to two common modes:

- hosted sandbox for evaluation and rapid prototyping
- self-hosted runtime for serious product deployment

The hosted sandbox helps developers start quickly. It is not the final production topology for every use case.
