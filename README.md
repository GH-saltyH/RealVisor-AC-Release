# RealVisor

**A real helmet visor for Assetto Corsa (Custom Shaders Patch).** RealVisor draws the driver's visor in front of the cockpit camera, with rain on the visor, the visor's optics and tint, and a cockpit camera that follows the driver's neck.

<table>
  <tr>
    <td width="50%"><a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/cockpit_rain.jpg"><img src="images/cockpit_rain.jpg" alt="Rain on the visor, cockpit view"></a></td>
    <td width="50%"><a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/cockpit_heavy_rain.jpg"><img src="images/cockpit_heavy_rain.jpg" alt="Heavy rain and spray behind another car"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/cockpit_sun_ghost.jpg"><img src="images/cockpit_sun_ghost.jpg" alt="Sun ghost and the visor edge out of focus"></a></td>
    <td width="50%"><a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/cockpit_dusk.jpg"><img src="images/cockpit_dusk.jpg" alt="Dusk through a dirty visor"></a></td>
  </tr>
</table>

**Latest release:** [RealVisor 0.13.3](https://github.com/GH-saltyH/RealVisor-AC-Release/releases/latest) · [Changelog](CHANGELOG.md) · [License](LICENSE.txt)

**Preview release:** [RealVisor 0.14.0-preview4](https://github.com/GH-saltyH/RealVisor-AC-Release/releases/tag/v0.14.0-preview4), only for **CSP 0.3.2-preview76 (build 4382) or newer**. It is for trying new features early and is less tested. If you use an older CSP, install the latest release above.

> **We suggest CSP 0.3.2-preview81 (build 4387).** 0.14.0-preview4 was developed and tested with it. It also fixes a common CSP crash in preview76.

**New in 0.14.0-preview4:** the water on the visor flows, tears and closes into a film.

<table>
  <tr>
    <td width="50%"><a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/preview4_cockpit_drops.jpg"><img src="images/preview4_cockpit_drops.jpg" alt="0.14.0-preview4: fine and large drops on the visor, cockpit view"></a></td>
    <td width="50%"><a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/preview4_cockpit_film.jpg"><img src="images/preview4_cockpit_film.jpg" alt="0.14.0-preview4: a film of water over the visor, cockpit view"></a></td>
  </tr>
</table>

> **RealVisor is still in development and is not finished.** Please read the [known issues](#known-issues) before you install it.

---

## Features

| | |
|---|---|
| **Visor optics** | Out-of-focus visor edge and housing, the inner reflection of the driver's face and helmet, sun and headlight ghosts, coating and scratches. Everything is seen through a model of the eye that focuses far away. |
| **Rain on the visor (RainFX2)** | Simulated drops that grow, merge, run with the wind and leave trails. Drop sizes follow the rain rate, and spray from the cars ahead adds mist. The visor dries when the rain stops. Rain stops below 0 °C, matching CSP's snow. |
| **Flowing water and spray drops** (preview) | A new model of the water: hits spread and tear, drops join and run with the air, steady spray closes into a film. Drops of spray fly toward you and shatter on the bodywork. Both can be switched off. |
| **Visor tint** | Clear, smoke, iridium and custom tints. Each tint changes both what you see through the visor and how the visor looks from outside. **Auto** switches the tint with the weather and the sun. Your choice is kept per car and skin. |
| **Shortcut keys** (preview) | Keys, wheel buttons or gamepad buttons for RealVisor on / off, the visor tint and the Transform profile. |
| **Visor designs** | Twelve designs ship, some with real metal, glitter and hologram foil. Visor profiles change the band, shell, wings, screws and interior fabric. You can make your own and share them. |
| **NeckFX cockpit camera** | A cockpit camera that moves your head with the car: G forces, bumps, the look into corners, neck sway and glances at cars alongside. Its strength is adjustable. |
| **Per-car fit** | The visor position, camera and neck pivot are saved per car. Seven cars come tuned: five 2026 F1 cars, the Porsche 919 Street and the Porsche 992 GT3 R. The preview adds two more 2026 F1 cars, the VRC Formula Alpha 2026 (CSP version) and the Ferrari SF70H. In every other car, [fit the visor yourself](#fit-the-visor-to-your-car). |

### The visor from outside

<table>
  <tr>
    <td width="33%"><a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/outside_front_iridium.jpg"><img src="images/outside_front_iridium.jpg" alt="Iridium visor, front view in the rain"></a></td>
    <td width="33%"><a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/outside_halo_rain.jpg"><img src="images/outside_halo_rain.jpg" alt="Clear visor under the halo in the rain"></a></td>
    <td width="33%"><a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/outside_visor_closeup.jpg"><img src="images/outside_visor_closeup.jpg" alt="Wet visor close up"></a></td>
  </tr>
</table>

## Requirements

- Assetto Corsa with **Custom Shaders Patch 0.3.1-preview2 or newer**. The preview release needs **0.3.2-preview76 or newer**.
- **Content Manager**, to install.
- A weather script with rain. **Pure** is recommended; RealVisor was tested with Pure and its rain.
- A GPU with **8 GB of VRAM** for the Ultra optics quality. Lower qualities need less (see [Performance](#performance)).

<a id="known-issues"></a>

## Known issues  🚨 IMPORTANT 🚨

- **In development.** The rain (RainFX2) and the conditions in which some features work are still being developed and may change.
- **Possible crash when rendering restarts.** The game can crash if rendering restarts while the visor optics are being drawn, especially in the cockpit view through the visor. Be careful with anything that restarts it: the DLSS mode, render scale, sharpness and similar settings. Set them before you drive.
- **Most cars need a manual fit.** RealVisor does not find the visor position by itself. Every car has a different head position, so in a car that is not tuned the visor can sit in the wrong place or outside your view. The only original Kunos car that is tuned is the Ferrari SF70H, in the preview. See [Fit the visor to your car](#fit-the-visor-to-your-car).
- **Extra FX TAA is not recommended.** With TAA and no upscaler, the drops on the visor can sparkle and flicker heavily. The many tiny drops make it worse, and no RealVisor setting removes it. This comes from how TAA works together with the visor, and we do not expect to be able to fix it. Use an upscaler such as **DLSS** instead, or SMAA. In versions up to 0.14.0-preview2, TAA without an upscaler can also freeze, distort or darken the picture until it is black; 0.14.0-preview3 fixes that part.
- **MSAA is not supported.** Set **MSAA** to **Off** in the video settings (Content Manager) and restart the game, also when you use DLSS, FSR 3 or XeSS. With MSAA on, CSP gives apps the picture of the previous frame. In versions up to 0.14.0-preview2 the picture then freezes and distorts, and moving parts such as the steering wheel leave a blurred trail. From 0.14.0-preview3 on, the visor is not drawn while MSAA is on, and the app's top line says why.
- **No visor tint on windscreen water and wipers.** In cars with a windscreen, the game draws the water, wiper streaks and other windscreen effects after the visor. In first person they appear on top of the visor tint, so those areas look untinted. The visor's blur and edge refraction do not affect them either. The preview release fixes the tint, the edge refraction and the visor's inner reflection, but not in VR; the blur away from the edge still does not reach them.
- **Not tested with other mods or on many systems.** Conflicts with other mods, and stability on different hardware and setups, have not been checked.

## Install

1. Download `RealVisor_<version>.zip` from [Releases](https://github.com/GH-saltyH/RealVisor-AC-Release/releases/latest), or the preview from the link at the top of this page.
2. Drag the zip onto Content Manager and confirm the install. It installs two folders:
   - `apps/lua/realvisor/` is the app.
   - `extension/lua/cockpit-camera/RealVisorCameras/` is the NeckFX cockpit camera.
3. Turn on the NeckFX cockpit camera (see [Set up the NeckFX camera](#set-up-the-neckfx-camera)). CSP does not let an app choose it for you.
4. Start a session, open the app bar and turn on **Real Visor Overlay**.

### Set up the NeckFX camera

In Content Manager, open **Settings → Custom Shaders Patch → Camera → Cockpit (Neck FX)**.

1. Under **Extension**, tick **Active**.

   <a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/cm_neckfx_1_menu.png"><img src="images/cm_neckfx_1_menu.png" width="640" alt="Content Manager: Custom Shaders Patch, Cockpit (Neck FX)"></a>

2. Under **Replace old CSP implementation with a custom script**, tick **Active**. Tick **Use in replays** too if you want NeckFX in replays.

   <a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/cm_neckfx_2_script.png"><img src="images/cm_neckfx_2_script.png" width="640" alt="Content Manager: the custom script options and the Script list"></a>

3. Open the **Script** list and choose **Real Visor** (by saltyH, v0.9.1 or newer).

   <a href="https://raw.githubusercontent.com/GH-saltyH/RealVisor-AC-Release/main/images/cm_neckfx_3_realvisor.png"><img src="images/cm_neckfx_3_realvisor.png" width="640" alt="Content Manager: Real Visor chosen as the script"></a>

The app's top line shows **NeckFX on** when the camera is running.

### The first start takes longer

The first time you use RealVisor, Custom Shaders Patch has to compile its shaders. Until that is done, the visor, the rain or the blur can be missing or look incomplete, and the game can stutter.

- **Wait before you judge it.** Stay parked in the pits, without pausing the game, until the visor looks complete and the frame rate is steady, then drive. How long this takes depends on your CPU.
- **The preview shows the progress:** from 0.14.0-preview4 on, a message on the screen and the app window show how many shaders are ready and what is still missing. One shader can take more than a minute, so the number can stand still for a while.
- **Let the session or the replay run.** While the game is paused or the replay is stopped, the shaders of the water do not start, and they are compiled only once it runs. They also need rain to start.
- **Later starts are faster,** because the compiled shaders are kept in the game's cache.
- **It happens again** after a RealVisor or CSP update, after you clear the cache, and the first time you choose another optics quality.
- **Measure performance only afterwards.** The fps during compilation says nothing about the real cost.

### Update

Install the new zip over the old one in the same way. Your settings are kept. If a new version changes the default settings, the app asks once: **Use the new defaults** or **Keep my settings**. The defaults only change the settings you never touched.

### Uninstall

Delete the two folders above.

## Quick start

The app window has three tabs, and the preview adds a fourth, **Binding**.

- **Config**
  - **Visor:** choose the visor design and the tint. **Auto (weather)** follows the weather with a sunny / not sunny tint; in the preview it is one of the tint choices, in 0.13.3 a separate switch. **hold** sets how long the weather must stay the same before the tint changes.
  - **Image:** visor reflections, optics quality, depth of field, blur quality, tear-off film.
  - **Rain:** rain on the visor, rain on the helmet shell. In the preview also: **Water on the visor** (Flowing water or Classic drops), **Water map resolution**, **Spray drops**, **Water paths**, **Wear** and **Tear off**.
  - **Only on my car** (preview): RealVisor is off while you watch another car.
- **Camera override:** what the visor follows in each game camera. This tab also has the driver neck anchor for outside views, NeckFX camera control and **NeckFX strength** (100 % = as tuned, 0 % = still).
- **Transform:** [fit the visor position](#fit-the-visor-to-your-car) for the current car.
- **Binding** (preview): click a field, then press a key or a wheel / gamepad button. To clear a field, hover over it and press Delete. Nothing is assigned by default.

The top line shows the version, the active profile and whether the NeckFX camera is running.

### Fit the visor to your car

A car that is not tuned starts with the values of another car, so the visor can be off or not in view at all. Sit in the cockpit view and go through these steps. The values are saved per car.

1. **Check that the visor is on.** In **Transform**, **Enable Real Visor** must be ticked.
2. **Choose what the visor follows.** In **Camera override → Camera profile mapping**, the current camera is marked with `>`. Its setting must not be **Hidden (visor off)**. Try **Game camera + offset** and **Driver neck**, and keep the one that fits better. If you cannot see the visor with either, [bring it to the camera](#if-you-cannot-find-the-visor) first.
3. **Move the visor.** In **Transform → Camera Local Offset**, change **Offset X**, **Offset Y** and **Offset Z** in small steps until the visor surrounds your view. If it looks turned or tilted, correct **Pitch**, **Yaw** and **Roll** under **Axis Correction**.
4. **Move the camera if needed.** In **Camera override → NeckFX (Cockpit Camera) → Cockpit camera control**, tick **Control the cockpit camera from RealVisor** and change **side**, **forward**, **up**, **pitch**, **roll** and **yaw**. This needs the [NeckFX camera](#set-up-the-neckfx-camera).

#### If you cannot find the visor

Put the visor on the camera with every offset at 0, then move it from there. Note your old values first if you want to go back.

1. **Attach it to the camera.** In **Camera override → Camera profile mapping**, set the current camera (`>`) to **Game camera + offset**.
2. **Reset the camera.** In **Camera override → NeckFX (Cockpit Camera) → Cockpit camera control**, press **Zero**. The default camera offsets are not 0: they belong to another car.
3. **Use the values as they are.** In **Transform**, set **Transform apply (this profile)** to **1: values as stored**. This is important: with mode 3, the visor stays at the driver's neck even when it is attached to the camera. Mode 3 is the default up to 0.14.0-preview3; from 0.14.0-preview4 on, cars that are not tuned start with mode 1.
4. **Set the visor to 0.** In **Transform**, set **Pitch**, **Yaw**, **Roll** and **Offset X / Y / Z** to 0, and **Scale** to 1.
5. **Move it into place.** The visor is now right at the camera, but about 12 cm too high, because its zero point is the neck and not the eyes. Lower **Offset Y** to between -0.08 and -0.12, then adjust the rest in small steps.

> **Camera offsets are added to your own seat position.** RealVisor does not replace the game's cockpit camera. It starts from the seat position of the car, including any change you saved in the game, and adds its own offsets. If you have already moved the seat, the camera moves on from there, so the same values give a different view than on another PC. For a clean start, reset the seat position in the game first. The offsets of the NeckFX script itself are not added while **Control the cockpit camera from RealVisor** is on.

#### Why is there no automatic fit?

Assetto Corsa has no common standard for where the driver's head is, and it does not tell apps where a helmet should sit around the camera.

- **The cockpit camera is not the driver's eye.** It is a point that the author of each car chose freely for a good view of the cockpit. Measured from the driver's neck, it is often not where the eyes of that head would be.
- **The directions do not line up either.** In almost every car, the camera and the driver's neck do not both point straight ahead: yaw (left / right), pitch (up / down) or roll (tilt to the side) is off. Moving the visor to the right place is then not enough, it also has to be turned.
- **The driver model is separate from the camera.** Its size, seating position and pose differ from car to car. RealVisor can read the position of the camera and of the driver's neck, but the distance between them is different in every car, and nothing in the game says which of the two is right for the visor.
- **The game never needed them to match.** The driver's head is normally not shown in the cockpit view, so a car can look perfect without a visor and still have its camera in front of, above or inside the driver's head.
- **You can move the camera too.** Your own seat position, field of view and NeckFX settings change the view again.

A visor sits only a few centimetres from the eye, so even a small difference is easy to see. That is why RealVisor starts with general values, and each car has to be fitted by eye once.

## Performance

**Test setup:** RealVisor 0.14.0-preview1, a heavy-rain replay at Abu Dhabi (12 cars, the same 4 s of the lap for every run), CSP 0.3.2-preview76.

| | |
|---|---|
| Output resolution | 3240 × 1823 |
| Internal resolution | 1080 × 608 (DLSS) |
| GPU | NVIDIA GeForce RTX 3070 (8 GB) |
| CPU | AMD Ryzen 9 3900X @ 4.32 GHz |
| Memory | DDR4-3600 |

The table shows the cost of the visor glass for each optics quality, with blur quality Low. Extra VRAM is compared with the Low row.

| Optics quality | Visor glass (GPU) | Extra VRAM | Notes |
|---|---|---|---|
| Low | 2.03 ms | — | |
| Medium | +0.09 ms | +0.1 GB | |
| **High** | +0.26 ms | +0.2 GB | **recommended** |
| Very High | +0.54 ms | +0.4 GB | |
| Ultra | +3.48 ms | +1.8 GB | not for GPUs under 8 GB |

- **Blur quality:** Low → High adds 0.3–0.4 ms, and about 0.9 ms with Ultra optics.
- **Rain simulation:** about 0.4 ms of CPU and 1.5 ms of GPU while it rains, at any quality. On CSP 0.3.1 it took about 1.9 ms of CPU (measured with RealVisor 0.13.3). It sleeps when the visor is dry.
- **Flowing water** (0.14.0-preview4) adds to this in heavy rain: about 4.5 ms of GPU with **Water map resolution** on Medium, under 2 ms on Low (default), and nearly nothing on Very low. **Classic drops** has the cost above.
- Render scale and the DLSS mode are your own settings, and they decide most of the frame time.

**The whole app, on and off:** RealVisor 0.14.0-preview3 on the same PC, an open-wheel car in the rain, DLSS at 33 % of the output resolution. Each value was read once, at one spot.

| Output resolution | RealVisor | Frame time |
|---|---|---|
| 3240 × 1823 | off | 7.3 ms |
| 3240 × 1823 | on, without rain on the visor | 8.9 ms |
| 3240 × 1823 | on, with rain on the visor | 10.3 ms |
| 2560 × 1440 | on, with rain on the visor | about 8.6 ms |
| 1920 × 1080 | on, with rain on the visor | about 7.5 ms |

- **Without DLSS or another upscaler** the cost is higher, because the visor is drawn at the full resolution. Expect this on older GPUs, even at 1920 × 1080.
- **Depth of field** is set in pixels of the internal resolution. The same value looks stronger and grainier at a lower resolution, so lower it there if the drops look too blurred.

> **How exact are these numbers?** A replay does not store RealVisor's own simulation. The rain on the visor and the small random head movements (including glances at the mirrors) are computed again on every playback, so no two runs are identical, even with the same replay, view and FOV. In our test runs at one optics quality (with different blur settings), the GPU frame time differed by up to about 0.7 ms and the average by up to about 8 fps. Each setting was measured once, not hundreds of times, so read the table as a guide: small differences between rows can be run-to-run variation.

### Choosing the optics quality

- **Watch the video memory first.** When the game runs out of VRAM, or the GPU reaches its limit, performance does not fall step by step: it can drop suddenly, by tens of fps. This can happen at any quality, even with High optics and Low blur, because the track, the cars and your other settings use the same memory.
- **Ultra reaches that point soonest.** In our test it used 6.68 GB of the 6.69 GB available to the game on an 8 GB card. The heavier the track and the more cars, the less room is left.
- **Leave some room.** CSP's *Render Stats* app shows the memory in use and the budget. If they are close, or the fps suddenly drops, choose a lower optics quality.
- **You will rarely miss the higher settings.** Most real visor reflections are soft and blurry, so the difference between the qualities is often hard to see. **High** is a good choice for most PCs, and lower settings still look right.

## Customize (advanced)

These guides are for making your own visor designs and tints.

- [Visor profile reference](docs/customize/visor-profile.md): the folder layout and every key in `visor_profile.ini`.
- [Interior fabric](docs/customize/fabric.md): eight built-in fabrics (jersey, suede, velour, corduroy, denim, fleece, terry, waffle), colours, weave size, and the layout for painting pads and logos.
- [Metal, glitter and prism foil](docs/customize/metal-and-prism.md): how to make metal paint, flashing glitter and hologram foil, with every key and how to paint the masks.
- [Tint values](docs/customize/tint-spec.md): `[TINT] DEFAULT / SUNNY / NOT_SUNNY`, preset names and the `custom:` format, and how to read your own Custom colours in game.
- [Textures](docs/customize/textures.md): every texture slot, with its size, format, colour space and what each channel stores.

A profile you made yourself is yours to share. Share your own files, not RealVisor's (see [License](#license)).

## FAQ

- **The visor does not appear.** Go through these points in order:
  1. Wait until the shaders are compiled ([The first start takes longer](#the-first-start-takes-longer)).
  2. Look at the top line of the app. If it shows a warning, hover over it to read the reason.
  3. Turn **MSAA** off ([Known issues](#known-issues)).
  4. Bring the visor to the camera ([If you cannot find the visor](#if-you-cannot-find-the-visor)), then [fit it to your car](#fit-the-visor-to-your-car). If you have one of the tuned cars, try it first: if the visor appears there, only the position in your car is wrong.
- **The visor does not move with my head.** Choose **Real Visor** as the NeckFX cockpit camera script ([Set up the NeckFX camera](#set-up-the-neckfx-camera)).
- **Nothing changes after I edited a shader or texture.** Check `Documents/Assetto Corsa/logs/custom_shaders_patch.log`. Shader errors fail silently in game.

## License

RealVisor is free to use and to modify for yourself. **Redistribution is not allowed** without permission. Do not re-upload RealVisor or put it in packs; link to this page instead. Visor profiles, tints and textures you made yourself can be shared freely. See [LICENSE.txt](LICENSE.txt) for the full terms. Some parts are based on third-party material; see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Contact: songak30@gmail.com
