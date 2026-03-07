# Future Direction

The public starter today is intentionally narrow. The platform direction is not.

Ekstra is being built for a world in which motion does not come from one device and does not terminate in one app.

## Provider Horizon

The long-term provider horizon includes:

- phones and tablets
- cameras
- XR devices
- wearables
- CSI and other ambient sensing inputs
- future providers that can be normalized into the same runtime model

This is not about collecting devices for their own sake. It is about giving developers a common motion layer across them.

## Why CSI Matters

CSI is strategically important because it points beyond explicit handheld interaction.

Phones are excellent for deliberate interaction. Cameras are excellent for visible pose, face, and hand context. XR is excellent for tracked spatial intent. CSI points toward something else:

- passive room presence
- environmental movement context
- corroboration across multiple sensing channels
- motion-aware spaces instead of motion-aware gadgets

That is a meaningful part of the Ekstra vision.

## Multi-Provider Reality

In the long run, many real environments will use more than one sensing channel at once.

Examples:

- phone plus camera
- phone plus XR
- camera plus CSI
- multiple actors in one room with multiple active surfaces

That requires real platform rules for:

- actor binding
- disagreement resolution
- confidence handling
- room context
- provider certification

Those are not side concerns. They are part of what separates a real motion layer from a collection of demos.

## Surface Horizon

The surface horizon includes:

- web applications
- productivity controls
- presentations
- 3D navigation and inspection
- kiosks
- accessibility experiences
- smart environments
- robotics and IoT

The goal is not to make every surface feel identical. The goal is to make them all build on the same substrate.

## Strategic Discipline

Future ambition is useful only if the architecture stays disciplined.

So the rule remains:

- core should stay small and stable
- extensions should absorb variation
- profile behavior should not leak into runtime contracts
- provider-specific logic should not leak into app integrations

That is how the platform can keep growing without losing coherence.
