# Getting Started

The fastest path into Ekstra today is the hosted sandbox.

## Prerequisites

- desktop browser
- phone browser with motion sensors
- this public repo

## First Run

```powershell
git clone https://github.com/imxdemetri/build-with-ekstra
cd build-with-ekstra\starters\web-phone-pointer
python -m http.server 8080
```

Then open:

```text
http://127.0.0.1:8080/index.html?wsUrl=wss%3A%2F%2Fwsbridge-production-2ec6.up.railway.app%2Fws&controllerBase=https%3A%2F%2Ffrontdoor-production.up.railway.app%2Fexamples%2Fphone_imu_controller%2Findex.html&ingestUrl=https%3A%2F%2Ffrontdoor-production.up.railway.app%2Fapi%2Fphone-imu%2Fingest
```

## Phone Pairing

1. Open the page on the desktop.
2. Scan the QR code with the phone.
3. Grant motion permission on the phone.
4. Tap `Start Streaming`.

## Next Reading

- [Core Concepts](Core-Concepts)
- [Architecture](Architecture)
- [Web Phone Pointer](Web-Phone-Pointer)
