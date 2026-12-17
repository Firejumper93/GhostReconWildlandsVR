# Changelog

All notable user-facing changes to the mod. Internal build IDs (10m, 11a, 12c and
so on) are the development ledger's numbering and appear here so bug reports can
name an exact build. Entries are verified in the headset on the test system unless
marked otherwise.

## Beta 0.7.0 (tag v0.70.0-beta, 2026-12-17): the HUD, night vision and thermal in both eyes, menus done

**Builds 649 to 712.** Everything below was played in the headset on the test machine, and is on in the shipped `grwxr.cfg`.

- **Night vision and thermal in both eyes** (710, `cam2_goggle_sync`): the goggle effect runs in both eye cameras.
- **The HUD in both eyes** (707, `hud_eye`; 711, `hud_eye_pull`): the game's HUD drawn in both eyes through its own UI pass, about 2 m ahead and a little below eye level, the whole layout inside both lenses; the minimap and its icons pulled in from the bottom right corner to the clear part of the lens at full size; the world markers and the vehicle HUD shifted per eye onto their targets. The compass and the objective text are still left-eye only.
- **Menus done** (692 to 702, `menu_room`, `menu_cursor_fit`, `menu_quiet`, `menu_stick`, `menu_map_pad`, `menu_bumpers`): every menu on one flat screen fixed in the room where it opened, 2 m ahead; the grips are the tabs, the right stick scrolls lists, the trigger or A clicks, B goes back; the map on the game's own pad controls (left stick cursor, A select, hold A fast travel, RT / LT zoom); the left trigger reaches the game in menus and on the map again (701).
- **Charging handles and slides on the left trigger** (686 `charge_trigger`, 687 `charge_wide`): take, hold, let go, never the grip, from 8 cm on every gun; while a gun waits to be charged an open left hand near the handle takes the handle, not the front grip (680 `charge_claim`).
- **Holsters**: gun to gun at the slots (674 `holster_swap`); a draw from empty hands plays the game's own draw of exactly that gun (679 `draw_exact`); the slots on a fixed body under the head that drop with the crouch (663 `slot_fixed`), the pouch taps the hand (664), a few centimetres of leave margin (665).
- **The manual reload's fill acknowledged** every time (662 `reload_fill_ack`).
- **Arm calibration** once per launch at the main menu, a T-pose then each controller on its own shoulder, saved to `GRWVR\grwxr-cal.txt` (671, 675 `ik_cal`); Nomad's arms drawn at your length (673 `ik_arm`); with empty hands the arms follow the controllers directly (668 `unarmed_raw`) and the right forearm takes the hand's roll (672 `twist_r_empty`); the chest turns toward both hands (670 `torso_hands`).
- **Vehicles**: the right stick click no longer changes seats under the driver's pistol draw (683 `seat_r3_off`); a rare bad pointer at a vehicle exit is caught (684).
- **The monitor mirror** shows the left eye, centred (659 `desk_mono_eye`).

**Known:** in a vehicle the world markers sit off where you look (the game places them from the car's camera). A fix is in the build behind `marker_cam = 2` but has not been tested yet; it ships off (`marker_cam = 0`).

## Beta 0.6.0 (tag v0.60.0-beta, 2026-12-14): point at menus, recoil on the gun

**Builds 637 to 648.** Everything below was played in the headset on the test machine, and is on in the shipped `grwxr.cfg`.

- **Menus by pointing** (648, `menu_pointer`): a white dot and a thin beam where you point, a trigger squeeze clicks there. The hand whose trigger you pulled last points; the other hand's first pull only takes over. While you point at a menu the triggers do nothing else. The map, the pause menu and its pages, the Ghost Room.
- **Menu pages stay flat** (645, `menu_pages`): loadout, skills and options pages opened from the map or the pause menu no longer zoom in and run off the edges after a few seconds, and no longer go black.
- **The Ghost Room** (647, `ghost_room`): on the flat menu screen from the moment it appears until the loading screen; no black screen, no doubled or off-center picture.
- **Rounds out of the barrel you see** (640, `shot_muzzle`): long guns no longer hit to the right.
- **Recoil on the gun, not the view** (641 `recoil_view`, 642 `recoil_arms`): the game's climb no longer lifts your view; the gun and your arms climb by half of it instead, and the rounds follow the barrel.
- **No view jump after a burst** (643 `aim_pitch_ease`, 644 `aim_handback`).
- **Head tilt** (637 `eye_roll`, 638 `hands_level`): tilting your head no longer tilts the gun the other way, and the 3D picture stays right.
- **Lean** (639, `lean_hips`): the lean splits between the upper body and the hips; past both limits the body stops.

**Known issue:** the pistol in the driver's seat can sit off your hand if you have not held the pistol on foot earlier in that session (the seated hold is learned from your on-foot pistol). Draw the pistol on foot once before you drive.

## Beta 0.5.1 (tag v0.50.1-beta, 2026-12-13): a hotfix

The same build 632 as Beta 0.5.0, with `fg_loop = 0` and `lens_mask = 0` in the shipped `grwxr.cfg`: on one tester's PC they gave a multicolored, static, frozen picture in the headset. Already on 0.5.0: set both to 0 in `GRWVR\grwxr.cfg` and restart the game, or reinstall.

## Beta 0.5.0 (tag v0.50.0-beta, 2026-12-12): the first beta, playable, expect minor bugs

**Builds 441 to 632.** The first public release since v0.30.0 (the staged v0.49.0-beta was never published; its
content is folded in here). The tag reads v0.50.0-beta only so it sorts after v0.30.0; the version is Beta 0.5.0.
Playable from start to finish; a beta: expect minor bugs and changes between versions. Everything below was played in
the headset on the test machine.

- **Gun handling by hand**: the manual reload (the magazine dropped with a quick B, a fresh one from the chest, seated
  in the well); the charging handle on every rifle and SMG (624), pistol slides racked and locked back on empty (625),
  the slide release on a tap of A (629), the HK slap on the MP5 and PSG1 (630), the tick in reach (628), the game's own
  finger shapes on the handles (627); rounds left fill when the magazine seats (623); the game no longer reloads an
  empty magazine gun by itself (622).
- **Two hands**: the front hand at each long gun's own spot (631, from the game's animation data, discovered with
  WildKit, a community toolkit by Firejumper93), the pistol's cupped two-hand grip (618), the left elbow from tracking
  (603, 608).
