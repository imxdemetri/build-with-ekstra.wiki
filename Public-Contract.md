# Public Contract

This page defines the browser-facing contract currently supported by the public `build-with-ekstra` surface.

It is the right page to read if you need to know what you can safely integrate against today.

## Current Contract Scope

The current public contract covers:

- hosted sandbox endpoints under `ekstra.ai`
- the browser WebSocket bridge message envelope
- the phone IMU ingest endpoint used by the public starter
- the topic and payload shapes consumed by `web-phone-pointer`
- the exported metadata surface of `@ekstra/controls-web`

It does not cover the full private runtime protocol or unpublished internal modalities.

## Current Hosted Endpoints

- developer landing: `https://ekstra.ai/build-with-ekstra`
- live demo: `https://ekstra.ai/build-with-ekstra/demo`
- phone controller: `https://ekstra.ai/build-with-ekstra/controller`
- browser bridge: `wss://ekstra.ai/ws`
- phone ingest: `https://ekstra.ai/api/phone-imu/ingest`
- phone health: `https://ekstra.ai/api/phone-imu/health`

## Browser Bridge Contract

The browser bridge sends JSON frames over WebSocket.

Current server message types:

- `ready`
- `event`
- `ack`
- `error`
- `pong`

Current client message types:

- `ping`
- `publish`

Runtime-originated browser events use this outer envelope:

```json
{
  "type": "event",
  "topic": "topic.name",
  "event": {}
}
```

## Public Topics

Current browser-consumed topics:

- `motion.samples`
- `events.composition`
- `surface.actions`

Current browser-published control topics:

- `control.surface.focus`
- `control.surface.clutch`
- `control.surface.confirm`

## Delivery Expectations

- frames arrive in bridge receive order for a given connection
- the browser bridge should be treated as a live stream, not a durable ledger
- reconnects can introduce observation gaps
- publish acknowledgements mean the bridge and runtime accepted a request
- publish acknowledgements do not mean a downstream surface action completed

## Phone IMU Ingest Contract

The current browser phone controller posts JSON to:

```text
POST https://ekstra.ai/api/phone-imu/ingest
```

Current request fields:

- `source_timestamp_ms`
- `alpha`
- `beta`
- `gamma`
- `accel_x`
- `accel_y`
- `accel_z`
- `gyro_x`
- `gyro_y`
- `gyro_z`
- `confidence`

Health check:

```text
GET https://ekstra.ai/api/phone-imu/health
```

## Compatibility Position

The current public contract is a developer preview contract.

That means:

- supported starter wiring and documented browser topics should not change silently
- supported changes should be reflected in the repo changelog and docs
- undocumented topics or fields should not be treated as stable
- preview and experimental surfaces may move faster than supported ones

## Read Next

- [Support Status](Support-Status)
- [Hosted Sandbox](Hosted-Sandbox)
- [Web Phone Pointer](Web-Phone-Pointer)
