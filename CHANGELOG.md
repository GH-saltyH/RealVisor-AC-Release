# Changelog

All notable changes to RealVisor releases. Versions follow the app's `manifest.ini`.

## 0.14.0-preview4 — 2027-01-02

**Preview release.** It needs **CSP 0.3.2-preview76 (build 4382) or newer**. With an older CSP, stay on 0.13.3.

### New, still in development: please try them and tell us what you think

- **Flowing water (preview).** A new model of the water on the visor. Hits spread, tear and draw back. Drops join, run with the air and leave tails. Steady spray closes into a film, which opens into drops and mist again when the spray thins. It is on by default. **Config → Rain → Water on the visor → Classic drops** brings the old water back.
- **Water map resolution.** How fine the flowing water is: **Very low**, **Low** (default) or **Medium**. In heavy rain on an RTX 3070, it adds this much GPU time compared with Classic drops: about 4.5 ms on Medium, under 2 ms on Low, and nearly nothing on Very low. Nothing is added while the visor is dry.
- **Spray drops (preview).** Drops from the cars ahead and from the rain fly toward you and shatter on the bodywork. **Config → Rain**: Off / Low / Med / High. The levels change the spray only. Open cars only. They are drawn in the F6 and free cameras too.
- **Water paths (preview).** On a worn visor, steady spray turns into a film of running water. A new visor keeps its drops.
- **Wear and tear-off.** Move the **Wear** slider to see a worn visor at once. **Tear off** takes the outer film off with its water and wear. You can assign a key for it in the **Binding** tab.
- **Only on my car.** When you watch another car, RealVisor is off there and that car shows its own helmet. Off by default.
- **See when the shaders are ready.** While the game compiles RealVisor's shaders, a message on the screen and the app window show how many are ready, the time so far and what is still missing. One shader can take more than a minute, so the number can stand still for a while.

### Changed

- **Less mist.** The mist no longer glows with the light of the sky, and it covers less of the visor at most.
- **Small drops of steady spray join** into fewer, larger drops instead of a white layer.
- **The VRC Formula Alpha 2026 (CSP version) and the Ferrari SF70H are tuned.** The Ferrari is the first original Kunos car. The VRC car comes with its own F6 camera corrections for several skins.
- **Skins start with a fitting helmet design.** Several driver skins of the tuned 2026 F1 cars and the VRC car now pick their design by themselves. A design you pick yourself stays.
- **New default values.** Cars that are not tuned now start with the camera and visor values of the VRC Formula Alpha 2026. RealVisor asks once whether to use them.

### Fixed

- **The rim of the visor stays sharp.** It could blur as a whole when there was water on the visor.
- **Drops and mist keep clean edges** in the out-of-focus blur. 0.14.0-preview3 left fragments around the drops.
- **F6 camera corrections of your own car** came back wrong after you watched another car. On other cars, pitch, yaw, roll and FOV now work. CSP does not let an app move the position of their F6 cameras.
- **F6 camera corrections on cars that move their own F6 cameras** (VRC Formula Alpha 2026 CSP) were lost right away. They now stay on, together with the movement the car adds.
- **F6 camera corrections are kept for each skin.** Skins can bring their own camera mesh, which then blocks the view at another place. A skin without own values uses those of the car; the first change gives it its own. **Copy to the car** makes them the values of every skin without own ones.
- **The inner reflection is kept** when you come back from an outside camera.

### Known limits

- The first start after the update takes longer, because the shaders are compiled again. The visor can stay without water until that is done.
- Changing **Water on the visor** or the **Water map resolution** empties the visor.
- On **Low** and **Very low**, the smallest drops are a little wider and the film is smoother.
- Not checked in this version: night races in the rain with strong headlights, tunnels, and VR.
- The other limits of 0.14.0-preview3 still apply.

## 0.14.0-preview3 — 2026-12-28

**Preview release.** It needs **CSP 0.3.2-preview76 (build 4382) or newer**. With an older CSP, stay on 0.13.3.

### New