- **Holsters by reach, on**: right thigh pistol, a long gun over each shoulder, instant swaps.
- **Scopes zeroed**; the barrel dot on 1x red dots while the left hand holds the gun.
- **The camera**: black while loading, faded in on your own character (607); the player's body caught at its own update
  (605); true stereo from the first load (606); co-op keeps the view on your own character.
- **Controls**: fire mode on right grip + A (575, 580); the suppressor by the left hand at the muzzle (575); grenades
  from the left thigh only (the right grip + right trigger grenade removed); the old numpad hotkeys removed (620),
  presets from the F1 panel; test keys built in and off (619).
- **Menus and the lobby** (632): B is back / cancel in menus, the map, the order wheel and the lobby (the quick-B eject only in
  the world); the lobby after the main menu is never held black: only the world goes black while the camera locks onto
  your character (usually about 3 seconds, sometimes 10 seconds or more).
- **The installer** refuses to install while Windows "Hardware-accelerated GPU scheduling" is on, checking the setting
  and the live state (a pending restart counts as on).
- Smooth stick turn, vehicles, the driver's pistol, the parachute, menus in both eyes, haptics (from the 0.49 work).

## v0.13.0 (2026-10-12): the body

**Builds 132 to 302.** The releases between v0.9.1-test2 and this one (v0.10.0-test1, v0.11.0, v0.11.1,
v0.11.2-test1, v0.12.0-test1) are described on their release pages; this entry covers what this build adds
over v0.12.0-test1, all of it played in the headset on the test machine, including a full outpost.

**The upper body turns with the head** (builds 294 to 298). Every bone from the spine up, backpack and gear
included, rotates about the head with a 45 degree dead zone, catching up to the middle of the zone at 240
degrees a second, weighted a little toward where the right hand points, clamped at 70 degrees against the legs.

**Lean and limited roomscale** (build 300). The head's tracked offset since the recentre moves the view with a
soft limit of about 0.40 m horizontally; the upper body hinges about the spine toward it, and the camera takes
the hinge back out of the head bone it reads so the view never depends on the body. Holding the left menu
button 800 ms recentres (a short press is still Start).

**Crouch from the real head** (builds 301, 302). The build 205 stance loop is on by default, with its threshold
in metres of real drop below the standing height (`crouch_drop` 0.25, `crouch_rise` 0.10). The standing height
is the average 1 to 4 s after a recentre and is accepted only when it is within 0.10 m of the tallest this
session, so a crouched recentre does not break it. Prone stays on the button.

**The view is level** (builds 290, 291): the engine pitch baseline is taken absolute (gravity referenced) at the
first live frame and after every recentre, vehicle exit or non-live stretch, with a drift net.

**Recoil on the gun and hands, never the camera** (build 292). **The left elbow leans down two-handed** (299).
**The arms are placed from the camera that draws them** (282) and **carried toward the hand** so the arm is never
past full extension (283, 284), with the elbow side low-passed (285).

**Installer: in-game overlay check.** `install.bat` reads the Ubisoft Connect overlay setting (`settings.yaml`)
and Steam's per-game overlay switch (`localconfig.vdf`) and warns before installing. The Ubisoft overlay plus
any Present hook freezes the first frame (bisected on a second PC, 2026-10-11); nothing is written to either.

**Known:** sprint on L3 is taken by the overlay toggle; holsters and gesture reload are not built; a fitted
magnified scope does not work; one run showed rounds pulled toward the gaze, not reproduced since.

## v0.9.1-test2 (2026-08-22, TEST RELEASE): the current game version works again

**Builds 106-131.** Not tested as a packaged release. Everything below was run in
a headset in pieces; the assembled zip was not.

**The 2026-08-19 game update is supported** (`TimeDateStamp 6A7C5143`). An offline
byte comparison proved that update re-stamped and re-wrapped `GRW.exe` without
moving anything the mod uses: all 51 pinned sites are byte-identical at the same
addresses, both Ansel import slots and the XInput shadow slot included, and the
head-setter signature still hits exactly once, landing on the same function. The
address table is therefore the 2026-08-13 table with only the identity changed, and
every install still verifies the bytes at runtime before writing.

**The 2026-08-13 "Last Rites" table is in this repository's source for the first
time.** It shipped in the v0.9.0-test1 zip on 2026-08-16, but that tag was never
merged into `main`, so the front page still showed v0.8.5-era code. Five address
tables now ship: two 2023 builds, the late-July 2026 update, 2026-08-13, and
2026-08-19.

**Head hiding in first person is restored.** Out since v0.7.0 because the engine's
head-visibility function had been recompiled rather than moved. Re-derived
2026-08-15 by constraining on a class method table whose slot-function pointer
occurs exactly once in the 411 MB executable, corroborated against the verified
2017 original, and reproduced on the three older binaries. It arms on both current
executables (`hide: armed` in the log).

**The first-person head-bone anchor was re-confirmed in the headset** on the
2026-08-19 build, 2026-08-22: 6400 head-bone reads, zero rejects, the pin never
moved, 72 fps median. Two of our own bugs had been disarming it: turning first
person on cleared the resolved player object, and the player resolve trusted
whichever component initialised last instead of testing for a Head bone.

