# Core Concepts

This page defines the vocabulary behind Ekstra. The main idea is that motion should move through the system as physical data first, and product semantics later.

## Motion As A Primitive

Ekstra starts from the belief that motion is a primitive.

That means the system should be able to represent physical change before it knows whether an app wants to call that change:

- a cursor move
- a click
- a presentation next slide
- a smart-home action
- a robot command
- a room automation
- an infrastructure response

If motion is encoded too early as app semantics, the platform becomes narrow and fragile. Ekstra tries to keep the physical layer reusable.

## Provider

A provider is the thing that turns a sensing source into runtime input.

Examples:

- phone IMU
- camera face tracking
- camera pose and hand tracking
- OpenXR hands
- VisionOS pose
- CSI-based sensing
- machine telemetry that exposes motion or state change
- public real-time feeds such as transit, weather, or ocean data when they are being used as motion-relevant context

Providers should emit physical observations or samples. They should not decide what the app should do.

## Source

A source is the thing in the world that is moving, changing, or being observed.

Today that is often a person. Over time it can also be:

- a machine
- a vehicle
- a room
- a building
- an environmental system
- a region represented by a public live feed

This distinction matters because Ekstra is not meant to be permanently limited to one human waving a device at one screen.

## MotionSample

`MotionSample` is the core runtime shape for normalized motion input.

This is the level that browser experiences often use directly today through `motion.samples`.

It is useful when you want:

- direct motion-driven UI
- custom control logic
- product-specific behavior that should stay outside the core runtime

## Atomic Event

An atomic event is a low-level semantic event derived from motion.

Examples include:

- `impulse`
- `crossing`
- `hold`

Atomic events are still generic. They are not yet "play/pause" or "click."

## Composition Event

A composition event is a higher-order pattern over time.

Examples:

- `flick_up`
- `double_flick`
- `twist_hold`

Composition is where the system starts turning motion behavior into reusable interaction semantics.

## Surface Pack

A surface pack maps higher-level events into action intents for a given product context.

Examples:

- pointer interactions for a browser surface
- home control actions
- kiosk navigation

Surface packs exist so app semantics stay configurable instead of being hardcoded into runtime primitives.

## Receiver

A receiver is the downstream thing that can accept a routed action or motion capability.

Examples:

- a web application
- a presentation system
- a smart home controller
- a door or room system
- a robot
- a public display
- an infrastructure-facing service

Receivers are important because the platform is not just about sensing. It is about turning sensing into safe, meaningful outputs.

## Control Profile

A control profile is a product-layer interaction default.

Examples:

- pointer
- presentation remote
- orbit navigation
- accessibility navigation

This is an important boundary. Control profiles are not the motion OS core. They are reusable behavior built on top of it.

## Runtime

The runtime is the motion OS layer.

Its job is to:

- ingest and register providers
- transport and distribute motion data
- apply policy, security, and audit rules
- support detectors and composition
- expose data to apps, surfaces, connectors, and receivers

## Hub, Registry, And Cloud

Ekstra is one platform with multiple surfaces.

- Runtime: the local motion engine
- Hub: setup, pairing, calibration, status, and local operations
- Registry: packs, providers, connectors, and control profiles
- Cloud: hosted control plane, project configuration, and deployment help

The public repo you are reading is not all of that. It is the current public developer surface.
