# Interior fabric

The fabric is the lining inside the helmet: the cheek and chin pads and the padding around the opening. You see it through the visor from outside, and in the reflection inside the visor. A [visor profile](visor-profile.md) can give it another weave and another colour. For most designs, three lines in `visor_profile.ini` are enough, with no textures.

## Quick start

1. Open `visor_profile.ini` in your profile folder.
2. Add this section, or change it if it is there:

   ```ini
   [FABRIC]
   TEMPLATE = corduroy
   COLOR = #774C16
   ```

3. Press **Rescan** next to **Config → Visor → Design**.

Write `[FABRIC]` as a section of its own, after the last key of the section before it. A key belongs to the section above it, so a `[FABRIC]` line in the middle of `[FRAME_MAIN]` takes the shell's remaining keys away from it.

## Templates

<a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/fabric_templates.jpg"><img src="../../images/fabric_templates.jpg" width="900" alt="The eight fabric templates at the same scale"></a>

*Each square is 40 mm wide, at the template's own scale and in the same colour. Preview made from the shipped textures, not a game screenshot.*

| `TEMPLATE` | Fabric | Tile size at its own scale | `detailUVMultiplier` |
|---|---|---|---|
| `jersey` | thin knit, like a flame-resistant liner | 44 mm | 17.0 |
| `suede` | suede, alcantara | 44 mm | 16.9 |
| `velour` | short pile with a soft sheen | 44 mm | 16.7 |
| `corduroy` | ribs, 2.2 mm apart | 43 mm | 17.2 |
| `denim` | jeans twill | 42 mm | 17.5 |
| `fleece` | soft polar fleece | 34 mm | 22 |
| `terry` | looped towel cloth | 44 mm | 16.9 |
| `waffle` | grid of small hollows, about 4 × 5 mm | 28 mm | 26 |

The names are not case sensitive. A profile without a `TEMPLATE` uses the common fabric in `texture/PROFILE/fabric_material.ini`: velour with a finer weave (`detailUVMultiplier = 52`).

Ribs and grids run up and down on the pads, and front to back on the chin pads, so the left and right sides mirror each other. The diagonal of denim is the exception: it leans the same way on both sides, as on real cloth.

## Colour

- `COLOR = #RRGGBB` or `COLOR = r, g, b` sets one flat colour. The weave only shades it, so the colour keeps its hue.
- Without `COLOR` and `txDiffuse`, a profile with a `TEMPLATE` gets that template's own colour.
- For several colours or a logo, use a [colour map](#colour-map-areas-and-logos) instead.

## Weave size and depth

| Key | Meaning |
|---|---|
| `detailUVMultiplier` | Weave size. A **larger number makes a finer weave**. One tile is 740 mm ÷ this number. |
| `detailNormalBlend` | Depth of the relief. 0 = flat; the templates use 1 to 2. |

The visor camera is close to the fabric, so a weave at its true size can look coarse. The shipped designs use 37 for denim and 52 for velour. Very large numbers shrink the weave until its pattern is gone and only a fine texture is left. That can be a look of its own: the default design uses `waffle` at 423 for it.

## Colour map: areas and logos

Use `txDiffuse` to paint each pad in its own colour or to add a logo:

```ini
[FABRIC]
TEMPLATE = jersey
txDiffuse = fabric_txDiffuse.png
detailUVMultiplier = 55
```

1. Save [the layout below](../../images/fabric_uv_layout.png) (2048 × 2048) and use it as a guide layer.
2. Paint **flat colours** over the parts. The weave comes from the template, so do not paint threads or shading.
3. Let each colour run about 8 pixels past the edge of its part, so no gap shows at the seams.
4. Save it as a PNG in your profile folder.

<a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/fabric_uv_layout.png"><img src="../../images/fabric_uv_layout.png" width="700" alt="The BODY_FABRIC_TRACE UV layout with the name of each part"></a>

*L and R are the driver's left and right.*

When a `txDiffuse` is set, it replaces `COLOR`.

> **Fabric textures made for 0.12.0 or older:** the layout of the fabric changed in 0.13.0. Repaint them on the layout above. Profiles that only use `COLOR` need no change.

## More control

These keys replace the values of the template. The template values are in `texture/PROFILE/fabric_templates.ini`.

| Key | Meaning |
|---|---|
| `pbSmoothness` | Gloss, as two equal numbers, for example `0.2, 0.2`. Cloth is usually 0.1 to 0.35. |
| `pbReflectance` | Strength of the soft shine at grazing angles, as two equal numbers. |
| `pbClothSheenColor` | Colour of that shine: r, g, b from 0 to 1. |
| `pbClothSubsurfaceColor` | Colour of the light that passes through the fibres: r, g, b from 0 to 1. |
| `txDetail`, `txNormalDetail` | Your own tile instead of the template's. |

To use a fabric you baked yourself, give `txNormal` or `txMaps` and leave out `TEMPLATE`: the maps are then used as they are, without a tile. See [Textures](textures.md#fabric-fabric--body_fabric_trace-uv).

## If it does not look right

| You see | Check |
|---|---|
| The common velour instead of your template | The spelling of the `TEMPLATE` name. |
| No visible pattern | `detailUVMultiplier` is very large, or `detailNormalBlend` is 0. |
| Colours on the wrong pads | The texture uses the layout of 0.12.0 or older. |
| The shell lost its glitter or metal | `[FABRIC]` was written in the middle of `[FRAME_MAIN]`. Move it after the last shell key. |
