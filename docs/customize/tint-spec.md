# Tint values

The **tint** is the glass of the visor: how much light passes through, and, if it has one, the colour of its mirror (iridium) coating. You choose it in **Config → Visor → Visor tint**. A visor profile can also bring its own tints in its `[TINT]` section; those are what **Auto (weather)**, **Default**, **Sunny** and **Not sunny** draw.

> This page describes **0.14.0-preview3 and newer**. Older versions, including 0.13.3, have no Sunny and Not sunny choices, and Auto is a separate switch: with it on, `NOT_SUNNY` is drawn in weather that is not sunny, whatever tint is chosen. The `[TINT]` lines themselves are written the same way.

## The `[TINT]` section

```ini
[TINT]
DEFAULT   = custom: tint 0.476 0.500 0.500; mirror 0.238 0.130 0.320; mirror2 0.080 0.130 0.130; mirror_in 0.060
SUNNY     = custom: tint 0.476 0.500 0.500; mirror 0.238 0.130 0.320; mirror2 0.080 0.130 0.130; mirror_in 0.060
NOT_SUNNY = custom: tint 0.952 1.000 1.000; mirror 0.050 0.050 0.050; mirror_in 0.060
```

| Key | When it is drawn |
|---|---|
| `DEFAULT` | **Default** is chosen. |
| `SUNNY` | **Sunny** is chosen, or **Auto (weather)** is chosen and the weather is sunny. |
| `NOT_SUNNY` | **Not sunny** is chosen, or Auto is chosen and the weather is not sunny. A clear visor for rain and night. |

If `SUNNY` or `NOT_SUNNY` is missing, the profile's `DEFAULT` is used. If that is missing too, the common value is used:

| Key | Common value |
|---|---|
| `DEFAULT` | Clear tone (blue) |
| `SUNNY` | Iridium blue |
| `NOT_SUNNY` | Clear tone (blue) |

## Writing a value

A value is either a preset or your own colours.

### A preset

Write the preset name (not case sensitive) or its number:

```ini
SUNNY = Iridium gold
NOT_SUNNY = 9
```

| No. | Name | Light through (R, G, B) | Mirror outside (R, G, B) | Mirror inside |
|---|---|---|---|---|
| 1 | Clear (baseline) | 1, 1, 1 | – | – |
| 2 | Light smoke | 0.50, 0.50, 0.50 | – | – |
| 3 | Dark smoke | 0.20, 0.20, 0.20 | – | – |
| 4 | Iridium blue | 0.45, 0.45, 0.45 | 0.10, 0.16, 0.34 | 0.05, 0.06, 0.08 |
| 5 | Iridium gold | 0.45, 0.45, 0.45 | 0.38, 0.28, 0.10 | 0.08, 0.07, 0.05 |
| 6 | Custom | the player's own **Custom** colours | | |
| 7 | Iridium red | 0.28, 0.22, 0.22 | 0.34, 0.08, 0.12 | 0.06, 0.04, 0.04 |
| 8 | Golden rose | 0.38, 0.30, 0.26 | 0.42, 0.24, 0.15; from outside a gradient 0.48, 0.34, 0.10 → 0.40, 0.13, 0.20 (top → bottom) | 0.07, 0.06, 0.05 |
| 9 | Clear tone (blue) | 0.93, 0.95, 0.985 | – | – |

`Custom` refers to the player's own Custom setting, so it looks different for every player. To ship a fixed look, write the colours instead (below).

### Your own colours

```
custom: tint R G B; mirror R G B; mirror2 R G B; mirror_in X
```

The value starts with `custom:`. Its parts are separated by `;`, and the numbers by spaces or commas. Every number is from 0 to 1.

| Part | Required | Meaning |
|---|---|---|
| `tint R G B` | no (missing = 1 1 1, clear) | **Light through**: the share of light that passes through the glass, per colour, looking straight through. 1 = clear, 0.5 = half, 0.2 = dark smoke. The colour of this value is the colour the world takes on through the visor. |
| `mirror R G B` | no (missing = no coating) | **Mirror outside**: the share of light the coating reflects to someone looking at the visor from outside, straight on. This is the colour others see. Real iridium coatings are about 0.05–0.40. |
| `mirror2 R G B` | no, needs `mirror` | A second mirror colour at the **bottom** of the visor, seen from outside. The coating fades from `mirror` at the top to `mirror2` at the bottom. From inside, the `mirror` colour is used. |
| `mirror_in X` | no (default 0.06), needs `mirror` | **Mirror inside**: how much of the cockpit the coating reflects back to your eye, one grey value. Real coatings are dark from inside: about 0.04–0.08. Higher values show your own face and the cockpit in the glass. |

All values are for light that hits the glass straight on. RealVisor works out the angles itself: at a grazing angle the glass reflects more and lets less light through, as real glass does.

### Examples

```ini
; clear for rain and night
NOT_SUNNY = custom: tint 0.95 0.97 1.0

; dark smoke with a faint violet sheen
DEFAULT = custom: tint 0.25 0.25 0.27; mirror 0.12 0.06 0.18; mirror_in 0.05

; red to blue gradient mirror, seen from outside
SUNNY = custom: tint 0.35 0.33 0.33; mirror 0.36 0.08 0.10; mirror2 0.08 0.12 0.34; mirror_in 0.06
```

## Finding the numbers in game

1. In **Config → Visor → Visor tint**, choose **Custom**.
2. Set the colours with the colour boxes and sliders:
   - **tint** and **light through** → `tint`. The slider scales the colour and keeps its hue.
   - **Mirror coating** and **mirror strength** → `mirror`.
   - **Gradient to a second colour** → `mirror2`.
3. Click a colour box to see its R, G and B values. Divide 0–255 values by 255 to get the 0–1 numbers above.
4. Write them into `[TINT]` of your profile, then press **Rescan** next to **Design**. Choose **Default** to see the profile's tint.

## Auto (weather)

**Auto (weather)** is one of the tint choices. With it, the visor changes with the weather.

- **Sunny** means a clear sky or few or scattered clouds, no rain, and the sun at least 7° above the horizon.
- To switch back to not sunny, it takes rain above 0.02 or the sun below 3°. The gap between these thresholds stops the visor from flickering at dusk.
- A change has to last for the **hold** time (0–120 s, default 0: at once) before the visor follows. The first decision, at the start of a session or when you choose Auto, always takes effect at once.

What is drawn:

| You chose | Sunny | Not sunny |
|---|---|---|
| Auto (weather) | profile `SUNNY` | profile `NOT_SUNNY` |
| Default | profile `DEFAULT` | profile `DEFAULT` |
| Sunny | profile `SUNNY` | profile `SUNNY` |
| Not sunny | profile `NOT_SUNNY` | profile `NOT_SUNNY` |
| Any other tint | that tint | that tint |

## Where the choice is kept

The tint you choose, Auto included, is saved for each car and skin. A car or skin with no saved choice uses the last tint you chose. The profile's `[TINT]` values are read each time the profile is loaded; they are never copied into your settings.

## Older keys

Profiles made for earlier versions may use `PRESET`, `TINT`, `MIRROR`, `MIRROR_COLOR`, `MIRROR_GRAD` and `MIRROR2_COLOR`. These still work, as the `DEFAULT` value, when `DEFAULT` is missing. Use the three keys above for new profiles.
