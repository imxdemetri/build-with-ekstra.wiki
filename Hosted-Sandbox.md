# Hosted Sandbox

The hosted sandbox is the default public onboarding lane.

It exists so developers can understand the platform before they have to operate the runtime themselves.

## What It Is

The sandbox is a shared hosted Ekstra deployment that exposes:

- a browser-facing frontdoor
- a public phone controller path
- a public phone ingest endpoint
- a public WebSocket bridge for browser apps

Today it is the fastest way to try:

- browser-based phone pairing
- motion sample delivery into a web app
- the first public starter flow

## Current Public Endpoints

- frontdoor: `https://frontdoor-production.up.railway.app/`
- websocket: `wss://wsbridge-production-2ec6.up.railway.app/ws`
- phone controller: `https://frontdoor-production.up.railway.app/examples/phone_imu_controller/index.html`
- phone ingest: `https://frontdoor-production.up.railway.app/api/phone-imu/ingest`
- phone health: `https://frontdoor-production.up.railway.app/api/phone-imu/health`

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

## Why We Offer It

Without a hosted lane, every developer has to solve runtime deployment before they even know whether the system fits their product.

That is bad onboarding.

The sandbox removes that first barrier. Once the model makes sense, teams can move to self-hosted deployment or a more structured hosted offering.

## Limitations

- shared environment
- public URLs can evolve
- no production guarantees
- best for initial integration, not final production architecture
