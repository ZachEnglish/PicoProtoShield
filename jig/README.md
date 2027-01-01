# Infrared LED bending jig

A small 3D printed block for bending the legs of the infrared LED (D17, IR333C-A) the same way every time. Bend the legs before soldering.

![The jig with a bent LED in it](led-bending-jig.png)

> **Status: not printed yet.** The fit has only been checked on the 3D model. Print one and try it on a spare LED first.

## Use

1. Slide the LED in from the right, short leg first.
2. Push both legs down flat against the front.
3. Slide the LED back out to the right.

With the LED pointing away from you, the short leg is on the left, on the side marked K. It goes in the board's hole marked K.

The bend is 4.1 mm from the base of the LED, which puts the legs over the board's holes. The narrow slit grips the legs so that the bend should not strain the LED's plastic.

## Print

| Setting | Value |
| --- | --- |
| Size | 24 x 24 x 34 mm |
| Material | PLA or PETG, about 11 g |
| Walls and infill | 4 walls, 30% |
| Supports | None |
| Way up | Standing on its left end, the plain side opposite the LED opening. The `.3mf` and `.stl` are already turned this way |

A layer height of 0.12 to 0.16 mm makes the small letters clearer.

## Adjust

Two sizes are estimates until one has been printed:

- **Leg slit, 0.7 mm high:** widen it if the legs do not slide in.
- **Front face, leaning back 6 degrees:** this allows for the legs springing back. Increase it if they end up short of 90 degrees.

If the footprint `LED_D5.0mm_BentOverEdge` changes, change the 4.1 mm distance to match.

## Files

| File | Contents |
| --- | --- |
| `led-bending-jig.3mf` | For printing, with the settings above |
| `led-bending-jig.stl` | For printing, shape only |
| `led-bending-jig.step` | For editing in a CAD program |