- **Shortcut keys.** The new **Binding** tab assigns keys, wheel buttons or gamepad buttons: RealVisor on / off, the visor tint, and the Transform profile. Nothing is assigned by default.
- **Auto (weather) is now one of the tint choices,** next to two new ones: **Sunny** and **Not sunny** draw the design's tints whatever the weather is.
- **The visor design is kept per car and skin,** like the tint. A car or skin without its own choice uses the last design you picked.

### Changed

- **Spray behind other cars is steadier and reaches further.** Before, it came in bursts with dry gaps. Now each car ahead throws its own spray, and it still reaches you from about 100 m behind.
- **Heavy drops gather water.** At lower speeds, a heavy drop of spray collects the small drops around it into one large drop. At high speed the airflow still breaks it up. Wiped lanes fill with fine drops again.
- **New impact splashes.** Drops that hit the visor break into soft, separate pieces of water instead of a jagged ring. Small impacts stay small.
- **Drops fit their surroundings better.** Their edges are no longer too bright in front of dark parts, and trails have a smoother profile.
- **Drizzle and light rain put less water on the visor.** They were almost as wet as normal rain.
- **At night, track lights light the reflected face** from the side they are on. The reflected fabric and balaclava now match the look of the real ones.
- **Some GPU costs are lower:** about 0.2 ms with water on the visor, 0.15 ms with a dry visor, and 0.08 ms in cars with a windscreen. Each was measured on its own, on an RTX 3070. The new rain effects have their own cost, so this is not the total difference from preview2.
- If you used Auto together with a tint of your own, that mix is gone: Auto always draws the design's tints, and a tint you choose is drawn in any weather. With Auto on, your choice becomes **Auto (weather)** after the update.
- New default values, including cameras and visor positions of the tuned cars. RealVisor asks once whether to use them.

### Fixed

- **Extra FX TAA without an upscaler** no longer freezes, distorts or darkens the picture until it is black. It is still not recommended: the drops can sparkle heavily.
- **MSAA** no longer freezes or distorts the picture. MSAA is still not supported: the visor is not drawn while it is on, and the app's top line says why.

### Known limits

- The first start after the update takes longer, because the shaders are compiled again. The visor can stay without water until that is done.
- **Depth of field looks stronger and grainier at a low internal resolution.** The blur is set in pixels of the internal resolution, so the same value covers more of the picture at 1920 × 1080 with DLSS than at a higher resolution. Lower **Depth of field** if the drops look too blurred.
- Not checked in this version: night races in the rain, cars with a windscreen other than the Porsche 992 GT3 R, and VR.
- The limits of 0.14.0-preview1 still apply, except the known issue in closed cars.

## 0.14.0-preview2 — 2026-12-27

**Preview release.** It needs **CSP 0.3.2-preview76 (build 4382) or newer**. With an older CSP, stay on 0.13.3.

### Changed

- **Closed cars in the rain are faster.** The rain simulation now sleeps while the visor is dry and no rain can reach it, and the out-of-focus drops are not calculated either. In our test this saves about 1.2 ms of GPU time (Porsche 992 GT3 R, parked in heavy rain, High optics).
- Lando Norris @Las Vegas design: the tint for dark weather is lighter and more neutral.

### Fixed

- In a closed car the visor no longer starts wet. It took the rain for a moment when the app started, and those drops stayed for a long time.
- **Cars with a windscreen:** the visor's inner reflection, including the sky and the track in it, is now laid over the rain water on the windows. Before, drops and streaks cut dark holes into it. This does not work in VR.
- In a closed car the visor's inner reflection no longer shows the sky through the roof. The car's own interior now blocks it, and the sky only shows through the windows.
- In a closed car the reflected face and helmet interior are now lit by the car's interior, not by the open sky. They stayed bright even in front of a dark roof.
- The reflected face no longer has hard-edged, angular shading.

### Known limits

- The limits of 0.14.0-preview1 still apply, except the known issue in closed cars.
- At night, under track lights, the reflected face is hard to see. This is still being worked on.

## 0.14.0-preview1 — 2026-12-27

**Preview release.** It needs **CSP 0.3.2-preview76 (build 4382) or newer**. With an older CSP, stay on 0.13.3.

### New

