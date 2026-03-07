# Web Phone Pointer

`web-phone-pointer` is the first supported public starter.

It is important because it proves the public browser path with minimal friction:

- a user opens a web page
- a phone joins through the browser
- motion is streamed into the runtime
- the web app responds live

## What It Proves

This starter proves several important parts of the Ekstra model at once:

- no native phone install is required for the browser flow
- motion can move through a hosted runtime into a web product
- a control profile can live above the runtime rather than inside it
- developers can build directly on `motion.samples`

## What It Is Not

This starter is not:

- the full Ekstra vision
- the final cursor library
- the final calibration model
- the only way motion will be used in Ekstra-powered products

It is the first public slice because it is tangible, fast to try, and easy for developers to understand.

## Why Pointer First

Pointer control is not the end state. It is the easiest understandable public wedge.

It lets developers feel the runtime path immediately:

```text
Phone browser -> runtime -> browser app
```

Once that path is working, it becomes much easier to imagine presentation control, 3D navigation, home control, accessibility flows, and ambient experiences.

## Relationship To Control Profiles

The current web pointer should be understood as a reference control profile and starter, not as "the OS itself."

That distinction is strategic:

- the runtime solves motion ingest, transport, and semantics
- the control profile defines how a product should feel
- the app defines the final user experience

Keeping those boundaries clean is how Ekstra scales beyond a single demo.
