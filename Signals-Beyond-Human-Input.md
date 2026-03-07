# Signals Beyond Human Input

The easiest way to understand Ekstra today is as a person using a phone to control a web app.

That is the current public wedge.

It is not the full platform boundary.

## The Deeper Thesis

Ekstra is intended to be a motion and motion-relevant routing layer.

That means it should be able to work with inputs that originate from:

- people
- machines
- rooms and buildings
- vehicles and fleets
- ambient sensing systems
- public real-time feeds

The unifying idea is not that every source is identical. The unifying idea is that the platform should accept changing upstream signals, normalize them into legible runtime contracts, and route resulting capabilities or actions into valid receivers.

## Human Signals

Human motion is the most obvious starting point:

- phone orientation and acceleration
- face, hand, and pose tracking
- XR tracked hands and pose
- body movement in a room

This is why the first public starter path is browser-first and human-centered. It is the fastest way to make the platform tangible.

## Machine Signals

Machine motion and machine state matter just as much.

Examples:

- robot arm movement
- conveyor activity
- machine start and stop transitions
- fleet or drone movement
- actuator feedback

These are not "gestures," but they are still motion-capable signals that software can route and react to.

## Environmental And Infrastructure Signals

Some useful inputs come from environments rather than individual users or devices.

Examples:

- room occupancy change
- CSI-based movement and presence
- building environmental shifts
- traffic flow through a corridor
- public-space activity patterns

These sources are important because they move the system from handheld interaction toward motion-aware spaces.

## Public Real-Time Feeds

Not all motion-relevant signals come from local sensors.

Some come from public or shared streams:

- weather feeds
- transit feeds
- ocean and wave feeds
- city operations and infrastructure feeds

These do not replace local sensing. They expand the platform's horizon. They let products incorporate movement, flow, delay, or environmental change that originates outside a single device.

## Receivers Matter Too

The receiver side is broader than a browser surface.

A valid receiver can be:

- a web application
- a presentation system
- a dashboard
- a smart home scene
- a door or room controller
- a robot
- a public display
- a building or city-facing service

Ekstra is not just about watching motion. It is about turning motion and motion-relevant state into safe, meaningful action.

## Why This Belongs In One Platform

Without a shared layer, every team rebuilds the same things:

- source adapters
- normalization logic
- routing logic
- safety and confirmation logic
- receiver integrations

That does not scale.

The deeper Ekstra argument is that all of these source classes and receiver classes should be able to meet inside one coherent runtime model.

## Current Public Reality

The current public repo does not claim all of this is equally productized.

What is public and supported today is:

- a browser-first phone IMU path
- hosted and self-hosted runtime entry points
- two supported starters
- a public browser control-profile package surface

The broader source and receiver horizon is directional, but it is not hand-wavy. It is consistent with how the runtime is already being structured.