- **Cars with a windscreen:** the visor tint and the refraction at the visor's edge now also cover the water, wiper streaks and drops on the car's windscreen. The refracted view at the edge is sharper too. This does not work in VR, where the old edge is used.
- **Any camera inside the visor** (for example the free camera with the visor attached) shows the visor's blur and edge effects, not only the cockpit camera.
- **Two more tuned cars:** the 2026 R26 (`f1_2026_r26`) and the 2026 VF-26 (`gp_2026_vf26`).

### Changed

- Drops on the visor are now out of focus at the visor's edge as well, like everywhere else on the visor.
- Cars with a windscreen, seen from outside: the visor is drawn behind the car's windows, not over them.
- Dark fabric inside the helmet no longer looks like a black hole in the visor's inner reflection.
- The visor follows the driver's neck by copying its movement. This is the new default.
- New default values: the double image in the visor's inner reflection is stronger, and the visor positions and cameras of the tuned cars were adjusted, most of all for the Porsche 992 GT3 R. RealVisor asks once whether to use them.

### Fixed

- Drops on the visor stay out of focus in front of the car's wet windscreen. They had a hard outline there.
- The blur no longer makes drops on the visor see-through, except drops much smaller than the blur.
- Falling snow no longer leaves raindrops on the visor in replays with Pure. Road spray still does.
- Rain on the visor now depends on where the visor is: with the visor on a free camera, it rains once the visor leaves a closed car.
- Velour linings no longer shine too strongly under track lights at night.

### Known limits

- Performance can drop suddenly, by tens of fps, when the game runs out of video memory or the GPU reaches its limit. Ultra optics gets there soonest, but it can happen at any quality. Choose a quality that leaves some VRAM free; see *Choosing the optics quality* in the README.
- In cars with a windscreen, the new edge, tint and drop effects add about 1.1 ms of GPU time in our test (Porsche 992 GT3 R, parked in heavy rain, High optics). The cost while driving has not been measured.
- **Known issue in closed cars:** the visor can get wet for a moment when the app starts, and those drops stay for a long time. The rain simulation also keeps running although no more rain reaches the visor, which costs GPU time for nothing. Fixed in 0.14.0-preview2.
- The first start after the update takes longer, because the shaders are compiled again. Wait until the visor looks complete before you drive or measure the frame rate.

## 0.13.3 — 2026-12-26

### Fixed

- The neck and the upper visor band no longer turn light grey when light hits them, by day or at night. RealVisor asks once whether to use the new default values.
- The third-party notices name the right source for the 2026 Lando Norris @Las Vegas design.

## 0.13.2 — 2026-12-26

### New

- **Two more visor designs:** 2026 Lando Norris @Las Vegas and 2025 Oscar Piastri @Las Vegas Retro.

### Changed

- *Hello New Normal 2026*, the default design, has metal paint on its shell.
- 2024 Liam Lawson @Las Vegas has its own tint: iridium in the sun, a light tint otherwise.

## 0.13.1 — 2026-12-25

### New

- **One more visor design:** 2026 Franco Colapinto @early season.
- **Guide:** [Metal, glitter and prism foil](docs/customize/metal-and-prism.md), with every key, how to paint the masks and what to check.

### Changed

- New default values: the 2026 MCL40's cockpit camera, visor position and pivot, the shading of the visor housing by day and at night, and the eyelashes. RealVisor asks once whether to use them.
- The visor profile and texture guides now list the wings, the layouts and the hidden parts of the current helmet model, and the `SHOW` key.

## 0.13.0 — 2026-12-25

### New

- **Interior fabrics.** Eight built-in fabrics for the lining inside the helmet: jersey, suede, velour, corduroy, denim, fleece, terry and waffle. A design picks one with `TEMPLATE` and a `COLOR` in its `visor_profile.ini`, without textures. See the new [fabric guide](docs/customize/fabric.md).
- **One more visor design:** 2024 Liam Lawson @Las Vegas.

### Changed

