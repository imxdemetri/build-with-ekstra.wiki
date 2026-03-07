# Getting Started

There are two good ways to approach Ekstra:

1. try the hosted path in a few minutes
2. understand the platform model before you build something serious

If you want the second path first, read [Why Ekstra OS](Why-Ekstra-OS) and [Architecture](Architecture) before you start wiring code.

## Fastest First Run

The fastest public path today is:

1. open the live reference demo
2. clone and run the `web-phone-pointer` starter locally

Live reference demo:

```text
https://ekstra.ai/build-with-ekstra/demo
```

The fastest local build path is still the hosted sandbox plus the `web-phone-pointer` starter.

Prerequisites:

- desktop browser
- phone browser with motion sensors
- this public repo

```powershell
git clone https://github.com/imxdemetri/build-with-ekstra
cd build-with-ekstra\starters\web-phone-pointer
python -m http.server 8080
```

Then open:

```text
http://127.0.0.1:8080/index.html?wsUrl=wss%3A%2F%2Fekstra.ai%2Fws&controllerBase=https%3A%2F%2Fekstra.ai%2Fbuild-with-ekstra%2Fcontroller&ingestUrl=https%3A%2F%2Fekstra.ai%2Fapi%2Fphone-imu%2Fingest
```

## What Should Happen

1. Open the page on your desktop.
2. Scan the QR code with your phone.
3. Grant motion permission on the phone.
4. Tap `Start Streaming`.
5. Watch motion samples reach the web app through the hosted runtime.

Before you integrate seriously, read:

- [Public Contract](Public-Contract)
- [Support Status](Support-Status)

This proves the first public end-to-end slice:

```text
Phone browser -> phone IMU ingest -> runtime -> WebSocket bridge -> web app
```

## What This Starter Is

`web-phone-pointer` is a reference starter. It is not the entire Ekstra vision and it is not the final cursor library.

It exists to prove:

- browser-first onboarding
- no native app install for the phone flow
- hosted runtime consumption from a web product
- separation between runtime, control profile, and app behavior

## What To Read Next

- [Why Ekstra OS](Why-Ekstra-OS)
- [Public Contract](Public-Contract)
- [Support Status](Support-Status)
- [Core Concepts](Core-Concepts)
- [Architecture](Architecture)
- [Web Phone Pointer](Web-Phone-Pointer)
- [Hosted Sandbox](Hosted-Sandbox)
