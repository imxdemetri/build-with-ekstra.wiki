# Core Concepts

## Ekstra Runtime

The runtime is the motion OS layer responsible for ingest, normalization, routing, and transport.

## Provider

A provider converts a motion source into runtime events.

Examples:

- phone IMU
- camera tracking
- XR devices

## `motion.samples`

The primary low-level topic for browser-driven motion applications.

## Detection Pipeline

Optional worker layer that turns raw motion into higher-level gesture or composition events.

## Surface Pack

Maps higher-level runtime events into action intents such as `pointer.click`.

## Control Profile

Defines how motion should feel in a product context such as pointer, presentation, or orbit navigation.