**An in-headset settings panel on `F1`,** driven with the controller. The panel
polls the controller itself rather than waiting for the game to poll XInput, which
is what finally made it usable: in the confirming run the game polled XInput zero
times during the window the panel was being driven.

**Whole-config presets on the numpad.** `GRWVR\presets\*.cfg` load one per digit,
`1`..`9` then `0`, ten per bank, with the panel paging between banks. Each load
speaks its name and logs a key-by-key diff. Two things to know: **every digit now
replaces your entire config**, where most of them previously did nothing, and
**loading is additive**, so a preset must be a whole copy of `grwxr.cfg` or the
keys it omits keep the previous preset's values. The mod warns and names every
missing key.

**The eye sign was inverted, and the shipped stereo values change because of it.**
A controlled A/B in the headset on 2026-08-22, toggling only `ipd_swap` three
times at `ipd_scale = 1.00`, came out in favour of `ipd_swap = 1`. The shipped
config now carries `ipd_scale = 1.00` and `ipd_swap = 1`. This is "better, tested
once", not "correct", which is why the swap is the first row on the panel.

**The `ipd_scale` range was a guess and is now bounded by what actually breaks.**
It was clamped 0.30..1.50 with a comment asserting no legitimate value existed
outside it; a working value of 0.05 was in use at the time. The band is 0.00..3.00.

**Four settings-panel buttons never did anything.** First person toggle, Recenter
view, Weapon draw census and Skinning palette capture set a flag that nothing in
the tree read, for as long as the page had existed. All four are wired now.

**Known bug, shipped:** the two-handed hold flips 180 degrees on hand jitter, so
the gun appears to split and reform and reads as reversed. The front-hand test has
no deadband and no hysteresis; one instrumented 90-second run recorded 5466 flips
across 61% of two-hand frames. Root cause found, not fixed. Workaround
`wgun_twohand = 0`.

**Also in this release:** spoken feedback for key presses and guided test runs
(`voice`), a live tuner on Insert / Page Up / Page Down / Delete, the front-hand
detection that measures which hand is forward instead of assuming, first person
moved from Numpad 8 to `F2`, and a startup key banner that is generated from what
the keys actually do after the previous one spent a build advertising a key that
had become an empty preset slot.

