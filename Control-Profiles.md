# Control Profiles

Control profiles are reusable interaction defaults built on top of the Ekstra runtime.

They answer a practical question:

> Given motion input, what should this product feel like?

That is not the same question as runtime ingest, security, transport, or gesture composition. It belongs at the product layer.

## Why Control Profiles Matter

If every app rewrites pointer behavior, presentation behavior, accessibility behavior, or 3D navigation behavior from scratch, motion stays expensive and inconsistent.

Control profiles are how Ekstra can make motion reusable without baking product behavior into the core runtime.

## Current Public Reality

The current public developer surface is intentionally honest:

- `web-phone-pointer` is the first supported public starter
- the broader controls package exposes a larger profile catalog
- not every named profile is a fully shipped starter yet

That distinction matters. Today, the profile family is partly shipped and partly directional.

## Current Profile Family

The current catalog direction includes:

- `pointerBasic`
- `pointerPrecision`
- `presentationRemote`
- `orbit3d`
- `kioskNav`
- `mediaRemote`
- `accessibilityNav`
- `docScroll`
- `modelInspect`
- `relaxedPointer`

Interpret this correctly:

- `web-phone-pointer` is the first end-to-end public slice
- the package-level profile catalog shows where the controls surface is going
- additional starters and production-quality defaults will be added incrementally

## What Belongs In A Profile

A control profile can define things like:

- dead zones
- smoothing
- dwell behavior
- click or confirmation rules
- handedness
- cursor or focus semantics
- momentum and scroll behavior
- precision versus speed tradeoffs

These are product choices. They should be configurable and swappable.

## What Does Not Belong In Core

The runtime should not hardcode:

- one true cursor model
- one true click gesture
- one true notion of presentation control
- one true 3D interaction scheme

Those are exactly the behaviors that should evolve quickly at the profile layer.

## Why This Matters Strategically

Ekstra is more than a pointer system. Pointer control is simply the easiest public proof of the model.

The larger goal is a reusable family of motion-native control systems that can be adopted across products without every team rebuilding the sensing and runtime foundation under them.
