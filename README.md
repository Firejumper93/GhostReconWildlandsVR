# Ghost Recon Wildlands VR (GRW-XR)

**English** | [Deutsch](README.de.md) | [한국어](README.ko.md)

A native OpenXR VR mod for Tom Clancy's Ghost Recon Wildlands (AnvilNext 2.0,
DirectX 11). True stereo rendered by the game's own engine, two cameras a frame,
injected through a `dxgi.dll` proxy. **No game files are modified, ever.**

> [!WARNING]
> ## BETA 0.6.0: PLAYABLE, BUT IN BETA. EXPECT MINOR BUGS AND ISSUES.
>
> This is the first beta. The mod is in a **playable state**: you can play the campaign in VR from start to
> finish with your hands on the gun. It is still a **beta**, so expect minor bugs, rough edges and the
> occasional odd moment, and expect settings and controls to keep changing between versions.
> Please report what you find (see [Testers wanted](#testers-wanted-critics-more)).
>
> **SINGLEPLAYER OR PRIVATE CO-OP ONLY, never PvP, never matchmaking.** The mod is built and tested for the
> campaign, solo or with friends in a private session.

> [!IMPORTANT]
> **YOU MUST DISABLE THE UBISOFT CONNECT OVERLAY AND THE STEAM OVERLAY OR THIS WILL CRASH.**
> The Ubisoft Connect in-game overlay freezes the mod's first frame (black screen, then the game closes);
> the Steam overlay is suspected too. `install.bat` reads both settings and warns you. Ubisoft
> Connect: Settings, General, untick the in-game overlay. Steam: Settings, In Game, untick the overlay, and
> untick it in the game's Properties as well.
>
> **Download: [Beta 0.6.0](https://github.com/Firejumper93/GhostReconWildlandsVR/releases/tag/v0.60.0-beta)**
> ([GRW-XR-0.6.0-beta.zip](https://github.com/Firejumper93/GhostReconWildlandsVR/releases/download/v0.60.0-beta/GRW-XR-0.6.0-beta.zip)):
> unzip anywhere, run `install.bat`, read `INSTALL.txt`. The installer finds an earlier install and asks before
> replacing it. (The release tag reads `v0.60.0-beta` only so it sorts after the older v0.30.0; the version is
> Beta 0.6.0.) New in 0.6.0: point at menus with your controller (a dot and a beam, a trigger squeeze clicks), the
> menu pages and the Ghost Room stay on the flat menu screen, rounds leave from the barrel you see, recoil climbs the
> gun and your arms instead of your view, and tilting your head no longer tilts the gun. See the
> [changelog](CHANGELOG.md).
>
> **Before you play:** turn **Asynchronous Spacewarp off** (Oculus Debug Tool), **never use a temporal
> anti-aliasing mode** (SMAA or Off), and turn Windows **Hardware-accelerated GPU scheduling off** (Settings,
> System, Display, Graphics). **Reset in the headset: hold the LEFT MENU button for about a second, standing
> straight.** That recentres the view, zeroes the lean and takes your standing height for the crouch.
>
> **Loading into the world, the view stays black** while the mod locks the camera onto your character: usually about 3 seconds, sometimes 10 seconds or more. That is normal, not a freeze. The main menu, the lobby and loading screens still show.

> [!NOTE]
> ### What is in Beta 0.5.0 (over v0.30.0)
>
> Everything below has been played in a headset on the test machine.
>
> - **Your hands run the gun.** Drop the magazine, take a fresh one from your chest and seat it; pull the
>   charging handle on every rifle and SMG, rack a pistol's slide (it locks back on empty, a tap of A sends it
>   home), slap the HK handle on the MP5 and PSG1. Rounds you did not fire stay in the gun, and the game no
>   longer reloads behind your back. A soft tick tells you your hand is in reach of a handle, and the hand takes
>   the handle the way the game's own hand does.
> - **Two hands on the gun.** The front hand goes to each long gun's own spot on the handguard, the pistol sits
>   in a cupped two-handed grip, and the left elbow follows your arm.
> - **Holsters by reach**: draw the pistol from your hip and your long guns from over your shoulders, instantly.
> - **Scopes zeroed like real ones**, and a dot on the barrel's line on 1x red dots.
> - **No more flying camera.** The view stays dark while the game loads and fades in on your own character;
>   true stereo is there from the first load; co-op keeps your view on your own character when a friend joins,
>   dies or respawns.
> - **Smooth stick turn**, the whole body turning with you; vehicles, the driver's pistol and the parachute in
>   first person; menus, the map and the order wheel flat in both eyes; haptics on every shot and every
>   magazine.
> - **Smoothness.** The frame pacing has been measured and tuned build by build: on the test machine (RTX 5060 Ti,
>   Quest 3 over Link) the median is 72 fps, the headset's own rate.

> [!TIP]
> ### Testers wanted, critics more
>
> This has been built and tested largely on one machine (RTX 5060 Ti, Quest 3 over Link). Other GPUs, other
> headsets, other runtimes, AMD and Intel cards, and the Ubisoft Connect and Epic editions are thinly covered
> or not covered at all. **Especially wanted: anyone the mod has never worked for.**
>
> [Open an issue](https://github.com/Firejumper93/GhostReconWildlandsVR/issues) with your GPU, headset and
> runtime, what you did and what happened, and attach `GRWVR\grwxr-<numbers>.log` (the one with digits in the
> name). Reports that it simply worked are as useful as reports that it did not, and a blunt "this feels wrong
> because" is the most useful of all.

### Which game version

| Game update | `TimeDateStamp` | Supported |
|---|---|---|
| **Title Update 25, 2026-09-15** (Steam build 25120584) | `6A99768A` | **yes, this is the one the mod is built and played on** |
| the 2026-08 executables and the 2023 builds | see the source's `GameBuild` table | tables exist from earlier releases; not re-tested since TU25 |

The mod pins itself to executables it recognises and never guesses at addresses. On an unrecognised build it
installs nothing and logs `build pin: UNKNOWN GRW.exe binary` while the game runs flat. That is the check
working, not a crash.

**English only for now.** The German and Korean pages above were contributed by community members and
describe an earlier release; updated translations are planned rather than abandoned, and the thanks in
[Credits](#credits) stand regardless.

See [CHANGELOG.md](CHANGELOG.md) for what changed between versions.

## What works

- **True stereo**: two cameras a frame, each eye its own picture, head tracked, paced by the headset at 72 Hz.
  The lens cull skips the corners the lenses never show.
- **The body.** Your upper body turns with your head, you lean, step and crouch with your real body, the knees
  bend to your real height, the view is level, recoil kicks the gun and hands and never your head. Your head,
  helmet and night vision are hidden from the inside.
- **The weapon in your hands**, the game's own, one to one with your controller. Two hands on a long gun: the
  rear hand sets where it is, the front hand where it points. **Rounds go where the barrel points**, never where
  you look.
- **Gun handling by hand**: magazines, charging handles, pistol slides, the HK slap, holsters by reach.
- **Scopes you raise to your eye**, drawn at full frame rate, zeroed. Red dots and holographic sights show the
  game's own reticle in the glass.
- **Vehicles** in first person: cars, bikes, boats, the driver's pistol; aircraft bank with you; the parachute.
- **Co-op**, private sessions, your view on your own character.
- **Touch controllers as the whole control scheme**, no gamepad needed, with a shift layer on the right grip.
- **Menus, map and loading screens** flat in both eyes; an in-headset settings panel on F1; a config that hot
  reloads about a second after you save it.

## Controls

Everything is on the two Touch controllers. `GRWVR\grwxr.cfg` holds every binding (`bind_*`), so the buttons can be
changed.

**Three things to know first:**

- **The right grip is the shift button, not a "hold the gun" button.** The gun follows your right controller without any
  grip. While the right grip is squeezed, A, X, Y, the stick clicks and the menu button do their shift jobs (below), so
  you cannot jump, reload, sprint or pause while squeezing it.
- **A quick tap of B with a gun in hand drops the magazine** (in the world). In menus, the map, the order wheel and the
  lobby, B is back / cancel as usual.
- **No bumpers and no game aim on foot.** The grips and the left trigger are used by the mod's hands; aim with your
  sights.

| Input | Action |
|---|---|
| Right trigger | Fire. A kick in the hand on every shot |
| Left trigger | Nothing on its own. With your sight at your eye: mark / ping. With the left hand at the muzzle and the left grip squeezed: suppressor on / off. In vehicles and the drone it is the game's own |
| Left stick | Move. Click = sprint. **Hold the click = the order wheel** (left stick picks the slice, a flick of the right stick steps its option, A gives the order, B cancels) |
| Right stick | Turn (the mod's own smooth turn; your whole body turns with you). Click = crouch / stand. **Hold the click = prone** |
| A | Vault / jump. Tap A with a pistol locked back on a fresh magazine = slide release |
| B | **Quick tap = drop the magazine** (manual reload). In menus, the map, the order wheel and the lobby: back / cancel. B does not crouch: crouch with your body or the right-stick click |
| X | Tap = the game's own reload. Hold = interact, and get in and out of vehicles |
| Y | Tap = the map. Hold = deploy the drone |
| Left grip | Your left hand's grab: the gun's handguard (two-handed hold, until you let go), a pistol (two-hand grip), a charging handle or slide, a magazine from your chest, a body spot |
| Right grip | The **shift** button, and your right hand's grab for body spots |
| Shift + A | Fire mode (one switch per press) |
| Shift + X | Night vision (the game's own night vision button) |
| Shift + left stick | The d-pad, inside menus and the map only (the deploy point, the time of day) |
| Shift + left stick click | A test marker into the log (both controllers buzz): press it when something looks wrong and say roughly when |
| Menu button | Tap = pause. Double tap = map. **Hold about a second = recentre** (stand straight: it also takes your standing height) |

**Your body (reach there and squeeze the grip; the squeeze must start at the spot):**

| Spot | Action |
|---|---|
| Right thigh | Draw the pistol. With the pistol in hand: squeeze there and let go to holster it |
| Over your right shoulder | Draw your primary (stow the same way) |
| Over your left shoulder | Draw your second long gun (stow the same way) |
| Upper-left chest (left hand) | Take a magazine; let go away from the gun to put it back |
| Left thigh | Grenade: squeeze to ready it, let go of the grip to throw (it flies where you look) |
| Left side of your head (left hand) | Night vision on / off |
| A fast forward jab of your right hand, finger off the trigger | Melee |
| Crouch, lean, step | Done with your real body; the knees follow, a step in your room steps the character |

Swapping gun to gun and stowing are instant; a draw from empty hands plays the game's own draw.

**Manual reload, step by step:** tap B (the magazine drops) -> left hand to the upper-left chest, squeeze and hold ->
bring the magazine up into the magazine well under the gun -> it seats (a tick in the controller). **With rounds left**
the gun is loaded the moment it seats. **If it was empty:** rifles and SMGs: grab the charging handle with your left hand,
pull it to its stop and let go (a soft tick tells you your hand is in reach); pistols: rack the slide from its rear, or tap
A; MP5 and PSG1: the same pull, or lift the handle into its notch at the stop and slap it down later. The game no longer reloads an empty
magazine gun behind your back; X is still the game's own reload. LMGs, bolt-action and pump guns keep the game's reload.

**Vehicles:** hold X to get in and out. Both triggers are the game's (gas, brake, reverse; ascend and descend in aircraft), the grips are the
bumpers (the rudders in aircraft), and there is no shift layer, no body spots and no magazine gestures in a seat. In the
driver's seat, **double-click the right stick** for your pistol (double-click again to put it away): the right trigger
fires it, the left stick forward is the gas, X refills it. In helicopters and planes the mounted weapons aim where you
look.

**Keyboard:** F1 the settings panel (presets load from its Presets page), Home or Space recentre (Space also jumps in the
game), F2 first person off / on (it turns on by itself), F3 arm length capture, F4 standing height, F7 foveated rendering
(NVIDIA), F9 room scale, F10 / F11 view 1 cm lower / higher. The keys work even when the game window is not in front, so
avoid Space and Home while typing elsewhere. Insert, Page Up, Page Down, Delete and End are developer keys: leave them
alone.

**Test keys, off in this release:** `testkeys = 1` in `grwxr.cfg` turns on Numpad 0 = invincible and Numpad . = enemy
detection off (NumLock must be on). They are for testing, not for play.

## The HUD

The game draws its HUD once per eye camera, each clipped to its half, so a fixed-screen element sits far apart
between the eyes and cannot fuse. This beta ships the HUD **once, in the left eye only** (`hud_skip = 2`):
readable and single, with the crosshair off (aim with your sights; the barrel is what fires). The HUD in both
eyes is in development.

- **In the game:** Options, HUD. Every element has its own toggle there, and the mod respects them. The
  compass, objectives, minimap and notifications are the useful ones; the crosshair is best off.
- **In `GRWVR\grwxr.cfg`:** `hud_skip = 2` (shipped) HUD in the left eye only, crosshair off. `hud_skip = 1`
  crosshair off, the rest drawn in both eyes (doubled). `hud_skip = 0` everything exactly as the game draws it.
  `hud_marker_off = 1` hides the world markers over enemies and objectives. Save the file and the change is live
  a second later.
- **The map, the pause menu and loading screens** are not HUD: they are drawn flat in both eyes at a fixed size
  whenever the game shows them.

## Known issues

- **The HUD is in the left eye only** (see above). World markers do not track depth; `hud_marker_off = 1` hides
  them.
- **Right-handed only.** The aim and the weapon come from the right controller.
- **Frame rate.** 72 fps is the target. Below about 70 the headset's reprojection makes the gun and body look
  jittery: lower the render size (run `install.bat` again) before anything else. **Never TAA. ASW off.
  Hardware-accelerated GPU scheduling off** (on the test machine it costs about 20 fps). Big firefights in dense
  areas are the heaviest moments.
- **The black wait on loading into the world**: usually about 3 seconds, sometimes 10 seconds or more, while the mod
  locks the camera onto your character. Measured on the test machine over 40 loads.
- **Aircraft:** the camera can sit wrong on entry; recentre.
- Your antivirus may flag `dxgi.dll` for the hooking technique; `INSTALL.txt` explains it.
- Tested mainly on one configuration. Other headsets and runtimes are thinly tested; tell us.

## In development

Nothing here is a date or a promise. What is being worked on now:

- A body and arms that move the way VR players expect, fitted to your own size.
- Easier, more natural weapon handling: grabbing, swapping, magazines and attachments.
- Optics, night vision and thermal, and the HUD across both eyes.
- Performance in big fights, and frame generation as an option.
- More of the game by hand and gesture: grenades, close combat, squad orders, the drone and vehicles.
- An in-headset settings menu, and recording tools for capturing VR footage.

## Install

You do not need to build anything. Download
**[the latest release](https://github.com/Firejumper93/GhostReconWildlandsVR/releases/latest)**
and follow these steps.

1. **Set your game resolution first.** Launch the game flat once and set a
   resolution your card is comfortable with. Too high a setting can crash the
   game before the menu ever appears, and that looks exactly like the mod
   failing when it is not.
2. **Unzip the release anywhere** and run **`install.bat`**. It finds the game
   by itself - Steam libraries, Ubisoft Connect, or the folder it is sitting in
   - and asks you for a VR render resolution. If it cannot find the game it
   asks you for the path.
3. **If the game lives somewhere Windows protects**, such as
   `C:\Program Files`, right-click `install.bat` and **Run as administrator**.
   Without that the files do not copy and the game starts without the mod, with
   no error to tell you so.
4. **Set your OpenXR runtime** to the one you actually use - Meta Quest Link,
   Virtual Desktop (VDXR), or SteamVR - before launching.
5. **Turn Asynchronous Spacewarp off** (Oculus Debug Tool, or Virtual Desktop's
   own settings) and **SteamVR reprojection off**. The mod re-presents frames
   itself and these fight it.
6. **Turn off Windows "Hardware-accelerated GPU scheduling"** and restart
   (Settings, System, Display, Graphics). `install.bat` checks it and **will
   not install while it is on**; a graphics driver update can turn it back on.
7. **Launch the game.** First person turns itself on a few seconds after you
   load in. Press **F1** for the settings panel.

`INSTALL.txt` inside the zip is the full manual: every control, every setting,
the graphics baseline, troubleshooting, and how to report a problem. To remove
the mod, run `uninstall.bat`.

**If the mod has never started for you** (black screen, then the game closes a few
seconds later): that is the in-game overlay, see the top of this page. If it still
happens with both overlays off, send the log.

The sections below are for building from source.

## Building

1. Download the OpenXR SDK loader release from
   https://github.com/KhronosGroup/OpenXR-SDK/releases (tested with 1.1.61).
   Place it so these paths exist:
   - `tools/xr_probe/extern/include/openxr/openxr.h`
   - `tools/xr_probe/extern/lib/openxr_loader.lib`
   Keep the loader's `openxr_loader.dll` from the same release; you will copy it to
   the game folder in the install step.
2. If your Visual Studio is not at the default path, edit `VCVARS` at the top of
   `build.bat`.
3. Run `build.bat`. Output: `build\dxgi.dll` (the script prints its SHA256).

### Build toolchain (which Visual Studio is used)

`build.bat` selects the toolchain in this order, using the first that exists:

1. `C:\Program Files\Microsoft Visual Studio\18\Community` (the project's primary
   build machine; **every release through v0.7.0, and v0.9.1-test2, was compiled
   with this**),
2. `C:\Program Files\Microsoft Visual Studio\2022\Community` (fallback).

## Installing

1. Close the game.
2. If your game is not at `C:\Steam\steamapps\common\Wildlands`, edit `GAME` at the
   top of `deploy.bat`.
3. Run `deploy.bat auto`. It verifies the game is closed, builds, copies `dxgi.dll`
   into the game folder, creates `dxgi_real.dll` there (a local copy of your own
   `C:\Windows\System32\dxgi.dll`, used for export forwarding), and byte-compares
   the result.
4. Copy `openxr_loader.dll` (from the OpenXR SDK release in the build step) into the
   game folder next to `GRW.exe`.
5. Set the baseline graphics settings below.
6. Launch through Steam. The headset no longer needs to be awake before launch: the
   mod waits and arms itself the moment the headset wakes.

Optional: presets. Make a `GRWVR\presets\` folder and put whole copies of
`grwxr.cfg` in it; the F1 panel's Presets page loads them. A load replaces
`grwxr.cfg` (the first load of a session keeps a backup beside it).

## Baseline graphics settings (start here before judging anything)

This is the tested baseline. Test against it before reporting a graphics or
performance problem, because two of these settings (window mode and anti-aliasing)
can silently cost half the frame rate.

In-game video settings (these write to `GRW.ini` in
`Documents\My Games\Ghost Recon Wildlands`):

| Setting | Value | Why |
|---|---|---|
| Resolution / window | 1920x1080, Fullscreen (`WindowMode=1`) | The mod renders internally at 4K regardless of the desktop size. A BORDERED window locks the game to your monitor's refresh rate and caps VR at 60 |
| Frame rate limit | 72 (`FpsLimit=72`) | Matches the Quest 3 refresh the mod paces to |
| Supersampling | 1.00 (`Supersampling=1.00`) | The tested setting; lower it only if your card cannot hold 72 fps |
| Anti-aliasing | **SMAA or Off. NEVER any temporal (TAA) mode** (`AntiAliasingMode=3` is SMAA, `0` is off) | Temporal AA smears and reads as heavy jitter in the headset, and it is expensive |
| Motion blur | Off | Smears under head tracking |

Two traps worth knowing, both observed on the test system:

- **The game rewrites `GRW.ini` when you apply anything in its menus**, and it has
  silently wiped `FpsLimit` doing so. After any in-game menu apply, re-check the ini.
- **Old saves can carry old settings with them.** A save from before this baseline
  loaded with TAA enabled and read as "the mod got laggy". If performance suddenly
  looks wrong, check the anti-aliasing setting first, then the ini.

The mod writes its runtime files to `GRWVR\` inside the game folder: a per-process
log (`grwxr-<pid>.log`) and an optional `grwxr.cfg`.

## Disabling and uninstalling

- Disable temporarily: rename `dxgi.dll` in the game folder (to `dxgi.dll.off`, for
  example). The game then runs completely unmodified.
- Uninstall: run `deploy.bat remove`, or delete `dxgi.dll`, `dxgi_real.dll`,
  `openxr_loader.dll`, and the `GRWVR` folder from the game directory.

## Rules of use

- **Singleplayer or private co-op only. Never PvP, never matchmaking.** The 2026-08-13 title update removed
  Easy Anti-Cheat from the game, and that changes nothing about this rule: the mod is built and tested for the
  campaign, solo or with friends in a private session, and it must never run in a competitive context.
- This repository ships source code only. It contains no game files, no Ubisoft binaries, and no anti-cheat
  components, and it never patches any file of your install; the proxy DLL sits beside the game and is loaded by
  normal Windows DLL search order.
- Use at your own risk. If something looks broken, rename `dxgi.dll` and re-check before blaming the game or
  the mod.

## How it works, briefly

The mod is a `dxgi.dll` search-order proxy. It hooks `IDXGISwapChain::Present`, creates an OpenXR session (on
its own D3D12 device), and locates the engine's camera,
projection, skeleton and weapon code through byte-signature scanning (never hardcoded addresses; a failed scan
logs loudly and leaves the game untouched). Each frame it runs the engine's own camera build twice, once per
eye, with the live headset pose composed onto the game camera, so both eyes are real renders of the same frame.
The body is the game's own skeleton: after the animation has run and before the engine reads the bones, the mod
writes the head, spine, arms, hands and the weapon's mount bone to where your headset and controllers are, and
the engine draws, shadows and shoots from that. The round's origin and direction are read from the drawn barrel.
Everything is one line in `GRWVR\grwxr.cfg`, hot reloaded, and the log names every piece that armed or stood down.

## Credits

- **[mutars/anvilengine2vr](https://github.com/mutars/anvilengine2vr)** (MIT): the
  reference implementation this project is a port of. Its per-game adapter
  architecture, hook targets, and porting guides are the foundation of this work.
- **[elliotttate/vrframework](https://github.com/elliotttate/vrframework)**: the
  field guides that document the technique family for AnvilNext titles.
- **[dariulone/cyberpunk-vr-port](https://github.com/dariulone/cyberpunk-vr-port)**
  (MIT): a sibling architecture for REDengine whose documented lessons on eye
  tagging, pose pairing, and runtime frustum correction directly informed the
  diagnosis of this mod's hardest bug.
- **[pancreations/Halo-MCC-VR](https://github.com/pancreations/Halo-MCC-VR)** (MIT):
  whose notes on Quest runtime double-vision behavior corroborated that diagnosis.
- **[Khronos OpenXR SDK](https://github.com/KhronosGroup/OpenXR-SDK)** (Apache 2.0):
  the OpenXR loader and headers.
- **WildKit**: the per-gun hand spots and the finger shapes on the charging handles
  were taken from the game's own animation data. Discovered with WildKit, a
  community toolkit by Firejumper93.
- **SolKutTeR and [vrforum.de](https://vrforum.de)**, for the
  [thread about this mod](https://vrforum.de/threads/ghost-recon-wildlands-grw-xr.14507/)
  and for bringing German-speaking players to it. That thread is the reason this
  README now exists in German ([README.de.md](README.de.md)).
- **아키아PhD**, for the
  [Naver Cafe post about this mod](https://cafe.naver.com/ca-fe/cafes/27902572/articles/252399)
  and for bringing Korean-speaking players to it. That post is the reason this README
  now exists in Korean ([README.ko.md](README.ko.md)).
- **The community.** Thank you to Ricogs400, Danseldars, N A K Y, Dressler, Thermal,
  Pande4360, Dallas, and the rest of the community for their patience and for testing
  the mod.
- **Special thanks** to CaptainBrannigan, Homard and Sadboi for their help with
  feedback, recommendations and general help with code.
- And a super special thanks to my cat, **Ghibli**, for being an adorable baby.
- Tom Clancy's Ghost Recon Wildlands is the property of Ubisoft. This project is not
  affiliated with, endorsed by, or supported by Ubisoft, and distributes none of
  their work.

## Supporting the project

A few people have asked whether they could donate, so there is now a page for that:
[buymeacoffee.com/firejumper93](https://buymeacoffee.com/firejumper93). Entirely
optional and never required: the mod is free, nothing is gated behind donations,
and donating changes nothing about what you get. It just helps with tools and late
nights, and it is appreciated.

## License

MIT, see [LICENSE](LICENSE). Portions derived from anvilengine2vr, Copyright (c)
2024 mutars, MIT.
