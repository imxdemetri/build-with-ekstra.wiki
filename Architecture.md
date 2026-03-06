# Architecture

## Primary Browser Flow

```text
Phone Browser
  -> phone_imu_provider
  -> motiond
  -> ws_bridge
  -> Web App
```

## Higher-Level Gesture Flow

```text
motion.samples
  -> detection pipeline
  -> events.composition
  -> surface pack
  -> surface.actions
  -> Web App
```

## Layering

- Runtime: ingest, normalize, route
- Controls: reusable interaction defaults
- App: UI and product behavior
