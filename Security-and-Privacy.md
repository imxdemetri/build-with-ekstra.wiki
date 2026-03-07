# Security and Privacy

Motion data is not trivial data.

It can reveal intent, attention, device handling, body movement, and in some cases room presence or multi-actor activity. That is one reason Ekstra is designed as a local-first runtime platform instead of a cloud-only abstraction.

## Current Public Position

The hosted sandbox is for evaluation. It is not the final recommended posture for sensitive production workloads.

For serious deployments, the right direction is:

- run the runtime close to the environment
- keep provider traffic on trusted paths
- use HTTPS and secure WebSocket paths for public browser flows
- move to self-hosted or controlled hosted environments as product sensitivity increases

## Why Local-First Matters

Local-first helps with:

- lower latency
- tighter privacy boundaries
- better resilience when networks are unstable
- easier integration with local sensors and local surfaces

## Browser Reality

For the current phone IMU browser flow:

- public browser pages should use HTTPS
- iPhone Safari generally requires HTTPS for motion permission
- permission must be granted intentionally by the user

## Public Preview Security Boundary

The current public sandbox should be treated as:

- shared preview infrastructure
- suitable for onboarding and prototype validation
- unsuitable for regulated or high-sensitivity production workloads

If you need stronger privacy, retention control, or isolation, self-host the runtime.

## Current Operational Expectations

Developers should assume:

- the browser bridge is a live stream, not a durable ledger
- reconnects can introduce observation gaps
- downstream actions should be designed to be safe under reconnects, retries, or confirmations
- public sandbox behavior can evolve faster than a production service

## Honest Maturity

Security work exists in the broader platform, but the public sandbox should still be treated as a developer preview environment.

That is the honest position today.
