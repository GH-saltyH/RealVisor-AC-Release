# Metal, glitter and prism foil

RealVisor can draw three special finishes on the helmet shell and on painted wings:

| Finish | What you see | Section | Shipped example |
|---|---|---|---|
| **Metal** | The paint is a coloured mirror: it reflects the surroundings in its own colour. | `[METAL_PAINT]` | `ocon_2026_miami` |
| **Glitter** | Bright grains painted in the design flash one by one as the light or the view moves. | `[METAL_PAINT]` + `GLITTER_MASK` | `russell_2026_lasvegas`, `lawson_2024_lasvegas`, `kimi_2026_worldchampion` |
| **Prism foil** | Hologram foil: silver with rainbow colours that follow the light. | `[PRISM]` | `oscar_2025_austin` |

You need two things: a **mask** in the shell textures that says where the finish is, and a **section** in `visor_profile.ini` that turns it on. Any image editor that can edit single channels and alpha will do, such as Photoshop, GIMP or Krita. The easiest start is a copy of the example folder.

For the basics of a profile, see [Visor profile](visor-profile.md). For the other channels, see [Textures](textures.md).

## Metal

<a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/metal_maps.jpg"><img src="../../images/metal_maps.jpg" width="900" alt="A part of a shell design: colour, metal map and glitter mask"></a>

*A part of `kimi_2026_worldchampion`: the colour, the metal map and the glitter mask.*

1. **Colour.** Paint the metal in its own colour in `txDiffuse`: gold as gold, blue metal as blue. That colour becomes the colour of the reflection. Do not paint highlights or reflections.
2. **Metal map.** In `txMaps`, paint the **green** channel white where the metal is, and black elsewhere. Values under about 40 of 255 count as plain paint.
3. **Lamp light.** In `txMaps`, set the **alpha** channel to **10** on full metal, 255 on paint and 0 in the holes. Then set `pbOcclusion = 0.2, 20.2` as below. Without this pair, lamps light the metal as if it were white paint, and it looks flat and too bright at night.
4. **Turn it on:**

   ```ini
   [FRAME_MAIN]
   txDiffuse = frame_txDiffuse.png
   txNormal = frame_txNormal.png
   txMaps = frame_txMaps.png
   pbMetalness = 0, 1
   pbOcclusion = 0.2, 20.2

   [METAL_PAINT]
   ENABLE = 1
   MESHES = FRAME_MAIN
   ```

5. Press **Rescan** next to **Config → Visor → Design**.

> The alpha channel of `txMaps` and `pbOcclusion` belong together. If you change only one of them, either the metal loses its reflection or the lamps turn it white again.

For metal that is only partly metal (green below 255), use alpha = 255 − 0.96 × green.

### `[METAL_PAINT]` keys

