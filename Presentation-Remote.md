# Presentation Remote

`presentation-remote` is the second supported public Ekstra starter.

It matters because it proves the public browser path is not limited to pointer control. The same hosted runtime and phone controller flow can also power discrete product commands.

## What It Demonstrates

- phone IMU in the browser as the input source
- the same hosted Ekstra motion path used by `web-phone-pointer`
- discrete next and previous actions instead of a live cursor
- notes reveal and hide behavior driven by pitch rather than click semantics

## Intended Experience

- quick right wrist roll moves to the next slide
- quick left wrist roll moves to the previous slide
- pitch down reveals notes
- returning toward neutral hides notes
- `Center Remote` resets the neutral hold angle

This is not meant to be the only valid presentation control model. It is a supported reference slice showing how developers can build product-specific semantics on top of the same motion substrate.

## Fastest Run

Serve the starter locally:

```powershell
cd starters\presentation-remote
python -m http.server 8080
```

Then open:

```text
http://127.0.0.1:8080/index.html?wsUrl=wss%3A%2F%2Fekstra.ai%2Fws&controllerBase=https%3A%2F%2Fekstra.ai%2Fbuild-with-ekstra%2Fcontroller&ingestUrl=https%3A%2F%2Fekstra.ai%2Fapi%2Fphone-imu%2Fingest
```

## What Should Happen

1. Open the page on a desktop browser.
2. Scan the QR code with your phone.
3. Grant motion permission on the phone.
4. Tap `Start Streaming`.
5. Confirm the desktop page shows `ws: connected` and a rising sample count.
6. Roll the phone decisively left or right and confirm slide changes.

## Why This Starter Matters

`web-phone-pointer` proves live continuous control.

`presentation-remote` proves discrete command control.

Together, they show that Ekstra is exposing a motion substrate rather than one narrow cursor demo.

## Related Reading

- [Getting Started](Getting-Started)
- [Support Status](Support-Status)
- [Control Profiles](Control-Profiles)
- [Hosted Sandbox](Hosted-Sandbox)
