# Ghost Recon Wildlands VR (GRW-XR)

**English** | [Deutsch](README.de.md) | [한국어](README.ko.md) (both describe an earlier release)

A native OpenXR VR mod for Tom Clancy's Ghost Recon Wildlands (AnvilNext 2.0, DirectX 11). True stereo
rendered by the game's own engine, two cameras a frame, injected through a `dxgi.dll` proxy. Your headset is
the camera, the gun is on your controller, Nomad's body is posed from your head and hands. **No game files are
modified, ever.** Singleplayer or private co-op only, never PvP, never matchmaking.

**Download: [Beta 0.7.0](https://github.com/Firejumper93/GhostReconWildlandsVR/releases/latest)**
([GRW-XR-0.7.0-beta.zip](https://github.com/Firejumper93/GhostReconWildlandsVR/releases/download/v0.70.0-beta/GRW-XR-0.7.0-beta.zip)).
Unzip anywhere, run `install.bat`, read `INSTALL.txt`. The installer finds an earlier install and asks before
replacing it. It is a beta: playable from start to finish, with rough edges. See the [changelog](CHANGELOG.md).

**Before you start, four things that are not optional:**

1. **Turn off the Ubisoft Connect in-game overlay and the Steam overlay.** With either on, the first frame
   freezes (black screen, then the game closes). `install.bat` reads both settings and warns you.
2. **Asynchronous Spacewarp off** (Oculus Debug Tool), **SteamVR reprojection off**.
3. **Windows Hardware-accelerated GPU scheduling off**, then restart (Settings, System, Display, Graphics). The
   installer refuses to install while it is on; a graphics driver update can turn it back on.
4. **Never a temporal anti-aliasing mode** in the game's video settings: SMAA or Off.

**Recentre in the headset:** stand straight and hold the **left menu button** for about a second. That
recentres the view, zeroes the lean and takes your standing height for the crouch.

**Loading into the world, the view stays black** while the mod locks the camera onto your character, usually
about 3 seconds, sometimes 10 or more. That is normal, not a freeze.

---

## Contents

- [Features: the VR standard](#features-the-vr-standard)
- [Features: beyond the standard](#features-beyond-the-standard)
- [Controls](#controls)
- [How to use the mechanics](#how-to-use-the-mechanics)
- [The HUD, night vision and thermal](#the-hud-night-vision-and-thermal)
- [Known issues and not yet](#known-issues-and-not-yet)
- [Which game version](#which-game-version)
- [Install](#install)
- [Baseline graphics settings](#baseline-graphics-settings-start-here-before-judging-anything)
- [Building from source](#building-from-source)
- [Rules of use](#rules-of-use), [How it works](#how-it-works-briefly), [Credits](#credits), [License](#license)

Every feature below is on in the shipped `GRWVR\grwxr.cfg` unless it says otherwise, and every one has been
played in a headset on the test machine (RTX 5060 Ti, Quest 3 over Link). The cfg is one commented text file,
reloaded about a second after you save it; the name in brackets is the key that controls each feature.

## Features: the VR standard

What any serious flat-to-VR conversion needs, and how this one does it.

| Feature | How it works here |
|---|---|
| **True stereo** | The game's own engine draws each eye with its own camera every frame (two engine cameras, not alternate eyes). Each eye gets its own projection from the headset, the world is drawn at about 110 degrees so it fills the lenses, and eye separation is the headset's measured IPD. Each picture is shown with the head pose it was built from. (`cam2_stereo`, `eye_tag_lag`) |
| **6DOF head** | The headset is the camera. Your real head turns, tilts, leans, ducks and peeks. A head tilt keeps the picture level and no longer swings the gun. (`head_roll_fix`, `eye_roll`, `hands_level`) |
| **The gun on your controller** | The game's own gun sits on your right controller one to one, with no grip button to hold. Every round starts on the drawn barrel and flies along it, never where you look, scoped shots included. (`wgun`, `shot_dir`, `shot_muzzle`) |
| **Recoil on the gun, never the view** | The game's recoil climb goes onto the gun and your arms at half strength and settles after a burst. Your view never climbs. (`recoil_view`, `recoil_arms`, `aim_pitch_ease`) |
| **Two-hand grip** | Squeeze the left grip at the front of a long gun: the gun then points from your rear hand toward your front hand, and the front hand sits at that gun's own spot on the handguard until you let go. Pistols get a cupped two-hand grip. (`wgun_two_grip`, `wgun_two_zone`, `wgun_clasp`) |
| **A body under the headset, arms by IK** | Nomad's own skeleton is posed from your head and hands after the game's animation. The arms are solved to your hands at your own calibrated arm length, the elbows follow your wrists, and the chest follows your head and both hands with a 25 degree deadzone. Only swimming, vaulting, leg walking and hands on vehicle controls keep the game's animation. (`wgun_arms`, `ik_arm`, `ik_cal`, `torso_hands`, `torso_dead`) |
| **Crouch and lean with your real body** | Duck for real and Nomad's knees bend to your height; past the crouch line the game's crouch follows and stays in step. Leaning tilts the spine first, then shifts the hips over planted feet, and stops at the body's limit. (`stance`, `crouch_cp`, `crouch_loop`, `leg_ik`, `lean_hips`) |
| **Room scale** | Walk in your room and the character walks under you, stopped by walls. Not in vehicles, in the air, while sprinting or in menus. F9 toggles it. (`roomscale`) |
| **Smooth turn, even steps** | The right stick turns you at 190 degrees a second, run by the mod so every step is even and your whole body turns with you. There is no snap turn in this release. (`stick_turn`, `stick_turn_rate`) |
| **Holsters and body slots** | Spots on a body under your head that turn with you and drop when you crouch: pistol on the right thigh, primary over the right shoulder, the second long gun over the left shoulder, a magazine pouch on the chest, the grenade on the left thigh, night vision beside the left ear. The controller taps as your hand enters a spot. Draws, stows and gun-to-gun swaps are instant. (`weapons3`, `holster_draw`, `swap_instant`, `holster_swap`, `slot_fixed`) |
| **Manual reload** | Tap B and the magazine drops (flick your wrist and it flies). Take a fresh one from the chest pouch and push it into the well. Rounds left: loaded on seating. Empty: pull the charging handle or rack the slide with your left hand. The game no longer reloads an empty gun behind your back. (`reload_manual`, `reload_fill`, `charge_handle`, `charge_trigger`, `autoreload_off`) |
| **Menus and the map in VR** | Every menu (map, pause and its pages, the Ghost Room, loading screens) shows on one flat screen fixed in the room where it opened, 2 m ahead. Point a controller for a dot and a beam, squeeze the trigger to click, scroll lists with the right stick, change tabs with the grips. The map uses the game's own pad controls. (`menu_room`, `menu_pointer`, `menu_bumpers`, `menu_stick`, `menu_map_pad`) |
| **Scopes** | Raise a magnified optic to your right eye and that eye draws the scope at the optic's own zoom while the other eye stays open; no extra camera, so the frame rate holds. Red dots and holographic sights show the game's own reticle in the glass, zeroed like the real thing. (`scope_borrow`, `scope_zero`, `reticle`) |
| **Recentre and height** | Hold the left menu button about a second: recentre, the lean zeroed, your standing height taken. Hold it three seconds to redo the arm calibration. (`bind_menu_hold`, `height_lock`) |
| **Haptics** | Pulses on every shot, on the magazine out and seating, on entering a holster or pouch, on a recentre and a crouch tap, and a soft tick when your hand can reach a charging handle. (`haptics`, `charge_reach_tick`) |
| **Fixed foveated rendering** | Full shading in the centre, coarser toward the lens edges, a separate mask per eye. NVIDIA only; does nothing on AMD. F7 toggles it. (`ffr`) |
| **Vehicles** | Get in without a camera snap, your head free to look and lean (up to 0.35 m), cars level, aircraft banking once clearly flying; the triggers and grips are the game's vehicle controls in a seat. (`veh_continuous`, `veh_bank_policy`, `veh_head_pos`, `bind_seat_table`) |
| **A ready cfg, a settings panel** | One commented `grwxr.cfg`, an F1 panel in the headset with presets, and the installer's render size choice. |

## Features: beyond the standard

Things this mod does that most conversions do not.

- **Night vision and thermal in both eyes.** The goggle effect runs in both eye cameras, in the right mode for
  each. (`cam2_goggle_sync`)
- **The HUD in both eyes**, at about 2 m, with the minimap pulled in from the corner so it sits in the clear part
  of the lens at full size. The world markers and the vehicle HUD are shifted per eye so they point at their
  real spot. (`hud_eye`, `hud_eye_pull`) The compass and the objective text are still left-eye only for now.
- **Charging handles on every rifle and SMG, pistol slides, the HK slap, LMG feed covers.** Each handle has its
  own knob and travel. Grab with the left trigger from 8 cm, pull to the stop, let go. Pistol slides lock back on
  empty and a tap of A sends them home. The MP5 and PSG1 handle can be locked in its notch and slapped down. LMGs:
  lift the feed cover, drop and seat the box, close the cover, pull the handle. (`charge_all`, `charge_slide`,
  `charge_hk_slap`, `charge_lmg`, `slide_release_a`)
- **The game's own finger shapes** on every handle and the front hand at each long gun's own spot, both taken
  from the game's animation data. Discovered with WildKit, a community toolkit by Firejumper93.
- **Suppressor on and off by hand.** Left hand at the muzzle end, squeeze grip and trigger together; the game's
  own screw-on animation plays. No aiming, no d-pad. (`supp_gesture`)
- **Fire mode with a chord**: right grip plus A, one switch per press. (`bind_shift_a`)
- **The magazine throw.** The ejected magazine leaves the well with your wrist's motion, bounces at your feet and
  vanishes after a few seconds or when you take a fresh one. (`mag_throw`)
- **The pistol in the driver's seat.** Double-click the right stick to draw, again to put it away; the trigger
  fires, the left stick forward is the gas, X refills it. (`driveby_draw`, `driveby_reload`)
- **Helicopter and plane guns follow your gaze** inside a 45 degree cone from the aircraft's line and hold at the
  edge past it. (`heli_gaze`)
- **A barrel dot on 1x red dots** the game does not name, drawn on the barrel's line in both eyes while your left
  hand holds the gun. (`bore_dot`)
- **The drone in stereo**: hold Y, the view blinks into the drone, the picture sits flat in front of you, flown
  on the sticks. (`drone_free`, `drone_fixed`)
- **Arm calibration to your body.** Once per launch at the main menu a voice asks for a T-pose, then each
  controller on its own shoulder; saved to `GRWVR\grwxr-cal.txt`, and Nomad's arms are drawn at your length.
  (`ik_cal`, `ik_arm`)
- **The load-in.** The world stays black until the camera is locked on your body and stereo is up, then fades in.
  Fast travel, loads and respawns hold a still picture instead of the fly-over. (`load_hold`, `travel_hold`)
- **Co-op view guard.** The view stays on your own character through joins, deaths and respawns. (`pin_master_only`,
  `pin_sticky`)
- **The order wheel flat in both eyes**, with a right-stick flick to step the option. (`wheel_scene`, `wheel_rstick_sub`)
- **Melee by a punch**: a fast forward jab of the right hand with the trigger slack. (`bind_punch`)
- **A monitor view for recordings**: one eye, centred, never the split screen. (`desk_mono`, `desk_center`)
- **Smoothness measured build by build.** On the test machine the frame time median is 72 fps, the headset's own
  rate; every change that could cost smoothness is tested against a kept reference before it ships.

## Controls

Touch controllers, right-handed. A and B are on the right controller, X, Y and the menu button on the left.
"Tap" is a press released within about 0.4 s; "hold" is longer. The right grip is the **shift** button on
foot: it holds no gun, the gun follows your right controller without it.

### On foot

| Input | Action |
|---|---|
| Left stick | Move. A real step in your room also moves you (room scale). |
| Left stick click | Tap: sprint. Hold: the order wheel (left stick picks, a flick of the right stick steps the option, A gives the order, B cancels). |
| Right stick | Turn (smooth, your whole body turns). Pitch is your head only. |
| Right stick click | Tap: crouch toggle. Hold: prone. |
| Right trigger | Fire. |
| Left trigger | Nothing on its own on foot. With a sight at your eye: mark. With the left hand on a charging handle or slide: grab it. With the left hand at the muzzle plus the left grip: suppressor on or off. |
| Left grip | Your left hand's grab: the handguard (two-handed hold), the pistol (two-hand grip), a magazine from your chest, an LMG feed cover, a body spot. |
| Right grip | Shift (below), and the right hand's grab at body spots. |
| A | Vault, jump, interact in menus. A pistol locked back on a fresh magazine: tap A for the slide release. |
| B | Quick tap with a gun in hand: drop the magazine. B never crouches on foot. In menus, the map, the order wheel and the lobby: back. |
| X | Tap: the game's own reload. Hold: interact, get in and out of vehicles. |
| Y | Tap: map. Hold: deploy the drone. |
| Right grip + A | Fire mode, one switch per press. |
| Right grip + X | Night vision. |
| Right grip + left stick click | A marker into the log with a buzz (for bug reports: press it when something looks wrong). |
| Menu button | Tap: pause. Double tap: map. Hold about a second: recentre (standing straight; it takes your height). Hold three seconds: redo the arm calibration. |

### Your body (reach there and squeeze the grip; the squeeze must start at the spot)

| Spot | Action |
|---|---|
| Right thigh | Draw the pistol. Pistol in hand: squeeze there and let go to holster it. |
| Over the right shoulder | Draw your primary; stow the same way. |
| Over the left shoulder | Draw your second long gun; stow the same way. |
| Any spot, a gun in hand | Squeeze at another gun's spot to swap straight to it. |
| Upper left chest | Take a magazine (left hand). Let go away from the gun to put it back. |
| Left thigh | Grenade: squeeze to ready, let go to throw. |
| Left side of the head | Night vision on or off (left hand). |
| A fast forward jab of the right hand | Melee. Finger off the trigger. |

### Vehicles

| Input | Action |
|---|---|
| X held | Get in, get out. |
| Both triggers | The game's own: gas, brake and reverse; ascend and descend in aircraft. |
| Left grip, right grip | The game's bumpers (the rudders in aircraft). No shift layer, no body spots and no magazine gestures in a seat. |
| Right stick double-click (driver) | Draw the pistol; again to put it away. With it out: the right trigger fires, the left stick forward is the gas, X refills it. |
| Your head | Free: look around and lean to the window. In helicopters and planes the mounted guns aim where you look. |

### Menus and the map

| Input | Action |
|---|---|
| Point a controller | A white dot and a thin beam where you point. The hand whose trigger you pulled last points. |
| Trigger, A | Click where the dot is. |
| Right stick up and down | Scroll the list under the dot. |
| Left grip, right grip | The tabs (left, right). |
| B | Back. |
| Map | The pointer stands down and the gamepad works as the game ships it: left stick moves the cursor, A selects, hold A to fast travel, right trigger zooms in, left trigger zooms out, the grips change tabs. |
| Hold the menu button | Brings the menu screen back in front of you (it otherwise stays where it opened). |

### Drone

| Input | Action |
|---|---|
| Y held | Deploy. The view blinks into the drone. |
| Sticks | Fly. Your head does not steer it. |
| Left stick click | Mark what the drone looks at. |
| B, left trigger | The game's own (altitude, zoom). |

### Keyboard (read even when the game window is not in front)

| Key | Action |
|---|---|
| Home, Space | Recentre (Space also jumps in the game). |
| F1 | The settings panel in the headset (presets load from its Presets page and replace `grwxr.cfg`; one backup kept per session). |
| F2 | First person off and on (it turns on by itself). |
| F4 | Standing height: press and stand straight for four seconds. |
| F7 | Foveated rendering on and off (NVIDIA only). |
| F9 | Room scale on and off, five seconds after the press. |
| F10, F11 | View 1 cm lower, higher. |
| Numpad 0, Numpad . | Test keys, **off in this release** (`testkeys = 1` in the cfg turns on invincible and detection off; for testing, not for play). |

## How to use the mechanics

**Reload a rifle, SMG or pistol**

1. Tap B: the magazine drops (flick your wrist and it flies).
2. Left hand to the pouch on your upper left chest. You feel a tap as you enter it. Squeeze the left grip and hold.
3. Bring the magazine up into the magazine well under the gun. It seats with a tick.
4. Rounds left: the gun is loaded now. Empty: rack it (next).
5. X is still the game's own reload if you want it.

**The charging handle**

1. Bring your open left hand to the handle (AR: left of the receiver; MP5: left side; AK: right side; G36: top). A soft tick means it is in reach.
2. Pull and hold the **left trigger** (not the grip). The fingers take the game's own shape for that handle.
3. Pull back to the stop and release the trigger: it springs home and chambers.
4. MP5 and PSG1: at the stop, lift the handle into its notch and it stays open. After the new magazine, slap it down with an open hand, or grab it and let go.

**Pistol slide**

1. Empty, the slide locks back.
2. Seat a fresh magazine, then rack the slide from its rear with the left trigger, or tap A once.

**LMG box change**

1. Grab the feed cover on top of the receiver with the left grip and lift; past halfway it stays open.
2. Tap B to drop the box. Seat the new box (only with the cover open).
3. Close the cover, then pull the charging handle.

**Two hands on the gun**

1. Put your left hand on the front of the gun, ahead of the magazine well.
2. Start a fresh left grip squeeze there. The hand takes the gun's own spot on the handguard, and the gun now points from your right hand toward your left.
3. It holds however far you move until you release the grip. The same squeeze on a pistol gives a cupped two-hand grip.

**Holsters**

1. Pistol: right hand to your right thigh and squeeze; it is in your hand at once. Primary: over your right shoulder. Second long gun: over your left shoulder.
2. To put a gun away, bring it to its own spot, squeeze and let go.
3. With a gun in hand, squeeze at another gun's spot to swap straight to it. From empty hands the game plays its own draw of exactly that gun.
4. Grenade: left hand to the left thigh, squeeze to ready, let go to throw. Nothing works in a vehicle.

**Suppressor and fire mode**

1. Suppressor: left hand at the far end of the barrel, squeeze the left grip and the left trigger together. The game's screw-on or screw-off animation plays.
2. Fire mode: hold the right grip and press A, one switch per press.

**Menus, the map, fast travel**

1. Tap the menu button for pause; tap Y or double-tap the menu button for the map.
2. The screen stays fixed in the room where it opened. Hold the left menu button to bring it in front of you.
3. Pages: point, squeeze the trigger to click, right stick to scroll, grips for the tabs, B for back.
4. Map: left stick moves the cursor, A selects, RT zooms in, LT zooms out. Fast travel: cursor on a rally point and hold A. The picture holds still until you are back in your body.

**Night vision and thermal**

1. Left hand beside your left ear, squeeze the grip, as if flipping goggles down. Or right grip plus X.
2. The same again turns it off. Both show in both eyes.

**Recentre and calibration**

1. Stand straight, look ahead, hold the left menu button about a second. Use this, not the headset's own recentre (the Meta button recentre moves the floor and makes you shorter).
2. Arm calibration, once per launch at the main menu: a voice asks you to stand with both arms straight out to the sides. Hold both grips until it says "captured" (about 3 s). Then touch each controller to its own shoulder, grips held, until "captured" again. Saved to `GRWVR\grwxr-cal.txt`; hold the menu button three seconds to redo it.

**Vehicles**

1. Hold X to get in or out. The view continues without a snap; look around and lean freely.
2. Driver's seat pistol: double-click the right stick to draw, and again to put it away.
3. In helicopters and planes the mounted guns aim where you look, within 45 degrees of the nose.

## The HUD, night vision and thermal

- The HUD is drawn in **both eyes** through the game's own UI pass, on a plane about 2 m ahead and a little below
  eye level, at 0.6 of its native size so the whole layout fits both lenses. The minimap and its icons are pulled
  in from the bottom right corner to the clear part of the lens at full size (`hud_eye_pull`; 1.0 leaves them in
  the corner). The world markers and the vehicle HUD are shifted per eye so they sit on their targets.
- **The compass and the objective text are in the left eye only for now.** The game draws them once a frame; the
  mod's second render for them is the next step.
- Turn single HUD elements on or off in the game's own Options, HUD.
- Night vision and thermal run in both eyes (`cam2_goggle_sync = 4`). Their look is the game's own.
- The crosshair is off: aim with your sights.

## Known issues and not yet

- **World markers in vehicles.** The game places its objective and enemy markers from the car's camera, so in a
  vehicle they sit off where you look; on foot they are right. A fix is in this build behind `marker_cam = 2`
  but **has not been tested yet**; it ships off (`marker_cam = 0`). Measurement only: `marker_cam = 1`.
- **The compass and the objective text** are in the left eye only (above).
- **Right-handed only.**
- **Temporal anti-aliasing and DLSS** are not supported: use SMAA or Off. Per-eye TAA is in research.
- **The menu screen is one size** (45 degrees tall). A tighter crop cut off the map's tabs, so it is off.
- **Co-op** is not retested on the recent builds; the view guard is from an earlier release.
- **The parachute view and the drone** have had fewer test hours than the rest.
- **Dense fights cost frames**: 58 to 68 fps in a dense city on the test machine. Lower the render size
  (`install.bat` again) before anything else.
- **The NPC-piloted stub-wing transport helicopter** has no first-person view.
- **The headset can go black mid-session** on a Meta runtime hiccup; it happens in other games too. Take the
  headset off and on, or recentre.
- **Your antivirus may flag `dxgi.dll`** for the hooking technique (see How it works).

Report what you find: [open an issue](https://github.com/Firejumper93/GhostReconWildlandsVR/issues) with
your GPU, headset and runtime, what you did and what happened, and attach `GRWVR\grwxr-<numbers>.log` (the one
with digits in the name). Other GPUs, headsets and runtimes, AMD and Intel cards and the Ubisoft Connect and
Epic editions are thinly covered: reports that it simply worked are as useful as reports that it did not.

## Which game version

| Game update | `TimeDateStamp` | Supported |
|---|---|---|
| **Title Update 25, 2026-09-15** (Steam build 25120584) | `6A99768A` | **yes, this is the one the mod is built and played on** |
| the 2026-08 executables and the 2023 builds | see the source's `GameBuild` table | tables exist from earlier releases; not re-tested since TU25 |

The mod pins itself to executables it recognises and never guesses at addresses. On an unrecognised build it
installs nothing and logs `build pin: UNKNOWN GRW.exe binary` while the game runs flat. That is the check
working, not a crash.

## Install

You do not need to build anything. Download
**[the latest release](https://github.com/Firejumper93/GhostReconWildlandsVR/releases/latest)**
and follow these steps.

1. **Set your game resolution first.** Launch the game flat once and set a resolution your card is
   comfortable with. Too high a setting can crash the game before the menu ever appears, and that looks exactly
   like the mod failing when it is not.
2. **Unzip the release anywhere** and run **`install.bat`**. It finds the game by itself (Steam libraries,
   Ubisoft Connect, or the folder it is sitting in) and asks you for a VR render resolution. If it cannot find
   the game it asks you for the path.
3. **If the game lives somewhere Windows protects**, such as `C:\Program Files`, right-click `install.bat` and
   **Run as administrator**. Without that the files do not copy and the game starts without the mod, with no
   error to tell you so.
4. **Set your OpenXR runtime** to the one you actually use (Meta Quest Link, Virtual Desktop, or SteamVR)
   before launching.
5. **Asynchronous Spacewarp off** (Oculus Debug Tool, or Virtual Desktop's own settings) and **SteamVR
   reprojection off**. The mod paces frames itself and these fight it.
6. **Windows "Hardware-accelerated GPU scheduling" off**, then restart. `install.bat` checks it and **will not
   install while it is on**; a graphics driver update can turn it back on.
7. **Launch the game.** First person turns itself on a few seconds after you load in. Press **F1** for the
   settings panel.

`INSTALL.txt` inside the zip is the full manual: every control, every setting, the graphics baseline,
troubleshooting, and how to report a problem. To remove the mod, run `uninstall.bat`.

**If the mod has never started for you** (black screen, then the game closes a few seconds later): that is the
in-game overlay, see the top of this page. If it still happens with both overlays off, send the log.

## Baseline graphics settings (start here before judging anything)

This is the tested baseline. Test against it before reporting a graphics or performance problem, because two
of these settings (window mode and anti-aliasing) can silently cost half the frame rate.

In-game video settings (these write to `GRW.ini` in `Documents\My Games\Ghost Recon Wildlands`):

| Setting | Value | Why |
|---|---|---|
| Resolution / window | 1920x1080, Fullscreen (`WindowMode=1`) | The mod renders internally at the VR size regardless of the desktop size. A bordered window locks the game to your monitor's refresh rate and can halve the frame rate |
| Frame rate limit | 72 (`FpsLimit=72`) | Matches the Quest 3 refresh the mod paces to |
| Supersampling | 1.00 (`Supersampling=1.00`) | The tested setting; lower it only if your card cannot hold 72 fps |
| Anti-aliasing | **SMAA or Off. Never a temporal (TAA) mode** (`AntiAliasingMode=3` is SMAA, `4` SMAA plus FXAA, `0` off) | Temporal AA smears and reads as heavy jitter in the headset, and it is expensive |
| Motion blur | Off | Smears under head tracking |

Two traps worth knowing, both observed on the test system:

- **The game rewrites `GRW.ini` when you apply anything in its menus**, and it has silently wiped `FpsLimit`
  doing so. After any in-game menu apply, re-check the ini.
- **Old saves can carry old settings with them.** A save from before this baseline loaded with TAA enabled
  and read as "the mod got laggy". If performance suddenly looks wrong, check the anti-aliasing setting first.

The mod writes its runtime files to `GRWVR\` inside the game folder: a per-process log (`grwxr-<pid>.log`),
the cfg (`grwxr.cfg`) and your arm calibration (`grwxr-cal.txt`).

## Building from source

The source in this repository is a snapshot from an earlier release (October 2026); the shipped binary is
newer. A fresh snapshot follows when the experimental work in the current tree has settled.

1. Download the OpenXR SDK loader release from https://github.com/KhronosGroup/OpenXR-SDK/releases (tested
   with 1.1.61). Place it so these paths exist:
   - `tools/xr_probe/extern/include/openxr/openxr.h`
   - `tools/xr_probe/extern/lib/openxr_loader.lib`
   Keep the loader's `openxr_loader.dll` from the same release; you will copy it to the game folder.
2. If your Visual Studio is not at the default path, edit `VCVARS` at the top of `build.bat` (it tries
   Visual Studio 18 Community, then 2022 Community).
3. Run `build.bat`. Output: `build\dxgi.dll` (the script prints its SHA256).
4. Close the game. If it is not at `C:\Steam\steamapps\common\Wildlands`, edit `GAME` at the top of
   `deploy.bat`. Run `deploy.bat auto`: it verifies the game is closed, copies `dxgi.dll` into the game folder,
   creates `dxgi_real.dll` there (a local copy of your own `C:\Windows\System32\dxgi.dll`, used for export
   forwarding) and byte-compares the result.
5. Copy `openxr_loader.dll` into the game folder next to `GRW.exe`, set the baseline graphics settings, and
   launch through Steam. The headset does not need to be awake before launch: the mod arms itself when it wakes.

Optional: presets. Make a `GRWVR\presets\` folder and put whole copies of `grwxr.cfg` in it; the F1 panel's
Presets page loads them.

## Disabling and uninstalling

- Disable temporarily: rename `dxgi.dll` in the game folder (to `dxgi.dll.off`, for example). The game then
  runs completely unmodified.
- Uninstall: run `uninstall.bat`, or delete `dxgi.dll`, `dxgi_real.dll`, `openxr_loader.dll` and the `GRWVR`
  folder from the game directory.

## Rules of use

- **Singleplayer or private co-op only. Never PvP, never matchmaking.** The 2026-08-13 title update removed
  Easy Anti-Cheat from the game, and that changes nothing about this rule: the mod is built and tested for the
  campaign, solo or with friends in a private session, and it must never run in a competitive context.
- This repository ships source code only. It contains no game files, no Ubisoft binaries, and no anti-cheat
  components, and it never patches any file of your install; the proxy DLL sits beside the game and is loaded
  by normal Windows DLL search order.
- Use at your own risk. If something looks broken, rename `dxgi.dll` and re-check before blaming the game or
  the mod.

## How it works, briefly

The mod is a `dxgi.dll` search-order proxy. It hooks `IDXGISwapChain::Present`, creates an OpenXR session, and
locates the engine's camera, projection, skeleton, UI and weapon code through byte-signature scanning (never
hardcoded addresses; a failed scan logs loudly and leaves the game untouched). Each frame it runs the engine's
own camera build twice, once per eye, with the live headset pose composed onto the game camera, so both eyes
are real renders of the same frame. The body is the game's own skeleton: after the animation has run and before
the engine reads the bones, the mod writes the head, spine, arms, hands and the weapon's mount bone to where
your headset and controllers are, and the engine draws, shadows and shoots from that. The round's origin and
direction are read from the drawn barrel. The HUD and the goggle effects are carried into the second eye inside
the engine's own passes. Everything is one line in `GRWVR\grwxr.cfg`, hot reloaded, and the log names every
piece that armed or stood down.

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
  README exists in German ([README.de.md](README.de.md)).
- **아키아PhD**, for the
  [Naver Cafe post about this mod](https://cafe.naver.com/ca-fe/cafes/27902572/articles/252399)
  and for bringing Korean-speaking players to it. That post is the reason this README
  exists in Korean ([README.ko.md](README.ko.md)).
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