- Every shipped design except Alonso has its own fabric or fabric colour.
- Ribs and grids of the fabric run the same way on the left and right pads, as a mirror image.
- **For designers:** the fabric texture layout changed. Fabric textures you made for 0.12.0 or older must be repainted on the [new layout](docs/customize/fabric.md#colour-map-areas-and-logos). Designs that only use `COLOR` are not affected.

### Fixed

- The relief of the fabric was inverted on the left chin pad.

## 0.12.0 — 2026-12-25

### New

- **Seven more visor designs:** 2026 Fernando Alonso @Singapore, 2026 Andrea Kimi Antonelli @World Champion, 2026 Esteban Ocon @Miami, 2025 Oscar Piastri @Austin, 2026 Oscar Piastri @Monaco, 2026 George Russell @Singapore and 2026 George Russell @Las Vegas. *Hello New Normal 2026* stays the default.
- **Metal, glitter and hologram paint.** Metal paint reflects the surroundings in its own colour, painted glitter flashes grain by grain, and foil shows rainbow colours that follow the light.
- **New helmet model:** a new driver face with eyes and lashes, more wing shapes, and shell patches.
- **NeckFX 0.9.1:** head sway, glances at cars alongside, mirror checks, and **Look apex**, which aims at the racing line ahead.
- **Rain:** drops hitting the visor open into a splash crater that breaks up. Spray from the car ahead reaches farther and arrives in puffs. A closed cockpit keeps rain and spray off the helmet.
- **Nine cars come tuned:** the five 2026 F1 cars, the Porsche 911 Carrera RSR, 718 Spyder RS, 919 Street and 992 GT3 R.

### Changed

- The **Camera override** tab is split into four sections.
- New default values for the visor reflections, ghosts, tint and cameras. RealVisor asks once whether to use them.

### Fixed

- The outside visor tint and films sat apart from the helmet on cars whose driver model is scaled.
- With the rotation centre on the visor pivot, the driver's neck stretched.
- Lamps lit metal shells as if they were white paint.
- Shadows of nearby car parts were missing in the visor's inner reflection.

## 0.11.1 — 2026-12-19

First public release.

### What is in it

- **Visor optics.** You see the world through the visor glass with an out-of-focus visor edge and housing. The glass shows the inner reflection of your face and helmet, ghosts from the sun and headlights, and coating and scratches. Quality runs from Low to Ultra.
- **RainFX2: rain on the visor.** Drops grow, merge, run with the wind and leave trails. Spray from the cars ahead adds mist, and the visor dries when the rain stops.
- **Visor tint.** Eight presets plus Custom (light through, mirror coating, two-colour gradient). Each tint changes the view from inside and the look from outside.
  - **Default** uses the design's own tint.
  - **Auto (weather)** switches between a sunny tint and a clear tint, with an adjustable hold time.
  - The tint is kept per car and skin.
- **Visor designs.** Visor profiles change the band, shell, wings, screws, fabric and default tint. One design ships: *Hello New Normal 2026*. You can make your own; see the [customize guides](docs/customize/visor-profile.md).
- **NeckFX cockpit camera** (Real Visor script, v0.6). Head movement from G forces, bumps and the look into corners, with adjustable strength.
- **Per-car fit.** Visor position, camera and neck pivot are saved per car. Five 2026 F1 cars come tuned.
- **Three tabs.** Config, Camera override and Transform, each with a **Reset this tab** button.

### Changes since the 0.11.0 test build

- **Updates keep your settings.** Your files store only what differs from the shipped defaults. When a release brings new defaults, RealVisor asks once: **Use the new defaults** or **Keep my settings**.
- **Fixed:** the visor showed the model's plain textures when the stored design was not installed. It now falls back to the default design.
- **Fixed:** RainFX2 did not start because a data file was missing from the package.
- **Fixed:** the driver's head stayed scaled down after turning RealVisor off.
- **Fixed:** the app camera stayed active after turning **Cockpit camera control** off.
- **New:** visor tint **Default** and **Custom**, profile tints (`[TINT] DEFAULT / SUNNY / NOT_SUNNY`), Auto visor with a hold time, and the tint kept per car and skin.
- **New:** a NeckFX strength slider (0–150 %).
- **New:** a **Rescan** button next to **Design**. It reloads the design list and every `visor_profile.ini` without a restart.
- **Changed:** at an air temperature of 0 °C or below, the falling rain makes no visor drops, matching CSP's snow. Road spray still does.
- **Changed:** "No clouds" weather counts as sunny for Auto.
