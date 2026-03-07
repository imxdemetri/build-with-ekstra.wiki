# Hosted Sandbox

The hosted sandbox is the default public onboarding lane.

It exists so developers can understand the platform before they have to operate the runtime themselves.

## What It Is

The sandbox is a shared hosted Ekstra deployment that exposes:

- a browser-facing frontdoor
- a public phone controller path
- a public phone ingest endpoint
- a public WebSocket bridge for browser apps

## What Is Publicly Supported In The Sandbox

For the current preview, the supported browser-facing pieces are:

- the `ekstra.ai/build-with-ekstra` landing and demo routes
- the WebSocket bridge at `wss://ekstra.ai/ws`
- the phone IMU ingest and health endpoints
- the `web-phone-pointer` starter flow

For exact payloads and topic shapes, read [Public Contract](Public-Contract).

Today it is the fastest way to try:

- browser-based phone pairing
- motion sample delivery into a web app
- the first public starter flow

## Current Public Endpoints

- developer landing: `https://ekstra.ai/build-with-ekstra`
- live demo: `https://ekstra.ai/build-with-ekstra/demo`
- websocket: `wss://ekstra.ai/ws`
- phone controller: `https://ekstra.ai/build-with-ekstra/controller`
- phone ingest: `https://ekstra.ai/api/phone-imu/ingest`
- phone health: `https://ekstra.ai/api/phone-imu/health`

## What It Is For

- developer evaluation
- rapid prototyping
- product design validation
- learning the runtime model

## What It Is Not For

- production SLA commitments
- sensitive workloads
- final custom domain strategy
- high-isolation deployment needs

## Current Guarantees

Today the sandbox provides:

- HTTPS browser and phone endpoints
- a live browser event stream for the public starter flow
- a current reference implementation for evaluation and prototyping

It does not provide:

- uptime or latency SLA commitments
- durable event replay guarantees through the browser bridge
- production tenant isolation
- stability guarantees for undocumented topics or fields

## Why We Offer It

Without a hosted lane, every developer has to solve runtime deployment before they even know whether the system fits their product.

That is bad onboarding.

The sandbox removes that first barrier. Once the model makes sense, teams can move to self-hosted deployment or a more structured hosted offering.

## Limitations

- shared environment
- public URLs can evolve
- no production guarantees
- best for initial integration, not final production architecture
