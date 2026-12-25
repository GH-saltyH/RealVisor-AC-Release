# Visor profile reference

A **visor profile** is a folder that changes how the visor looks. It can change the band, the shell (frame), the wings, the screws and buttons, the fabric inside the helmet and the default tint. Each profile shows up in **Config → Visor → Design**.

This page covers the folder layout and every key in `visor_profile.ini`. For the tint keys, see [Tint values](tint-spec.md). For what each texture must contain, see [Textures](textures.md). For the fabric templates, see [Interior fabric](fabric.md). For metal, glitter and hologram foil, see [Metal, glitter and prism foil](metal-and-prism.md).

## Quick start: make your own profile

1. Open `apps/lua/realvisor/visors/`.
2. Copy the folder `saltyH_newNormal2026` and give the copy a new name, for example `my_visor_2027`. Use letters, digits and `_` only.
3. In the copy, open `visor_profile.ini` and change `NAME` under `[PROFILE]`.
4. Repaint the textures in the copy. Keep the file names, the size and the UV layout: the shipped textures are your templates.
5. Press **Rescan** next to **Config → Visor → Design** (or restart the session), then pick your profile in the list.

The shipped profile was made from the same files you now have. Anything you leave out falls back to the common look (see [Fallbacks](#fallbacks)).

## Folder layout

```
apps/lua/realvisor/
  visors/
    my_visor_2027/            one folder = one profile
      visor_profile.ini       required: a folder without it is not listed
      band_*.png              band textures          ([BAND])
      frame_*.png             shell textures         ([FRAME_MAIN])
      wing_*.png              wing textures          ([WING], [WING_xxx])
      parts_*.png             screw / button textures ([SCREW_ANCHOR], ...)
  texture/PROFILE/            the common materials every profile starts from (do not edit for a single profile)
    frame_material.ini        shell shader and constants, the default profile
    wing_material.ini         wing shader, default hidden meshes
    parts_material.ini        screws, buttons, camera
    fabric_material.ini       interior fabric
```

The file names inside a profile are free: the ini points to them. The names above are only a convention.

## File rules

- An ini file has `[SECTION]` lines and `KEY = value` lines. Section names are not case sensitive. Key names are case sensitive: write them as shown here.
- `;` starts a comment. A comment can also follow a value after a space: `txDiffuse = a.png ; my note`.
- **Paths** are relative to the profile folder. A path that starts with `/` is relative to the app folder (`apps/lua/realvisor/`). For example, `/texture/PROFILE/white_detail.png` reuses a common file.
- A key that is missing, empty, or names a file that does not exist keeps the common or built-in value. A typo does not break the visor; the part just keeps its common look.
- Colours as numbers take `r, g, b` from 0 to 1, or from 0 to 255 (a value above 1 means the 0–255 scale).

## Sections

### `[PROFILE]`

| Key | Value | Meaning |
|---|---|---|
| `NAME` | text | The name in the Design list. Missing: the folder name with `_` shown as spaces. |

The list is sorted by name.

### `[TINT]`

This section sets the default tint of the profile: `DEFAULT`, `SUNNY` and `NOT_SUNNY`. See [Tint values](tint-spec.md).

### `[BAND]` — the printed band and the outer glass

The band is the opaque print across the top of the visor, usually with sponsor logos. All band files share the **GLASS_EXT UV layout** (2048 × 512 in the shipped profile).

| Key | Used for |
|---|---|
| `EXT_DIFFUSE_CLEAR` | The outer glass colour when RealVisor draws the visor (the normal case). The glass part must be almost transparent; RealVisor adds the tint itself. |
| `EXT_DIFFUSE` | The outer glass colour when RealVisor's optics are off (the plain game visor). The glass part can carry a dark tint here. |
| `BAND_SDF` | The band shape as a signed distance, for a clean edge at any distance. Used by the optics, the outside tint and the rain refraction. |
| `BAND` | The band shape as a plain mask. Used only when the signed-distance band is turned off. |
| `EXT_MAPS` | The band material: specular, gloss and reflection. |
| `EXT_NORMAL` | The band surface normal, such as embossed print or stitching. |
| `RAIN_MASK` | The band on the rain surface. Drops on the band sit on an opaque print, and drops on the glass show what is behind. This file is in the **rain UV**, not the GLASS_EXT UV (see [Textures](textures.md#rain_mask)). |

### `[FRAME_MAIN]` — the helmet shell around the visor

All shell files share the **FRAME_MAIN UV layout** (2048 × 1024 in the shipped profile). The shell uses CSP's clear-coat shader (`nePBR_MultiMap_NMDetail_ClearCoat`). The shader and its constants are common to all profiles (`texture/PROFILE/frame_material.ini`), so your textures make the difference.

| Key | Used for |
|---|---|
| `txDiffuse` | Paint colour. |
| `txNormal` | Surface normal (base and coat). |
| `txMaps` | Coat gloss, metal, reflectance and occlusion. |
| `OPTICS_MAPS` | How the shell looks in the reflection inside the visor: specular and gloss. |
| `OPTICS_NORMAL` | The normal for that reflection. Missing: `txNormal`. |
| `GLITTER_MASK` | White where the metal is glitter. See [Metal, glitter and prism foil](metal-and-prism.md#glitter). |
| *shader property* | Any shader property, such as `pbSmoothness = 0, 1`, `pbClearCoatF0 = 0.166` or `ksDiffuse = 1`. It replaces the common value for this profile only. |

Useful properties (the values are the shipped profile's):

| Property | Shipped | Meaning |
|---|---|---|
| `pbClearCoatF0` | 0.166 | Coat reflection strength. This is not the physical 0.04: the shader applies the coat Fresnel twice, so you see about F0². The common value is 0.246. |
| `pbClearCoatSmoothness` | 1, 1 | Coat gloss range: `txMaps` R maps from x to y. |
| `pbClearCoatIntensity` | 1 | Coat weight. |
| `pbSmoothness` | 0, 1 | Base gloss range. |
| `pbReflectance` | 0.04, 0.059 | Base reflectance range, selected by `txMaps` B. |
| `pbMetalness` | 0, 1 | Metal range: `txMaps` G maps from x to y. |
| `ksDiffuse` | 1 | Diffuse brightness. |
| `pbOcclusion` | (common: 0, 1) | How `txMaps` A dims the reflection. Metal and foil use `0.2, 20.2`, see [Metal](metal-and-prism.md#metal). |

### `[METAL_PAINT]` and `[PRISM]` — metal, glitter and hologram foil

`[METAL_PAINT]` makes the metal parts of the shell and of opaque wings reflect in their own colour, with flashing glitter where the design has it. `[PRISM]` draws hologram foil whose rainbow follows the light. The masks, every key and examples are in [Metal, glitter and prism foil](metal-and-prism.md).

### `[MESHES]` — show and hide parts of the visor model

| Key | Value | Meaning |
|---|---|---|
| `HIDE` | mesh names, separated by `,` or `\|` | The meshes to hide. This list **replaces** the common list, so write the whole list. `HIDE =` with nothing after it shows every mesh. |
| `SHOW` | mesh names | Meshes to show although a list hides them. `SHOW` wins over `HIDE`, so most profiles need only this key. |

The common list hides every wing except `WING_TOPSIDE`, and all buttons and the clip. `FRAME_MAIN_PATCHES` (small covers for gaps in the shell) stays hidden unless `SHOW` names it. For example: `SHOW = WING_F01, WING_R04, WING_TOP03, BUTTON_METAL_T02, BUTTON_BODY02, BUTTON_CLIP`.

Mesh names of the visor model:

| Group | Meshes |
|---|---|
| Wings (side and top fins) | `WING_R01`, `WING_R02`, `WING_R02b`, `WING_R03`, `WING_R04`, `WING_F01`, `WING_TOP01`, `WING_TOP02`, `WING_TOP03`, `WING_TOPSIDE` |
| Screws | `SCREW_BLACK` (pivot), `SCREW_BACK_BODY` (lock), `SCREW_METAL_S01`, `SCREW_METAL_S02`, `SCREW_METAL_R01`, `SCREW_METAL_R02` |
| Buttons and clip | `BUTTON_CLIP`, `BUTTON_BODY01`, `BUTTON_BODY02`, `BUTTON_METAL_T01`, `BUTTON_METAL_T02` |
| Camera | `CAM` |

### `[WING]` and `[WING_xxx]` — the fins

`[WING]` sets all wings; `[WING_R02]` (or any wing mesh name) sets one wing. One-wing keys win over all-wing keys. The wings use CSP's `nePBR_MultiMap_NMDetail` shader.

| Key | Value | Meaning |
|---|---|---|
| `txDiffuse` | file | Paint × opacity (premultiplied colour); alpha = opacity. |
| `txNormal` | file | Normal; **alpha = the shader's output opacity**. |
| `txMaps` | file | R gloss, G metal, B = 1, A = 1. |
| `BLEND` | `PREMULTIPLIED` (common) or `OPAQUE` | `OPAQUE` draws the wing as a solid part with depth. Use it for a fully painted wing; rain on the shell is drawn on it too. |
| `COLOR` | r, g, b[, opacity] | One colour instead of the textures. |
| `GLOSS` | 0–1 | With `COLOR`: 1 − coat roughness. |
| `METAL` | 0–1 | With `COLOR`: metalness. |
| *shader property* | values | For example `pbSmoothness = 0, 0.9995` or `pbReflectance = 0.04, 0.187`. |

Each wing has its own UV layout, so a texture must match its mesh:

| Wing | UV layout |
|---|---|
| `WING_R02`, `WING_R02b` | 2:1, the same layout for both (2048 × 1024 in the shipped profile) |
| `WING_R01`, `WING_R03`, `WING_R04`, `WING_F01` | 2:1, each its own layout |
| `WING_TOP01`, `WING_TOP02`, `WING_TOP03`, `WING_TOPSIDE` | square, each its own layout |

### Screws, buttons and the camera: `[SCREW_ANCHOR]`, `[SCREW_LOCK]`, `[BUTTON_CLIP]`, `[METAL]`, `[METAL_RIM]`, `[WASHER]`, `[CAM]`, `[CAM_COVER]`

These are **part groups**. A section with a group name changes the whole group; a section with a mesh name (for example `[SCREW_METAL_S01]`) changes one mesh. The common values are in `texture/PROFILE/parts_material.ini`.

| Key | Value | Meaning |
|---|---|---|
| `txDiffuse`, `txNormal`, `txMaps` | file, or `r, g, b[, a]` | A texture, or one flat value for the slot. |
| `COLOR` | r, g, b | Flat base colour instead of the diffuse file. On metal, this is the reflection colour. |
| `TINT` | 0–1 | How much the tint mask darkens the part (like Blender's coat tint). |
| `TINT_MASK` | file | The tint mask of a colour-only part (white = no tint). |
| `ALPHA` | 0–1 | Opacity for parts drawn as transparent, such as the camera lens. |
| `SHADER` | CSP shader name | Another shader for this group or mesh. |
| `MESHES` | mesh names | (group only) the meshes in the group. |
| `ENABLE` | `0` | Keep the original model material. |
| `OPTICS_SPECULAR`, `OPTICS_EXP`, `OPTICS_MAPS` | number, number, file | (`CAM` only) how the part looks in the reflection inside the visor. |
| *shader property* | values | For example `pbSmoothness = 0.8, 0.8`. |

The order of precedence, lowest first: the common `[PARTS]`, the common group, the common mesh, the profile group, then the profile mesh.

### `[FABRIC]` — the fabric inside the helmet

The fabric is the lining you see through the visor and in its reflection. All fabric textures use the **BODY_FABRIC_TRACE UV layout**. The common fabric is in `texture/PROFILE/fabric_material.ini`: a built-in template (velour) and a grey colour map. Profile keys replace the common ones key by key, so a profile that only wants another colour needs one line, `COLOR`.

| Key | Value | Meaning |
|---|---|---|
| `TEMPLATE` | name | A built-in fabric instead of the common one: `jersey`, `suede`, `velour`, `corduroy`, `denim`, `fleece`, `terry` or `waffle`. No textures needed. |
| `COLOR` | `#RRGGBB` or r, g, b | One flat colour instead of the common colour map. |
| `txDiffuse` | file | Colour map for areas and logos, instead of `COLOR`. Paint flat colours: the weave comes from the template. |
| `txNormal` | file | Normal. With your own `txNormal` or `txMaps` and no `TEMPLATE`, your maps are used as they are, without the built-in weave. |
| `txMaps` | file | R gloss, G metal, B = A = 1. |
| `txDetail`, `txNormalDetail` | file | Tiled detail colour and normal. `detailUVMultiplier` sets the tiling. |
| `COMMON` | `0` | Drop the common fabric and use the plain cloth look. |
| *shader property* | values | A `nePBR_MultiMap_Cloth` property, for example `pbClothSheenColor = 1, 0.9, 0.8`. |

See [Interior fabric](fabric.md) for pictures of the templates, the painting layout and examples. The shortest fabric is a template and a colour:

```ini
[FABRIC]
TEMPLATE = suede
COLOR = #C2C2C2
```

- Without `COLOR`, a template has its own colour.
- `detailUVMultiplier` makes the weave finer (larger number) or coarser, `detailNormalBlend` sets the depth. The values of each template are in `texture/PROFILE/fabric_templates.ini`.

## Fallbacks

| You leave out | You get |
|---|---|
| a key or a file | the common value for that slot |
| a whole section | the common look of that part |
| `[TINT]` | the common tints: Clear tone (blue), and Iridium blue when sunny |
| the profile folder | the default profile (if a stored choice is missing, RealVisor falls back to it) |

## Tips

- Keep the shipped texture **size and aspect** for each slot. The UV layouts are fixed by the visor model.
- Work from the shipped textures as templates: the band, the shell and the R02 wing are already in the right layout.
- RealVisor reads the profile list when the app starts. After you add a folder or change an ini value, press **Rescan** next to **Design**: it reads the list, every `visor_profile.ini` and the common files in `texture/PROFILE/` again, and redraws the visor at once. An image that you changed but kept under the same file name may stay cached; restart the session to see it, or save it under a new name while you work.
- If something does not change, check the path. A file that does not exist is skipped without an error.
- To share your profile, share **your own folder only**. Do not include RealVisor's files (see the license).