Built with the Visual Studio `\18\` toolchain, the same one used through v0.7.0.
Issues #2 and #3 have not been tested against this build.

**Easy Anti-Cheat was removed by the 2026-08-13 update.** Confirmed from inside the
game process, not just from the files on disk. This does not change the mod's
scope: it remains singleplayer only. Denuvo is unchanged.

## v0.9.0-test1 (2026-08-16, TECH DEMO, pre-release)

Published as a zip only; the source tag was never merged into `main`.

- **Two-handed weapon handling.** The rear hand sets where the weapon is, the front
  hand sets where it points, and wrist twist rolls it about its own barrel.
  Front-hand authority fades in with hand separation, so hands together degrades to
  a one-handed hold rather than to garbage. The weapon can sit in the fist rather
  than at the model origin, and the handguard can land in the front hand.
- **The gun no longer judders when you move.** It was placed relative to the game
  camera position while the first-person feature was writing that same position
  several times per frame, so it was placed from a value the mod was itself
  editing. Standing still, the two answers it landed between were 1.9 metres apart.
  It now reads a copy taken once per frame, before the mod touches anything.
- **Live tuning from inside the headset**: Insert cycles the live setting, Page Up
  and Page Down step it, Delete resets it.
- Carried the 2026-08-13 "Last Rites" address table, which is why this one worked
  on that game version when v0.8.5-alpha did not. That was never stated in the
  release notes at the time.

## v0.8.5-alpha (2026-08-11, exclusive fullscreen fix)

Targets a black screen after exactly one frame, confirmed from a tester's logs on
v0.8.4. This was our bug and it was caused by our own installation guide, which
told users to run the game in fullscreen.

In exclusive fullscreen a swapchain's backbuffer size is a real **display mode**,
not merely a buffer. The mod forces a 3840x2160 internal render for a sharp VR
image, so on a 1920x1080 display that became a request for a 4K display mode the
monitor does not have. One frame reached the headset and then everything stopped.
In one of the tester's sessions it also took the NVIDIA display driver down with
it (an access violation inside `nvwgf2umx.dll`, with no mod code on the stack).

- **The mod now declines exclusive fullscreen and keeps the game windowed.** New
  hook on `IDXGISwapChain::SetFullscreenState`. This is the effective seam: the
  swapchain is created *windowed* and the engine switches to exclusive fullscreen
  afterwards, so nothing at creation time can prevent it. cfg `force_windowed`,
  default 1, and on when the key is absent so updaters are covered.
  It **fails open**: if the engine insists past eight attempts the mod stands down
  and allows fullscreen, logging why, rather than fighting the game forever.
- This is not a tradeoff. Windowed avoids the display mode change **and** keeps
  the sharp internal render at any desktop resolution. The desktop window is only
  a mirror of the headset view.
- **`ResizeBuffers` no longer upsizes in exclusive fullscreen** either, as a
  safety net for `force_windowed = 0`. The equivalent guard already existed at
  swapchain creation ("exclusive fullscreen sizes are modes, not ours to invent")
  but could never fire, because creation happens while still windowed.
- **`INSTALL.txt` no longer asks you to pick a window mode.** Set whatever you
  like. The previous advice in that file caused this failure.

Not confirmed in a headset by the author: built on a machine with no headset
attached. The diagnosis came from a tester's log bundle.
## v0.8.4-alpha (2026-08-11, startup fixes for two different tester failures)

Two testers on v0.8.3 failed at startup in two different ways. Both were in the
same function, `D3D11Hook::install()`, which builds a throwaway Direct3D
swapchain purely to read one function pointer out of it. Neither failure was the
motion-controlled weapon, the compiler, the headset runtime, or a missing Visual
C++ redistributable (the build is `/MT` and imports no runtime).

- **Fixed: the mod silently switching itself off.** The throwaway swapchain was
  created on `GetDesktopWindow()`, a window this process does not own. DXGI is
  entitled to refuse that, and on one tester's PC it did, with `E_ACCESSDENIED`.
  With no vtable there was no Present hook, so the mod stood down and left the
  game completely unmodified. Reported as "nothing happens, I hear sound in the
  headset": the game was fine, the mod had disabled itself. `install()` now
  creates and owns a hidden window, and tries three routes in order (own window
  plus hardware device, desktop window plus hardware device, own window plus
  WARP), logging each route's own `HRESULT` with `E_ACCESSDENIED` named
  explicitly. This defect had been present in every release since v0.1.0.
- **Fixed: a frozen black screen needing a force-kill.** `install()` armed the
  Present hook *before* releasing the throwaway objects. Those three `Release()`
  calls cost 127-140 ms on the test system and never completed on a tester's PC,
  because the game's render thread was by then already inside the freshly armed
  hook (which calls `GetDevice`, `GetImmediateContext` and `GetDesc` into DXGI)
  while the init thread was inside DXGI destroying a device. One process-wide
  lock, two threads, no timeout. Cleanup now runs **before** the hook is armed,
  which removes the race rather than narrowing it.
- The module owning the swapchain vtable is now pinned before the last reference
  is dropped. Required by the change above: on both testers, the mod itself was
  the first thing in the process to load DXGI at all, which is precisely the
  difference that made these bugs reachable on their PCs and not on the test
  system.
- **Logs: the previous session is no longer destroyed on relaunch.** It is kept
  as `GRWVR\grwxr-prev.log`. Relaunching after a crash to see whether it repeats
  used to erase the only evidence of it.
- `Collect-Logs.bat` now ships in the release zip and is installed into `GRWVR`.

Motion controls are unchanged and remain on by default (`wgun = 3`,
`wgun_pos = 1`). That code is byte-for-byte identical to the build in which it
was first confirmed working in a headset.

Marked otherwise, per the note at the top of this file: **v0.8.4 has not been
confirmed in a headset.** It was built on a machine with no headset attached.
Both diagnoses came from tester logs, not from reproduction.

## v0.8.3-alpha, "The Weapon" (2026-08-10, GPU-mismatch startup-crash fix)

Targets the startup crash on v0.8.0-v0.8.2 (black screen, then the game closes).
Tester logs narrowed it: the **same** v0.8.2 build ran 15,554 frames on Virtual
Desktop for one tester and froze at frame 1 for another, so it was never the build,
the compiler, or the runtime. The crashing PC had **two GPUs** (a discrete card
plus the CPU's integrated graphics, e.g. Ryzen 7000/9000 or Intel), and Windows ran
the game on the integrated GPU while the headset used the discrete one. Frames
cannot cross GPUs, so the compositor hung after one frame.

- `init()` now reads the game device's adapter LUID (via DXGI) and compares it to
  the runtime's required adapter. On a mismatch it **stands down to flat rendering
  with a loud, actionable log** (force `GRW.exe` onto the discrete GPU) instead of
  freezing the game. `adapter_check` cfg (default 1, and on when the key is absent,
  so updaters are protected too); `adapter_check=0` overrides.
- The earlier toolchain lead was a red herring: the Epic tester's success proves the
  VS 2022 builds are fine. The `v0.7.0-vs2022-crashfix` test release is retired to
  a prerelease.

## v0.8.2-alpha, "The Weapon" (2026-08-10, startup-crash fix)

Targets the startup crash reported on v0.8.0/v0.8.1 (black screen, then the game
closes) on both Virtual Desktop and Steam Link. Tester logs settled the cause:

- **Ruled out the motion-controlled weapon.** A run with `safe_mode = 1` (weapon
  hooks confirmed not installed) still froze at frame 1, identically.
- **The remaining unconditional hook on the render path was the D3D11 draw
  detours** (`DrawHook`, installed by the palette/weapon-draw research probes).
  The VR mirror never needed them and their per-draw cost was never measured.

Change: `pal::install` now reads a `draw_probes` cfg key (default 0) and installs
nothing unless a developer opts in. The shipping mod no longer reroutes the game's
own draw calls. If the crash persists with `draw_probes = 0`, the cause is in the
core VR path or the build/toolchain and needs a rebuild on the original machine;
v0.7.0 remains the known-good fallback.

## v0.8.1-alpha, "The Weapon" (2026-08-10, diagnostic patch)

Chasing a startup crash reported on v0.8.0 (black screen for a couple of seconds,
then the game closes) on both Virtual Desktop and Steam Link. Both worked in earlier
releases, so it is a regression. v0.8.0 was also the first build compiled on a
different PC with a different compiler and shipped without a headset test, so the
build itself is a suspect alongside the mod's new code.

- **Removed the overlay-gun placeholder** (`overlay_gun`) entirely: `GunModel.{h,cpp}`,
  all VRMirror draw/resource/config/cleanup paths, the cfg keys, and its build step.
  This also removes one of the things v0.8.0 newly did at launch.
- **New `safe_mode` config** (default 0): `safe_mode = 1` skips this release's new
  motion-controlled-weapon engine hooks (PublishAttachments, SetWorldTransform),
  making the startup path behave like v0.7.0. A one-edit way to get running and a
  clean signal about where the crash lives.
- Guidance added to `INSTALL.txt`: a four-step ladder (run it, `safe_mode`, report,
  fall back to v0.7.0) so a reporter's result names the cause.

If `safe_mode = 1` still crashes, the cause is the build/toolchain, not the mod's new
code, and a version compiled on the original PC is needed. v0.7.0 remains the
known-good fallback for Virtual Desktop and Steam Link.

## v0.8.0-alpha, "The Weapon" (2026-08-10, PACKAGED RELEASE)

**The weapon follows your right controller, in position and rotation, one to one.**
Confirmed in the headset. It is the game's own weapon rather than an overlay: the mod
writes the bone the engine mounts the weapon on, at the instant the engine reads that
bone to place it, so the model, the muzzle and the collision proxy move together.

**Bullets still follow your gaze**, so aiming down sights remains the accurate way
to shoot. That is the last piece and it is close: the work is down to a single
identified candidate, after three other mechanisms were each tested, confirmed to
run, and ruled out with evidence. It is what the next release is about. Set
`wgun = 0` in `grwxr.cfg` for exactly the v0.7.0 behaviour.

How it was found, since that is the part that took the time. Four things had to be
confirmed separately in a headset, each with a test that could only answer one way:
that the weapon can be moved at all, which of the character's bones actually carries
it, which axis of that bone is the barrel, and then that setting that barrel onto the
controller's ray directly (rather than nudging it relative to the game's own aim)
behaves. Two of the four had previously been assumed, and both assumptions were
wrong: the mount is the gameplay gun-root bone rather than the visual one, and the
barrel axis was not the one an automatic heuristic had scored highest.

New config keys, all documented in `grwxr.cfg` and all hot-reloading:
`wgun` (3 = the feature, 0 = off), `wskel` (required by it), `wgun_pos`,
`wgun_pos_scale`, `wgun_pos_clamp`, `wgun_pos_smooth`, `wgun_smooth`,
`wgun_maxstep_deg`.

`wgun_pos_clamp` is a safety rail rather than a tuning knob: however wrong a
controller pose ever is, the weapon cannot end up further than that distance from
where the game itself placed it. Raise it if the gun strains against the limit; do
not remove it.

**Fixed: a mistyped config value could crash the game.** `aim_shot_site_yaw` and
`aim_shot_site_pitch` take a hex address, not a 0/1 switch, and a value that was not
a real address was dereferenced without being range-checked first. It now refuses the
value, says so in the log, and leaves the game running, which is what the rest of the
mod already did.

Known limits in this release: the gun sits at the point the engine mounts it, near
the receiver, so it can hang slightly off your fist; your character's arms do not
follow the weapon; and hip-fire spread is untouched, so even a correctly pointed
barrel scatters.

## v0.7.0-alpha, "The Update Update" (the 2026-08 port, 2026-08-08, PACKAGED RELEASE)

Ubisoft shipped a ~31 GB title update ("Last Rites", August 2026) that replaced
`GRW.exe`. On an executable it does not recognize this mod installs nothing, by
design, so post-update the game simply ran flat. This release is the port: every
engine address re-derived and re-verified against the new executable.

### Added

- **Full support for the August 2026 game update.** A third complete address table,
  behind the same fail-closed build-identity check as the other two. **Verified in
  the headset (2026-08-08): full stereo on the updated game**, camera hooks 11 of 11,
  head aim and the no-blur patch re-derived and installed.
- **Steam and Ubisoft Connect now ship the byte-identical executable** (confirmed by
  hash), so one verified table covers both stores from here on.
- The new executable enables **ASLR** (randomized load addresses); the one code path
  that still assumed a fixed load address was fixed. Everything else already
  resolved addresses relative to the live image base.
- **The installer now finds your game by itself.** `install.bat` checks the folder
  it is run from, then every Steam library on every drive (read from Steam's own
  library list), then Ubisoft Connect's per-game install records. Pasting a path is
  the last resort, not the first question. `uninstall.bat` detects the same way.

### Temporarily lost to the update (fail-closed, restoration planned)

- **Head hiding in first person does NOT work on the updated game** (confirmed in
  the headset). The engine function behind it was recompiled by the update and no
  longer matches its signature; per project rules the feature refuses to install
  rather than guess. First person itself still works; you will see hair or helmet
  from inside until this is re-derived by hand. Top restoration priority.
- Two developer-only research instruments (the per-shot direction override family
  and one aim-getter census) are disarmed on the new build for the same reason. No
  user-facing impact; they were shipped off by default.
- Not yet re-verified on the new build (expected working, honest asterisk): the
  head-bone first-person anchor and the weapon-identification research readings.
  The update changed weapon handling (reloads, two-primary loadout), so the
  internal structures those features read are due a runtime re-check.

### Notes for the new game version

- The update adds **FSR upscaling: keep it OFF** with the mod. It sits inside the
  render path the mod manages and is untested there.
- The update's new native immersion toggles (reduced highlight glow, throwable
  sightline preview off, hidden-UI sounds) work fine and are recommended for VR.
- If a future patch changes the executable again, the mod will name the unknown
  binary in its log and install nothing; that is the intended behavior.

## v0.6.1-alpha (builds 47-57, 2026-08-06, PACKAGED RELEASE)

The headline is the camera. If you tried an earlier alpha and the view flipped over
when you looked up, or your character always seemed to drift left no matter how
often you recentred, both of those are fixed here and both were real bugs rather
than tuning problems.

### Fixed

- **The view no longer inverts when you look up or down** (build 49, confirmed in
  the headset). The right stick's up/down axis was pitching the engine camera
  *underneath* the pitch coming from your head, and past vertical the two summed
  and flipped the world over. The stick's vertical axis is now removed entirely, so
  **your head is the only thing that pitches the view**. New config key
  `stick_pitch`; set it to 1 temporarily if you want stick pitch back for aircraft.
- **Recentring now actually fixes the drift** (build 49, confirmed in the headset).
  The mod tracks how much aim it has fed the engine, and that running total used to
  survive a recentre. The result was that after every recentre your view faced one
  way while your character aimed another, by exactly the accumulated angle (140
  degrees in one recorded session). That is the whole explanation for "it runs
  slightly left and recentring never helps". Every recentre now resynchronises the
  accounting, so view and body agree immediately.
- **Aim keeps following your head while you stand still** (build 49). The aim
  injection was parasitic: it waited for the engine's own aim updates, which stop
  when you are idle, so aim appeared to work only while you were moving or
  shooting. A small nudge now keeps that path alive when a correction is pending.

- **The most common installation failure now names itself.** If the mod's files are
  copied into the game folder by hand instead of running `install.bat`, the game
  crashes seconds after launch with nothing useful logged: the installer is what
  creates `dxgi_real.dll`, and every function in the mod forwards to that file, so
  without it the first graphics call dies inside Windows. The mod used to report
  that state as normal. It now detects the missing file and says so loudly at the
  top of the log. `INSTALL.txt` also warns that a game under Program Files needs the
  installer run as administrator, or Windows silently refuses the copy.

### Changed

- The shipped configuration now defaults `stick_pitch` to 0 (head-only pitch) and
  ships a new `aim_probes` key defaulting to 0.

### Internal

- Extensive reverse-engineering work on where the game decides a shot's direction,
  aimed at eventually making the weapon follow your motion controller rather than
  your head. **None of it changes how the mod plays**: the research hooks are
  disabled unless `aim_probes=1` is set, because they attach to some of the
  engine's busiest functions and their cost has not been measured. Leaving that key
  at 0, which is the default, means none of them are installed at all.

## v0.6.0-alpha (builds 39-46, 2026-08-05, PACKAGED RELEASE)

### Added

- **Experimental Epic / Ubisoft Connect support** (build 46). The mod now carries a
  full address table for the store build of `GRW.exe` (a September 2023 sibling of
  the Steam build), derived offline against a real store executable and re-verified
  in place before anything is patched. The mod identifies the loaded binary from its
  own headers; an unknown binary is named in the log and nothing installs. **Honest
  status: machine-verified offline, not yet confirmed in a headset by a store-build
  user.** Look for the new "build pin:" line near the top of the log.
- **Hand markers** (build 42, verified in the headset: "tracks incredibly well").
  Blue (left) and orange (right) dots drawn where your controllers actually are,
  with real stereo depth. New key `hand_markers` (default 1).
- **Weapon-handle identification instrument** (builds 39-45, research aid, default
  OFF). `wp_markers = 1` draws up to six colored dots on the engine objects placed
  nearest the camera and logs a color-to-handle legend each second (`wpm:` lines).
  Looking at which color sits on your rifle identifies the weapon's placement
  handle, which is the next step toward the gun visibly riding your controller.
  Untested in the headset at release time; it draws into the mod's own overlay only.
- **First-person toggle recenters** (build 44). Numpad 8 now recenters as it
  toggles, so a stale head reference cannot silently skew a session.

### Changed

- **Head aim is now the default** (`aim_source = 0`). Controller-DRIVEN aim (the
  v0.5.0 default) is retired: in this engine the gameplay aim direction is the
  camera, so steering aim from the controller turns your view and fights head-look.
  This was measured, not guessed (see "Controller support, honestly" in the README).
  The controller remains a full emulated gamepad, now with hand markers; the gun
  following your hand is being pursued through the object-placement route instead.

### Fixed

- **Touch controllers dead unless a gamepad was plugged in, or when the headset came
  up after the game** (build 40). The game probes for a gamepad once at startup and
  stops polling forever if none answers. The mod now presents a connected (neutral)
  pad from the very first poll and hands over to Touch when it arrives. This was the
  single most reported issue from testers.
- The weapon-placement research probe could return a silently empty result during
  level transitions (builds 39.1-40): camera positions are now sanity-checked, and
  every probe failure mode names itself in the log instead of masquerading as
  another.

## v0.5.0-alpha (builds 20-38, 2026-08-04, PACKAGED RELEASE)

The first packaged release since v0.1.1-alpha. If your installed version still shows
the game as a flat screen floating in the headset, you were on that old build:
everything below (and the v0.2 through v0.4 source-drop features: real stereo depth,
fullscreen view, 4K internal rendering, true first person) is new to you. Delete the
old `dxgi.dll` and install this one, and read the new "Baseline graphics settings"
section in the README before judging performance: in particular, **never use
temporal anti-aliasing (TAA)** with this mod.

### Added

- **Touch controllers as an EMULATED GAMEPAD, so no physical gamepad is needed**
  (builds 22-22.2). The mod translates sticks, triggers, grips, A/B/X/Y and menu into
  ordinary gamepad input. New key `xinput_touch` (default 1). This works reliably.
  **It is gamepad emulation, NOT motion control**, and should not be described as
  motion controls: no hands, no gestures, no weapon manipulation.
- **Controller-driven hip-fire aim with a dot reticle** (builds 23-24). Hip fire
  follows the right controller's ray. New keys `aim_source` (default 1 = controller),
  `aim_ctrl_smooth` (default 0.35), `aim_reticle` (default 1). **Set expectations
  before you try it: see "Controller support, honestly" in the README.** Summary: there
  is no visible gun in your hands, aim CHASES your controller through the game's own
  aim system rather than tracking it 1:1, and hip fire uses the game's wide vanilla
  spread cone so pointing precisely does not make shots land precisely.
- **Aim-down-sights look-to-aim split** (build 25). Holding the left trigger switches
  aim BACK to the head and hides the dot, because the game draws its sight picture at
  view center; leaving aim on the controller made the picture and the impacts
  disagree. The cost is that you play with two different aiming models depending on
  the trigger. Transitional until the weapon itself rides the controller.
- **Config GUI and hot reload** (build 21). `grwxr.cfg` is re-read about one second
  after any save; `tools\cfg_gui\cfg_gui.exe` is a standalone slider editor. All
  numpad tuning keys were REMOVED: only Home (recenter), Numpad 8 (first person) and
  Numpad Decimal (head aim) remain.
- **Resilient VR startup** (build 38). Launching with the headset asleep no longer
  kills VR for the run; the mod arms itself the moment the headset wakes.

### Fixed

- **The first-person close-range body blur is GONE** (build 35). Chest, arms and
  weapon no longer smear in first person. This was the headline known issue of the
  last release.
- **Head hiding is instant on the toggle** (build 34). No more waiting for the next
  aim transition (the first toggle of a session still engages after your first aim).
- **A vertical-aim runaway** under controller aim when the controller pointed nearly
  straight down (builds 20, 23.1): pitch accounting is now bounded and near-vertical
  rays no longer drag yaw.

### Known rough edges in this release

- **There are no real motion controls.** Touch is emulated as a gamepad; the only
  motion-tracked input beyond head tracking is aim DIRECTION from where the right
  controller points, and that is the weakest part of the mod: no gun visibly in your
  hands, aim chases rather than tracks, hip fire is inaccurate by the game's design,
  ADS abandons controller aim, and there are no hands, gestures or weapon
  manipulation. The README section "Controller support, honestly" spells out each
  one. Fixing the first of these (the weapon model riding your controller) is the
  current focus.
- Hip-fire spread defeat under VR aim is designed but NOT in this release.

### Performance

- Verified on the test system: 72 fps sustained in open-world play at the baseline
  settings, including with Supersampling 0.90 and SMAA.
- A save carrying TAA settings measured a sustained drop into the low 60s. TAA also
  ghosts under alternate-eye rendering. Use SMAA or no AA, never TAA.

## v0.4.0-alpha (build 19, 2026-08-03, source drop; a packaged release follows with the beta)

The three oldest gaps in first person closed in one night: the camera now rides the
character's actual head bone, the head is hidden from the inside, and an optional 1:1
head-aim mode makes bullets follow your gaze. Headline known issue: your own chest and
hands blur at close range in first person (the world stays sharp); removing that blur
is the focus of the next update.

### Added

- **Head-bone first person** (build 16a). The first-person viewpoint anchors to the
  player's animated head bone instead of the character origin: eye height tracks
  standing, crouch and prone automatically, the camera follows animation without
  jumping, and idle head motion is real. New keys `fp_head_anchor` (default 1) and
  `fp_head_eye` (offset above the bone, default 0.10 m); Numpad 7/4 tune the offset
  in 0.02 m steps while anchored.
- **Head hiding in first person** (build 18). The character's head is hidden through
  the engine's own head-visibility mechanism whenever first person is on, and restored
  when it is off. The engine applies visibility on aim and camera transitions, so the
  hide or un-hide lands at the next such transition (tapping aim once is enough); this
  is expected.
- **Continuous 1:1 head aim** (build 19, Numpad Decimal, default off). Head yaw and
  pitch feed the game's own aim path as the engine consumes them, so view, reticle and
  bullets follow the gaze exactly while the right stick still turns underneath.
  Aiming down sights pauses the injection so scopes stay true. New config keys
  `aim_yaw_sign` / `aim_pitch_sign` calibrate the engine's aim directions (defaults
  -1 / +1 for the current game build; the axes genuinely differ). If a future game
  patch reverses an axis, flip that sign.

### Known issues

- Close-range blur on your own chest and hands in first person; the world is sharp.
  Fix in progress (see the README roadmap).
- No IK arms or hands yet; the weapon is not held by your controllers.
- The camera can attach to the wrong body after a respawn or fast travel; toggle first
  person off and on while facing your character to re-acquire.
- Aerial vehicle interiors are not yet wired up (ground vehicles are playable).
- Frame rate dips below 72 in dense towns on the test system.

## v0.3.0-alpha (build 15L, 2026-08-02)

The blur is gone, controller-pointing aim arrived, and first person now attaches to your
actual character. Headline known issue: first person is anchored to the character's
origin rather than the head bone, so the viewpoint can sit slightly off, does not
follow idle animation, and does not compensate for crouch or prone. Head-bone
tracking is the focus of the next update.

### Added

- **4K internal rendering with no desktop changes** (builds 15a, 15b, 15c). The mod
  hooks the DXGI factory to create the game's swapchain at `upsize_width` x
  `upsize_height` (default 3840x2160), keeps that size across the engine's own
  `ResizeBuffers` call, and reports the upsized client area to the game so its entire
  render pipeline runs at that resolution. The v0.2.0 blur is fixed at the source, and
  no display or driver setting is required. Lower the two keys (for example
  3200x1800) to trade sharpness for frame rate.
- **Controller-pointing aim** (build 14d). Pointing the right Touch controller away
  from head center turns the game's own aim, injected as relative mouse motion, so
  ballistics, HUD and crosshair stay true. Tunable via `aim_deadzone_deg`, `aim_gain`,
  `aim_max_rate`; `aim_steer=0` disables.
- **Aim down sights and fire on the right trigger** (builds 14f, 14h). A partial
  squeeze engages the game's own ADS; a full squeeze fires and holds for automatic
  weapons, releasing back into the ADS band so you can stop shooting while staying
  aimed. `aim_ads=0` and `aim_fire=0` disable them independently.
- **Anchored first person** (builds 15e, 15L). The first-person toggle now places the
  viewpoint on the player character itself rather than pushing it forward from the
  third-person camera, so it no longer slides when the chase camera pitches or orbits.
  The player is identified through the engine's own player component, so the camera
  attaches to your body and not to a nearby NPC. New keys `fp_eye` (eye height above
  the character origin, default 0.85 m) and `fp_anchor_side` (lateral centering);
  Numpad 7/4 and 6/5 tune them live while anchored.
- **Cropped desktop recording view** (build 12c, verified this cycle). Numpad /
  toggles it; `desktop_fov` sets the crop.

### Fixed

- **Rotation stutter** (build 13a). The layer submitted to the compositor now carries
  the exact head orientation the frame was rendered with, instead of the pose sampled
  at present time. Under alternate-eye rendering the engine's pipeline depth varies
  frame to frame, which made that mismatch oscillate and read as a shimmer during head
  turns.
- **Camera jumping to the barrel of the gun while aiming** (build 15e.2). Player
  identification is frozen whenever the rendered field of view is inside the aim band,
  where the weapon's own rig sits dead center in front of the camera.

### Changed

- **SMAA is now the recommended anti-aliasing mode.** At 4K the temporal modes blend
  the two alternating eye viewpoints into a shimmering halo on static edges; the blur
  of the old 1080p capture was hiding it.
- Recommended settings are Supersampling 0.90 with a 72 fps limit. At 4K with
  Supersampling 1.0 the test system cannot hold 72.

### Known issues

- First person does not track the head bone (see above); your character's head is not
  hidden, so you may see hair or helmet geometry at some angles.
- No IK arms or hands; the weapon is not held by your controllers.
- The camera can attach to the wrong body after a respawn or fast travel. Toggle first
  person off and on while facing your character to re-acquire.
- Vehicles in first person are unfinished.
- Sky and cloud registration at wide field of view is still imperfect.
- Frame rate dips below 72 in dense towns on the test system.

## v0.2.0-alpha (build 12c, 2026-07-30)

Headline known issue: the fullscreen image is blurry in this version (the
capture source is the game's 1080p backbuffer). This is known and is the
focus of the next update.

### Added

- **Fullscreen view** (builds 12a, 12a.1). The projection hook overrides the
  game's rendered field of view (`fullscreen_fov`, default 1.92 rad, on by
  default) so the image fills the headset instead of appearing as a 45 degree
  window. The override applies only inside a band (0.60 to 1.35 rad) so scopes,
  menus, and the engine's sky and reflection cubemap captures keep their real
  projections. Numpad 1 toggles it, Numpad + and Numpad 2 adjust it.
- **First-person demo mode** (builds 11c, 11f). Numpad 8 pushes the camera from
  the chase position onto the character (`fp_forward` 2.20 m, `fp_side` -0.40 m,
  `fp_up` 0 m, all tunable live and in the config). Demo quality: culling pop at
  screen edges, visible hair, and no aim integration yet. Vehicle cabins are not
  reachable yet (the forward clamp stops short of the vehicle chase camera
  distance; a fix is queued).
- **Flat scope with true ballistics** (build 11d). Below `mono_scope_fov`
  (default 0.30 rad) the mod stops writing the camera entirely, so scoped frames
  render exactly as the flat game: the scope overlay stays aligned and bullets
  land on the crosshair. Head tracking resumes the moment you leave the scope.
- **Magnified scope display window** (build 11e). Zoomed optics are drawn across
  `scope_display_fov` (default 0.5236 rad) instead of their true tiny angle, so
  a 6x scope actually magnifies instead of shrinking to a distant dot.
- **Live field-of-view placement** (build 11a family). Each eye's image is drawn
  at the exact angular size the engine rendered that frame, per eye, instead of
  assuming a fixed 45 degrees. This removed the residual "off-ness" on objects
  in motion and the slight scale disagreement between the eyes.
- **Desktop recording view** (build 12c, **not yet headset-verified**). Numpad /
  redraws the desktop window from the left eye's capture cropped to
  `desktop_fov` (default 0.90 rad), so flat-screen recordings show a normal
  stable view instead of the wide-angle warp and eye alternation. The headset
  path is untouched. This build is compiled but has not completed a verified
  play session yet.
- New config keys: `fullscreen_fov`, `mono_scope_fov`, `scope_display_fov`,
  `fp_forward`, `fp_side`, `fp_up`, `desktop_fov`. All optional; the log prints
  the exact line to persist whenever a tuning key changes a value.

### Fixed

- **Black headset view with live tracking** (build 11a.2). The Oculus runtime
  creates its swapchain textures typeless; render target views made with a null
  descriptor silently fail on those, which blacked out the first draw-based
  submission path. Views are now created with an explicit typed descriptor, and
  if that ever fails the mod falls back automatically to the older copy path
  instead of showing black.
- The blit now also clears GPU predication state around its draws (build 11a.1);
  the engine's occlusion-culling predicate could silently skip them.

### Changed

- Temporal anti-aliasing is no longer discouraged: SMAA and TAA were both tested
  under the stereo setup and both look and run fine. AA mode is user preference.
- Foreign OpenXR API layers (OBS Mirror, Virtual Desktop compatibility) are
  suppressed for the game's process at startup to remove confounders.

### Known issues in this snapshot

- The fullscreen image is soft: the capture source is the 1080p backbuffer.
  Raising capture resolution is the current focus.
- Wide-angle rendering can look warped toward the edges; under investigation.
- Sky and cloud registration fix (12a.1 band limit) is deployed but its final
  verification is pending.
- Aim outside of scopes still follows the game's own aim rather than your view;
  aim integration belongs to the planned IK phase.

## v0.1.1-alpha (build 10m, 2026-07-29)

- Corrected the eye-offset sign: positive `ipd_scale` is now the correct-depth
  direction.
- Tuned depth baseline shipped: `grwxr.cfg` with `ipd_scale=0.50`.
- Removed the coarse merge-hunt keys that could silently de-tune depth (an Enter
  press in a menu was stepping the value); fine step moved to Numpad 9,
  Numpad * resets to the config value, clamp tightened.

## v0.1.0-alpha (2026-07-29)

- Initial public release. Native OpenXR session on the game's own D3D11 device,
  full head tracking driving the real game camera, stereoscopic depth via
  alternate-eye rendering with per-eye canvases placed angle-correct in each
  eye's true display frustum, Home-key recenter, live eye-separation tuning,
  72 Hz pacing.