| Key | Default | Range | Meaning |
|---|---|---|---|
| `ENABLE` | 1 | 0, 1 | 0 turns the pass off and keeps the settings. |
| `MESHES` | `FRAME_MAIN` | mesh names | Where it is drawn. Add wings here (see [Wings](#wings)). |
| `AMOUNT` | 1 | 0–4 | How strongly the metal map counts. |
| `GAIN` | 1 | 0–20 | Brightness of the reflection. |
| `SHARP` | 0.5 | 0–1 | 0 = satin, 1 = polished. |
| `CONTRAST` | 0.4 | 0–2 | Deeper dark and light parts in the reflection. |
| `FLOP` | 0.7 | 0–1 | How much the metal darkens towards the edges of the helmet. 0 = none. |
| `COAT` | 1 | 0–5 | Clear gloss on top, strongest at the edges. |
| `BASE` | 0.3 | 0–1 | How much of the flat paint stays where the sun does not reach. 1 = unchanged. |
| `SUN` | 0.3 | 0–20 | Extra shine in direct sun. |
| `GLITTER` | 1 | 0–1 | Strength of the glitter. 0 = all plain metal. |
| `SPREAD` | 0.3 | 0–1 | How far the grains tilt. More = flashes farther away from the reflections of the lamps. |
| `DEBUG` | 0 | 0, 1 | 1 shows the metal mask in magenta. |

## Glitter

Glitter is metal whose grains you paint yourself. RealVisor does not add grains: it finds the bright ones in your `txDiffuse` and gives each one its own tilt, so it flashes at its own angle.

1. Make the area metal, as above.
2. In `txDiffuse`, paint the grain: small bright specks on a darker tone of the same colour. Make each speck **at least 2 × 2 pixels**, clearly brighter than its surroundings, with no direction or lines in the pattern.
3. Keep `txNormal` smooth there. Noise in the normal map looks like rough asphalt, not like glitter.
4. Paint a `GLITTER_MASK`: a black image with white where the glitter is. It uses the UV layout of the shell; half the size (2048 × 1024 for a 4096 × 2048 shell) is enough. Leave smooth metal, outlines and small letters black.
5. Name it in the section of the mesh:

   ```ini
   [FRAME_MAIN]
   GLITTER_MASK = frame_glitter.png
   ```

Without a mask, all metal is drawn as smooth metal.

## Prism foil

<a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/prism_maps.jpg"><img src="../../images/prism_maps.jpg" width="900" alt="A part of a shell design with foil: colour, alpha and metal map"></a>

*The crown of `oscar_2025_austin`: the lines and the number are foil.*

1. **Colour.** Paint the foil very light grey in `txDiffuse` (about 240). Its colour tints the rainbow, so white gives the clearest one.
2. **Foil mask.** The mask is the **alpha of `txDiffuse`, inverted**: 0 = foil, 255 = no foil, values between = weaker. Everything that is not foil must be fully opaque (255).
3. **`txMaps` under the foil:** red 235 (nearly mirror gloss), green 255 (metal), blue 255, alpha 10. Set `pbOcclusion = 0.2, 20.2`, as for [metal](#metal).
4. **Turn it on:**

   ```ini
   [FRAME_MAIN]
   pbSmoothness = 0, 1
   pbMetalness = 0, 1
   pbOcclusion = 0.2, 20.2

   [PRISM]
   MODE = SHADER
   MESHES = FRAME_MAIN
   STRENGTH = 1.0
   SPACING = 590
   SOFTNESS = 1.0
   VARIATION = 1.0
   CELL = 12
   ```

   Add these lines to your texture lines in `[FRAME_MAIN]`. The `[PRISM]` values are those of `oscar_2025_austin`: broad, broken colours. The defaults below give rings closer to the sun's reflection.

5. Press **Rescan**.

Save the PNG with its alpha channel intact. Some editors throw away the colour of transparent pixels ("save colour values from transparent pixels" in GIMP): the foil then turns black.

### `[PRISM]` keys

| Key | Default | Range | Meaning |
|---|---|---|---|
| `MODE` | `TILE` | `SHADER`, `TILE`, `OFF` | **Write `SHADER`.** The colours then follow the light. `TILE` uses the fixed pattern of `txDetail` and `txNormalDetail`. `OFF` = plain silver. |
| `MESHES` | `FRAME_MAIN` | mesh names | Where it is drawn. |
| `STRENGTH` | 0.6 | 0–20 | Brightness of the rainbow in the sun. |
| `SPACING` | 1500 | 300–10000 | Line spacing of the foil in nm. Larger = tighter rings, closer to the sun's reflection. |
| `SOFTNESS` | 1.5 | 0.2–5 | Larger = paler and wider colours. |
| `VARIATION` | 0.25 | 0–0.9 | 0 = perfect rings, larger = bent and broken rings. Values above 0.9 count as 0.9. |
| `CELL` | 40 | 2–1000 | Size of that variation in mm. |
| `SPARKLE` | 0.5 | 0–1 | Fine grain in the foil. 0 = smooth. |
| `AMBIENT` | 1 | 0–20 | Rainbow from the sky, lamps and walls where the sun does not reach: shade, overcast, night. 0 = none. |
| `BASE` | 0.55 | 0–1 | Brightness of the silver in those places. 1 = unchanged, and it looks white under lamps. |
| `DEBUG` | 0 | 0, 1 | 1 shows the foil mask in magenta. |

## Wings

Metal, glitter and foil also work on a wing that has its own textures.

- The wing needs its own `txDiffuse`, and for metal its own `txMaps`, in its own `[WING_xxx]` section.
- The wing must have `BLEND = OPAQUE`. Give `txNormal` alpha 255.
- Add the wing to `MESHES` in `[METAL_PAINT]` or `[PRISM]`.
- The masks work as on the shell. Wings have no `pbOcclusion` step: keep alpha 255 in the wing's `txMaps`.

```ini
[WING_R04]
txDiffuse = wing_R04_txDiffuse.png
txNormal = wing_R04_txNormal.png
txMaps = wing_R04_txMaps.png
BLEND = OPAQUE
GLITTER_MASK = wing_R04_glitter.png

[METAL_PAINT]
MESHES = FRAME_MAIN, WING_R04
```

A see-through wing cannot carry these finishes. Metal of the shell behind a see-through wing can show in front of it.

## Raised lines

If a raised line looks pressed in on the shell, invert the **red** channel of `txNormal`. The reflection inside the visor reads the normal the other way: save the version before the change as a second file and name it as `OPTICS_NORMAL` in `[FRAME_MAIN]`.

## If it does not look right

| You see | Check |
|---|---|
| No change at all | The section name (`[METAL_PAINT]`, not `[METAL]`: that one is a screw group), the mask, and **Rescan**. Set `DEBUG = 1` to see the mask. |
| The whole shell is foil | The alpha of `txDiffuse` is not 255 outside the foil. |
| The foil is plain silver, or shows fixed dots | `MODE = SHADER` is missing. |
| Metal or foil is flat white at night | `txMaps` alpha and `pbOcclusion` (step 3 of [Metal](#metal)). |
| Metal is too dark | More `BASE` or `GAIN`, less `FLOP`. |
| Glitter does not flash | The specks are too small or too weak, or the `GLITTER_MASK` is black there. |
| The surface looks like asphalt | Noise in `txNormal`. |
| The wing does not change | `BLEND = OPAQUE`, its own textures, and its name in `MESHES`. |

## Limits

- The colours of metal and foil come from the sun or moon and from CSP's reflections. How well lamps show depends on your CSP reflection settings.
- The reflection inside the visor shows the shell without the rainbow and without the flashes.
