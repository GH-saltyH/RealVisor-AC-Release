# Textures

This page lists every texture a [visor profile](visor-profile.md) can bring: its size, its UV layout and what each channel (R, G, B, A) means. The shipped profile `visors/saltyH_newNormal2026/` has a working example of each texture. Use those files as templates.

## General rules

- **Format:** PNG, 8 bits per channel, RGBA. Any format CSP can load (such as DDS) also works.
- **Colour (diffuse) maps** are sRGB, the way you paint them. All **data maps** (gloss, metal, masks, normals, distances) are linear values: 0 = 0.0, 255 = 1.0.
- **Size:** keep the shipped aspect ratio. A larger or smaller texture with the same aspect works, but the UV layout must stay the same.
- **Normal maps** are tangent-space normals with the same green direction as the shipped files (Blender's convention). If your bumps look inverted in game, flip the green channel.
- "1 − roughness" means gloss: paint a roughness map in your tool, then invert it.

In the tables below, *shipped* is the value or range in the default profile.

## Band (`[BAND]`) — GLASS_EXT UV, 4:1 (2048 × 512)

The band textures cover the whole outer glass of the visor: the band and the clear part. The band is the opaque print. Everywhere else is glass.

### `EXT_DIFFUSE_CLEAR` and `EXT_DIFFUSE`

| Channel | Meaning | Shipped |
|---|---|---|
| RGB | Band print colour. On the glass part, keep it near black. | band ≈ 90 / 255 grey, glass ≈ 5 |
| A | Opacity. Band = 1 (255). Glass = the opacity of the plain glass layer. | band 253, glass 24 (`_CLEAR`) / 101 (`EXT_DIFFUSE`) |

- `EXT_DIFFUSE_CLEAR` is drawn when RealVisor's optics are on. RealVisor draws the tint itself, so the glass must be almost clear: keep its alpha low, about 0–30.
- `EXT_DIFFUSE` is drawn when the optics are off, as a plain tinted game visor. Here the glass can be darker, with an alpha of about 100.

### `BAND_SDF`

The band shape as a **signed distance**. RealVisor finds the band edge at sub-pixel accuracy from this, so the edge stays clean when you look at the visor up close and from far away.

| Channel | Meaning | Shipped |
|---|---|---|
| RGB | Band print colour (as in `EXT_DIFFUSE_CLEAR`). | |
| A | 0.5 + signed distance ÷ 12 texels. The edge is at 0.5 (128). Inside the band the value rises above 0.5 (1.0 at 6 texels in); outside it falls below 0.5 (0 at 6 texels out). | band 245 on average, glass 2 |

To make it from a black-and-white band mask (white = band):

1. Draw the mask at 4× size, so 8192 × 2048, and smooth its edge by about 1.5 texels.
2. Compute the distance to the edge in texels, measured at the final size: positive inside the band, negative outside.
3. Store `clamp(0.5 + distance / 12, 0, 1)` in alpha, then scale down to 2048 × 512.

Any image tool or script that makes signed distance fields can do this. A hard mask (only 0 and 255) still works, but its edge is jagged.

### `BAND`

| Channel | Meaning |
|---|---|
| RGB | Band print colour. |
| A | Band mask: 1 = band, 0 = glass. |

`BAND` is used only when the signed-distance band is turned off. Ship it so that the profile also looks right in that case.

### `EXT_MAPS`

The band material. The outer glass uses a Blinn-Phong shader, so these channels are not the same as the PBR maps below.

| Channel | Meaning | Shipped (band / glass) |
|---|---|---|
| R | Specular strength. | 61 / 101 |
| G | Gloss (highlight sharpness). | 159 / 255 |
| B | Reflection (environment) strength. | 41 / 63 |
| A | 1 | 255 |

### `EXT_NORMAL`

| Channel | Meaning |
|---|---|
| RGB | Tangent normal of the band print: embossing, stitching, the edge of the sticker. Flat = 128, 128, 255. |
| A | 1 |

### `RAIN_MASK`

**Rain UV, 4:1 (4096 × 1024). This is not the GLASS_EXT layout.**

RealVisor's rain runs on its own map of the visor. This file tells the rain where the band is, so drops on the band show the print under them and drops on the glass show what is behind.

| Channel | Meaning |
|---|---|
| RGB | Surface normal of the visor in the rain map. **Copy it unchanged from the shipped file.** |
| A | 0 = not visor. 255 (1.0) = glass. 191 (0.75) = band. Values between 0.875 and 1.0 count as glass, and values between 0.5 and 0.875 count as band. |

The rain map has a different layout from the band textures, so the band has to be moved into it. The easiest way is to edit the alpha of the shipped file. Its alpha already shows the default band. Paint your band at 191, and fill the rest of the visor with 255. Leave the 0 area as it is.

If you leave `RAIN_MASK` out, the rain treats the whole visor as glass. Everything else still works.

### `band_preview.png`

This file is not read by RealVisor. In the shipped profile it is a preview sheet of the band textures. You can leave it out.

## Shell (`[FRAME_MAIN]`) — FRAME_MAIN UV, 2:1 (2048 × 1024)

The shell uses CSP's clear-coat PBR shader. The base layer is a rough paint. A clear coat on top gives the reflection.

### `txDiffuse`

| Channel | Meaning | Shipped |
|---|---|---|
| RGB | Paint colour. On metal, this is the colour of the reflection. | |
| A | 1. With `[PRISM]`: 0 = hologram foil. | 255 |

### `txNormal`

| Channel | Meaning |
|---|---|
| RGB | Tangent normal. It is used by both the base and the coat. |

### `txMaps`

| Channel | Meaning | Shipped |
|---|---|---|
| R | Coat gloss (1 − roughness), mapped through `pbClearCoatSmoothness`. | 0.90–0.95 |
| G | Metal, mapped through `pbMetalness`. | mostly 0, up to 0.90 |
| B | Reflectance select: 0 → `pbReflectance` x, 1 → y. Use 0 for holes and vents (black, no coat reflection). | mostly 1 |
| A | Occlusion: 1 = open, 0.2 in holes. Metal and foil use other values together with `pbOcclusion`, see [Metal](metal-and-prism.md#metal). | 0.2–1 |

The coat reflection is set by `pbClearCoatF0` in the profile. See [Visor profile](visor-profile.md#frame_main--the-helmet-shell-around-the-visor).

### `GLITTER_MASK` — 2:1, half size is enough

White = painted glitter, black = smooth metal or paint. Read only where the metal map is white. See [Glitter](metal-and-prism.md#glitter).

### `OPTICS_MAPS` — 2:1 (1024 × 512)

This map sets how the shell looks in the **reflection inside the visor**. That reflection is drawn with a simpler model, so it has its own small map.

| Channel | Meaning | Shipped |
|---|---|---|
| R | Specular strength. | 0.87 on average, 0 in holes |
| G | Gloss. | same as R |
| B, A | 1 | 255 |

## Wings (`[WING]`, `[WING_xxx]`)

The wings use the `nePBR_MultiMap_NMDetail` shader. Each wing has its own UV layout, so a texture fits only the wing it was made for:

| Wing | Layout | Shipped |
|---|---|---|
| `WING_R02`, `WING_R02b` | 2:1, the same layout for both | `wing_R02_*.png`, 2048 × 1024 |
| `WING_R01`, `WING_R03`, `WING_R04`, `WING_F01` | 2:1, each its own | `WING_R03` in `oscar_2025_austin`, `WING_R04` in `ocon_2026_miami` |
| `WING_TOP01`, `WING_TOP02`, `WING_TOP03`, `WING_TOPSIDE` | square, each its own | (common flat normal) |

### `txDiffuse`

| Channel | Meaning |
|---|---|
| RGB | Paint × opacity (premultiplied). For an opaque wing, this is just the paint. |
| A | Opacity. |

### `txNormal`

| Channel | Meaning |
|---|---|
| RGB | Tangent normal. |
| A | **The opacity the shader actually draws.** For a clear wing, this is low (the common clear wing uses 0.063). For a painted wing, use 1. |

### `txMaps`

| Channel | Meaning |
|---|---|
| R | Gloss (1 − roughness), mapped through `pbSmoothness`. |
| G | Metal, mapped through `pbMetalness`. |
| B | 1 (selects `pbReflectance` y). |
| A | 1 |

A fully painted wing should use alpha 255 in all three files and set `BLEND = OPAQUE`, as `WING_R02` does in the shipped profile.

## Screws, buttons and camera (part groups)

The parts use the `nePBR_MultiMap_NMDetail` shader, and the camera uses its clear-coat variant. The common textures are in `texture/PROFILE/PARTS/` (256 to 1024 px square). The shipped profile replaces only the two screw diffuses.

### `txDiffuse`

| Channel | Meaning |
|---|---|
| RGB | Base colour. On metal, this is the reflection colour. |
| A | Tint mask: where it is black, the part is darkened by `TINT` (colour and reflection). 1 = not tinted. |

### `txMaps`

| Channel | Meaning |
|---|---|
| R | Gloss (1 − roughness), mapped through `pbSmoothness`. |
| G | Metal, mapped through `pbMetalness`. |
| B | Reflectance select. The baked tint also lives here: lower = less reflection. |
| A | 1. On `BUTTON_CLIP`: occlusion (1 = open sky, 0 = hidden by the shell). |

### `txNormal`

| Channel | Meaning |
|---|---|
| RGB | Tangent normal. |

A part without a texture can use `COLOR`, plus `TINT_MASK` (RGB, white = no tint, in the mesh's own UV).

## Fabric (`[FABRIC]`) — BODY_FABRIC_TRACE UV

Most profiles need no fabric texture: a built-in template gives the weave (see [Interior fabric](fabric.md)). Use `txDiffuse` for areas and logos. The [layout picture](../../images/fabric_uv_layout.png) names each part; it changed in 0.13.0. The common colour map is `texture/PROFILE/FABRIC/fabric_txDiffuse.png`, 2048 × 2048.

| Texture | Channel | Meaning |
|---|---|---|
| `txDiffuse` | RGB | Fabric colour. |
| | A | 1. With a template the weave is drawn whatever the alpha is. |
| `txNormal` | RGB | Tangent normal. |
| `txMaps` | R | Gloss (1 − roughness), mapped through `pbSmoothness`. |
| | G | Metal. |
| | B, A | 1 |

## Checklist for a new design

1. Copy the shipped profile folder.
2. Repaint `band_ext_diffuse_clear.png` and `band_ext_diffuse.png` (RGB and band alpha).
3. Make `band_txBand_sdf.png` and `band_txBand.png` from the same band shape.
4. Edit the alpha of `band_rain_mask.png` to match, or remove its line from the ini.
5. Repaint `frame_txDiffuse.png`. Keep `frame_txMaps.png` and `frame_optMaps.png` unless your holes or gloss change.
6. Repaint `wing_R02_txDiffuse.png`, or hide `WING_R02` in `[MESHES] HIDE`.
7. Rename `NAME` in `[PROFILE]`, set `[TINT]`, press **Rescan** next to **Design** and pick the profile. Restart the session to see images you changed under the same file name.
