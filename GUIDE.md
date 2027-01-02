# TTWVR Weapon Extender

One xNVSE plugin for weapon packs in TTWVR. It replaces **TTWVR Data Merge** and **Shader Loader - NVSE**:
disable both when you install it. Moving from them (players and patch authors): `MIGRATION.md`.

What it does at game start:

1. **Data merge** (as TTWVR Data Merge): every `NVSE\Plugins\TTWVR\<table>.d\*.txt` fragment is merged into a
   copy of `TTWVR.dat`, and TTWVR reads that copy. See the Data Merge README for the fragment format.
2. **Weapon table** `NVSE\Plugins\TTWVR\weapons.d\*.txt`: per-weapon switches that TTWVR otherwise takes from
   the weapon's *name*.
3. **Loose shaders**: `Data\Shaders\Loose\<entry>` (compiled bytecode such as `PAR2000.pso`) is used in place of
   that shader package entry, so patches made for Shader Loader - NVSE work unchanged.
4. **The one collimator shader** for every weapon pack (in `NVSE\Plugins\TTWVR Weapon Extender\shaders`, ahead of
   any `Shaders\Loose` file of the same name): reticle colour/texture per weapon by textures, a glass tint that
   glints with the sun, global settings in `collimator.d`. Weapon packs ship no shaders.
5. **Built-in vanilla FNV / FO3 / TTW collimator sights & laser sights**:
   - Reflex collimators (Collimator v2 + glass lens): Service Rifle (`Reflex Sight`), Combat Shotgun (`Reflex Sight`),
     Wanda (`WeapUniqueWandaAssaultRifle`).
   - Animated holographic sights (per-frame `NiVisController` collimators with glowing border ring): Alien Disintegrator,
     Destabilizer, Alien Blaster, Firelance, Captain's Sidearm, Alien Atomizer, Atomic Pulverizer, Microwave Emitter.
   - Raycasted VR laser sights (`weapons.d\00_vanilla.txt`, replacing static painted beams): 10mm Pistol / Silenced /
     Weathered 10mm Pistol, 12.7mm SMG (vanilla & GRA), Infiltrator, Precision Gatling Laser.
   All vanilla meshes sit at their standard paths and `00_vanilla.txt` sorts first, so weapon mesh replacers override
   them cleanly.
6. **Runtime NIF / KF recipe patcher** (`NVSE\Plugins\TTWVR\mesh_patches.d\*.txt`): applies declarative binary edits
   to weapon `.nif` meshes and `.kf` animations in memory on load (via `BSStream::LoadFile`, covering loose files and
   `.bsa` archives) with a content-addressed disk cache (`mesh_cache\`). Weapon compatibility patches can ship **zero
   modified original `.nif`/`.kf` files**, while old manual patches continue to work unchanged.

Nothing on disk is changed. TTWVR's code is changed in memory only. Each place is found by a string TTWVR's code
uses (no addresses), and its bytes are checked before anything is written. After a TTWVR update a check that no
longer looks the same is logged and left alone; everything else keeps working. Verified on TTWVR 1.1.2, 1.1.7,
and 1.1.8 (`build\test.exe scan <TTWVR.dll>` finds all hook sites in each).

Log: `Documents\My Games\FalloutNV\TTWVR Weapon Extender\TTWVR Weapon Extender.log`.

## Settings

`NVSE\Plugins\ttwvr_weapon_extender.ini` (shipped with the mod; a missing file or key keeps the default):

| section | key | default | meaning |
| --- | --- | --- | --- |
| `[Grip]` | `bFastInsideTest` | 1 | the faster support-hand inside test (below); 0: TTWVR's own |
| `[MeshPatch]` | `bEnable` | 1 | runtime NIF/KF recipe patcher (`mesh_patches.d\*.txt`) with automatic disk cache (`mesh_cache\`); 0: off |
| `[UI]` | `bFixProjectUITile` | 1 | fixes JIP LN's `ProjectUITile` in TTWVR: aligns the capture frustum to VR-shifted HUD tiles and mirrors the rendered texture from 1st-person to the 3rd-person Full Body weapon mesh; 0: off |
| `[UI]` | `bArmMenuUnequipMods` | -1 | 3D wrist Pip-Boy (`[armmenu]`) weapon mod detachment: shows installed mods with the equipped square and lets you detach them (returns the `TESObjectIMOD`, refreshes the 3D weapon). `-1`: auto-detect from Stewie's Tweaks (`nvse_stewie_tweaks.ini` + `Tweaks\INIs\*.ini` `[Tweaks] bUnequipWeaponMods`), `1`: always on, `0`: off |
| `[UI]` | `bArmMenuShowUnownedMods` | -1 | 3D wrist Pip-Boy (`[armmenu]`) unowned weapon mods: shows compatible unowned mods marked `(0)`. `-1`: auto-detect from Stewie's Tweaks (`[Weapon Modding] bItemModMenuShowUnownedMods`), `1`: always on, `0`: off |
| `[Log]` | `bProbe` | 0 | the probe: TTWVR's gun state to probe.log and probe_snaps (also on while `probe.on` exists) |
| `[Log]` | `bHitchSampler` | 0 | every frame over 40 ms to hitches.log with the TTWVR code the game was in (also on while `hitch.on` exists) |
| `[Log]` | `bRoundsChanges` | 0 | every change of the gun's rounds to the extender's log with the TTWVR code that made it |

The logs go to `My Games\FalloutNV\TTWVR Weapon Extender`.

## weapons.d

One line per weapon: `<editor id> key=value key=value`. Files are read in name order. A later line for the same
weapon adds keys or overrides earlier ones. Lines starting with `;` or `#` are comments. Ship one file with a name
no other mod uses (`weapons.d\mymod.txt`).

| key | TTWVR otherwise decides by | meaning |
| --- | --- | --- |
| `openbolt=1/0` | name contains `9mm Submachine Gun` / `.45 Auto Submachine Gun` | open-bolt gun (the bolt rests open, closes on the shot) |
| `openstroke=1` | (nothing) | an open-bolt gun's bolt goes forward and is blown back on each shot (TTWVR otherwise draws it held back the whole time; its own per-shot stroke, the reload table's `y` rows, is off for open bolts): for a moment after the shot TTWVR's spring runs it to the front, then the hold takes it back |
| `scopereticle=<texture\|none>` | TTWVR's own crosshair | the weapon's own reticle in TTWVR's 3D scope: a dds under Data (alpha = coverage; the texture covers the whole scope picture, its centre the aim point), drawn into the scope picture as TTWVR copies it out (so it zooms with the picture); TTWVR's crosshair is off for that weapon. Set `scopereticle=none` to suppress TTWVR's crosshair for clean glass (e.g. binoculars). The kit's `reticletex.py` makes simple ones (mil-dot, duplex, chevron) |
| `scopeshape=<shape>` | round disc | custom shape for TTWVR's 3D scope lens **up to TTWVR 1.3.1**. From TTWVR 1.3.2 on TTWVR draws the lens itself and this key does nothing: give the scope a `rect <half width> <half height> <corner radius>` in `scopes.d` instead (works since 1.2.0) (overrides OpenXR's cached alpha mask with zero per-frame overhead). Parametric SDF shapes: `circle` (default), `square`, `rect:W,H`, `roundrect:W,H,R` (e.g. `roundrect:1.0,0.49,0.14` for the Laser Rifle's rounded-rectangle eyepiece), `ellipse:W,H`, `polygon:N[,rot]`, `superellipse:W,H,P`, `binocular:SEP,R[,rot[,shift]]` (two circular eye holes with a transparent bridge, auto-enables `scopeboth=1` and re-projects the image center into both holes at ~IPD separation so both eyes fuse comfortably). Or a path under Data to any `.dds`/`.png`/`.bmp`/`.jpg` mask image (alpha channel if present, otherwise luminance) |
| `scopeboth=1/0` `scopecone=<deg>` | single eye / TTWVR's `[Scope]` cone (14°) | `scopeboth=1` renders the scope quad to both VR eyes (`XR_EYE_VISIBILITY_BOTH`, auto-enabled by `binocular:`); `scopecone=<deg>` temporarily widens TTWVR's scope activation cone half-angle while the weapon is held (defaults to `60` when `scopeboth=1` so close-range binocular viewing never fades out) |
| `removemag=1` | - | one-shot launchers (a rocket as a one-round magazine): the shot that empties the gun takes the magazine away (TTWVR's state None, as after a dropped magazine has landed) - nothing spent to pull out or drop; the next one comes from the pouch. Also on a gun drawn empty. Such a gun has no chamber: the round stays with the magazine when it is pulled |
| `laser=<node>` `lasercolour=red/green/blue` `laserrange=<units>` | a node named `##ProjectileNodeAlt` (Laser Sight TURBO's meshes), its scale 1/2/3 = red/green/blue | a visible laser from that node along its +Y axis: a beam to the first thing it hits and a dot there (the game's own ray cast; models meshes\TTWVR\laser, made by the kit's `lasernif.py`). Switched on / off by a long press (ini `[Laser]`: weapon hand's stick click, 0.6 s), by a short tap of the other hand's trigger with its palm at the laser node (ini `fTouchDistance`, 8 units; the tap changes the scope zoom otherwise), or `TTWVRSetLaser 1/0`. Range up to 8191 units, default 8000 |
| `shotgun=1/0` | name contains `shotgun` | counts as a shotgun (pump guns throw the shell on the pump) |
| `pump=1` | tube-fed shotgun without detachable mag | marks a magazine-fed pump-action shotgun as pump-operated (lets TTWVR's pump-action forend grab work even when the gun has a detachable magazine) |
| `boltlock=0` | always locks open | the bolt does not lock open on the last round (AK family) |
| `manuallock=0` | can be locked by hand | the bolt cannot be locked open by hand (pulled back + the button); AK: both 0, HK G3/MP5: only boltlock=0 |
| `boltride=<node>` `boltridetravel=<units>` `boltridescale=<factor>` `boltrideslide=1` | (nothing) | a sibling bolt carrier node (e.g. `##ChargingHandle`, `##nmBar2`) rides along with TTWVR's charging-handle node (`s_slide`) when pulled by hand or locked open, without nesting it in the NIF (nesting a distant bolt under a front cocking handle expands the handle's `NiAVObject` world bound and breaks TTWVR's hand grab on HK MP5/G3, AUG, G36). When the handle is at rest, the bolt cycles cleanly on every real TTWVR shot (`OnShot`, 75 ms blowback stroke) instead of following vanilla `AttackLoop`. `boltrideslide=1` also cycles `s_slide` itself on shots. **Do not** set `boltride=` to a node that is already a child of `s_slide` in the NIF (e.g. `##RotatingBolt` under `##PullRod` in `M14Unique.nif`), or its displacement doubles |
| `laserhideopen=1` | (nothing) | hides the laser beam and dot while a break-action / hinged weapon (`s_actionOpen`, `s_hinge1`, `s_hinge2`) is open |
| `scopehideopen=1` | (nothing) | temporarily disables TTWVR's 3D scope rendering (`[Scope] bEnabled`) while a break-action / hinged weapon is open |
| `bayonet=<node-substr[,...]>` `bayonetmod=<1\|2\|3\|imodEditorID[,...]>` `bayonetweap=<editorID>` `bayonetx=<units>` `bayonetoffopen=1` | (nothing) | working bayonet on a firearm (the weapon must also be listed in `blades.d`, e.g. `<edid> = 1 KnifeImpactDataSet`). Both `bayonet=` and `bayonetmod=` accept comma-separated values without spaces (e.g. `bayonet=Bayonet,screwdriver:0`, `bayonetmod=2,3`, or `bayonetmod=ModA,ModB`): checks that the required weapon modification (`bayonetmod=1`, `2`, `3`, `TESObjectIMOD` EditorID, or comma-separated list checked against `ExtraWeaponModFlags` `0x8D` on the equipped `ExtraWorn` `0x16` instance) is installed and that a non-culled (`flags & 1 == 0`) bayonet node/shape matching any comma-separated substring in `bayonet=` exists in the live 1st-person mesh (the culled check skips the 1st-person root itself, which is always culled in VR). With `bayonetmod=`, the rifle's `blades.d` row is ignored while the mod is not installed (the extender empties TTWVR's blade-table key for it), so a rifle without its bayonet does not cut or stick at all. `bayonetoffopen=1` turns the bayonet off while a break-action barrel / hinged part is open (as `laserhideopen=1`). TTWVR measures the blade mesh once per model and mods (a rifle's moving nodes made it measure again every 250 ms, ~47 ms each); a measure taken with the action open is redone after it closes. When active, enables TTWVR's blade penetration/sticking and slash wound decals (`RunBladeSlash`) on the bayonet tip, and swaps the melee hit weapon to `bayonetweap` (resolved by EditorID via `LookupFormByName`, default `WeapKnifeCombat`) so bayonet hits (`localX >= bayonetx`, default `28.0`) deal **Melee Weapons** damage with blade sounds/effects and exact vanilla melee wear (without clamping the rifle's `ExtraHealth` to the knife's max health). Slow stabs deal damage immediately on penetration via TTWVR's `stabReady` table (`BayonetFrame`). Hits with the rest of the rifle (`localX < bayonetx`) remain normal **Unarmed** gun bashes |
| `semiauto=1` | (nothing) | for a gun TTWVR works by hand (e.g. a tube gun that is NOT flagged automatic, so TTWVR keeps its chamber): after a shot the bolt cycles by itself while rounds are left; after the last one it is held open (shown as TTWVR shows it on an automatic, no shot); shells loaded then go into the tube (counted once) and the bolt stays open until let go by hand, which chambers one (MP-153) |
| `selfloading=1` | a non-automatic two-handed tube gun is worked by hand | self-loading for TTWVR (spring return, hold-open, as an automatic) while the game keeps the gun's own semi-automatic trigger, one shot per press (MP-153; made automatic instead, a held trigger repeated the attack: full auto, a shot on the release, the firing animation) |
| `tubechamber=1` | (nothing) | an automatic tube gun (TTWVR returns its bolt, shows the hold-open, but does not check its chamber): no shot while the chamber is empty or the bolt held open; a shell loaded into the held-open gun counts once and the bolt stays open; letting the bolt go with shells in the tube chambers one; once a shell is in, the trigger lets the held bolt go, as for a bolt locked by hand; locking the bolt open by hand keeps the round TTWVR fed from the tube when the bolt was pulled (it lies on the lifter and is chambered when the bolt is let go; TTWVR dropped it from its tube count, so the next shell seemed not to go in); racking out the last live round leaves the bolt held open (MP-153). When the trigger lets the held bolt go and chambers a round, no shot while that trigger stays down. A gun put away is drawn closed (TTWVR clears its hold-open on putting it away): its slide node is put back at its rest on the put-away, since TTWVR measures the slide's rest from that node on the next draw and (for a tube gun, unlike the others) does not first check for a slide left back - put away held open, the bolt was then worked from open to closed and sprang back open. |
| `noport=1` | (nothing) | no round put straight into the chamber through the open bolt: one more round counts only from the tube (TTWVR's tube loading); any other +1 is refused and logged with the TTWVR code that tried it (MP-153) |
| `shellrelease=1` | (nothing) | a round loaded into a gun whose bolt is held open releases the bolt: it closes and chambers (MP-153); when TTWVR loads that shell twice (0 -> 2, chamber and tube at once) it is counted once |

```
; mymod.txt
weapmymp40     openbolt=1
weapmypumpgun  shotgun=1
weapnvshotgunsawedoff shotgun=0
```

Editor IDs are read the way TTWVR reads its own tables (`TESForm::GetEditorID`, filled by JIP LN NVSE), so the
keys are the same as in `scopes.txt`, `handling.txt` etc. The first time each weapon is checked, the log says
whether it was found in weapons.d.

## xNVSE events

For scripts: `SetEventHandler "TTWVR:OnShot" MyUDF` (xNVSE with its event manager). The calling reference is
the player, the arguments are ints. TTWVR's state is compared once per game frame, so two changes within one
frame give one event (shots are counted one by one).

| event | arguments | when |
| --- | --- | --- |
| `TTWVR:OnShot` | rounds left | TTWVR handled a shot |
| `TTWVR:OnMagOut` | the reload state now | the magazine left the gun (TTWVR's state: 1 in the hand, 2 none, more in 1.1.7) |
| `TTWVR:OnMagIn` | rounds now | the magazine is in the gun again |
| `TTWVR:OnReloadState` | state before, state now | every change of TTWVR's magazine state (0 = in the gun) |
| `TTWVR:OnBoltLock` | 1 by hand, 0 after the last round | the bolt is held open |
| `TTWVR:OnBoltRelease` | rounds now | the held bolt is let go |
| `TTWVR:OnChamber` | 1 chambered, 0 empty | TTWVR's chamber changed |
| `TTWVR:OnVRButton` | hand (0 left, 1 right), button bit, 1 pressed / 0 let go | a controller button changed (bits as for `TTWVRGetVRButtons`) |
| `TTWVR:OnDraw` | hand (0 left, 1 right), where from: 1 numbered holster, 2 hip holster, 3 behind the back, 4 A / X held, 5 a loose gun taken by its handle, 6 hand-to-hand; the numbered holster (1..8, 0 when not from one) | TTWVR put a weapon into that hand |
| `TTWVR:OnPutAway` | hand, the numbered holster the gun came from (0 none) | the gun is put away |
| `TTWVR:OnLaser` | 1 on / 0 off, what did it (1 the long press, 2 the trigger tap at the laser, 3 a command) | the weapon laser is switched |
| `TTWVR:OnZoomChange` | new level, old level (0..2) | TTWVR's scope zoom changes (the support hand's trigger tap or TTWVRStepScopeZoom) |
| `TTWVR:OnPouch` | hand, 1 at the ammo pouch / 0 away | a hand reached the ammo pouch or left it (taking a magazine from it: `OnReloadState` to 5, a new magazine in the hand) |
| `TTWVR:OnTwoHandGrip` | hand (0 left, 1 right), 1 grabbed / 0 released | the support hand grabbed/released the equipped weapon, or the main hand released/re-grabbed it while held with the other hand (also readable via `TTWVRIsTwoHanded`) |

```
scn MyTTWVRShot
int rounds
Begin Function {rounds}
  PrintC "shot, %g left" rounds
End
; once, from a quest script:  SetEventHandler "TTWVR:OnShot" MyTTWVRShot
```

## Script commands

For the player's current gun as TTWVR handles it. Getters return -1 when no gun is out (or TTWVR's place was
not found); setters return 1 when done.

| command | arguments | returns / does |
| --- | --- | --- |
| `TTWVRIsGunDrawn` | | 1 a gun is out |
| `TTWVRGetRounds` | | rounds in the gun |
| `TTWVRGetTubeRounds` | | shells TTWVR counts in a tube gun's tube |
| `TTWVRIsChambered` | | 1 a round is chambered |
| `TTWVRGetBoltHold` | | 0 not held, 1 held open by hand, 2 held after the last round |
| `TTWVRGetMagState` | | TTWVR's magazine state (0 in the gun, 1 in the hand, 2 none, more in 1.1.7) |
| `TTWVRGetSlideOffset` | | where TTWVR draws the slide (0 closed) |
| `TTWVRIsOpenBolt` / `TTWVRIsWorkedByHand` / `TTWVRIsTubeGun` | | 1 / 0, as TTWVR decided it for this gun |
| `TTWVRGetWeaponKey` | key (string) | the gun's weapons.d key as a number, -1 if not there |
| `TTWVRSetRounds` | n | sets the rounds (TTWVR's own way of doing it) |
| `TTWVRSetTubeRounds` | n | sets the shells TTWVR counts in the tube |
| `TTWVRSetChambered` | 0 / 1 | empties / fills the chamber (TTWVR's flag only, no round taken or added) |
| `TTWVRSetBoltHold` | 0 / 1 / 2 | lets the bolt go / holds it open as by hand / as after the last round (TTWVR's spring moves it there) |
| `TTWVRSetWeaponKey` | key (string), n | sets a weapons.d key of the current gun for this session; -1 removes it |

VR controllers, as TTWVR reads them (the physical hands: 0 left, 1 right, whatever the handedness):

| command | arguments | returns / does |
| --- | --- | --- |
| `TTWVRGetVRBackend` | | 1 OpenXR, 2 OpenVR, 0 unknown |
| `TTWVRGetVRButtons` | hand | pressed buttons as bits: 1 X/A, 2 Y/B, 4 grip, 8 trigger (both past half), 16 stick click, 32 menu (left), 64 thumb on the thumbrest; -1 when VR input is not there |
| `TTWVRIsVRButtonPressed` | hand, bits | 1 if all those buttons are pressed |
| `TTWVRGetVRAxis` | hand, axis | 0 stick x, 1 stick y (-1..1), 2 trigger, 3 grip (0..1) |
| `TTWVRVRHaptic` | hand, strength (0..1), milliseconds | a vibration through TTWVR's own VR backend (up to 5 s) |
| `TTWVRGetWeaponHand` | | the hand the weapon is in: 0 left, 1 right |
| `TTWVRGetDrawnHolster` | hand | the numbered holster (1..8) the weapon in that hand came from, 0 none (-1: a TTWVR without numbered holsters) |
| `TTWVRIsHandAtPouch` | hand | 1 the hand is at the ammo pouch |
| `TTWVRSetLaser` / `TTWVRGetLaser` | 1/0 | the weapon laser on / off; whether it is on |
| `TTWVRHasLaser` | - | 1 the current weapon has a laser node |
| `TTWVRToggleLaser` | - | switches the laser over; returns the new state |
| `TTWVRGetLaserDistance` | - | units from the laser to what it hits; -1 off or nothing hit |
| `TTWVRSetLaserColour` / `TTWVRGetLaserColour` | 0 red, 1 green, 2 blue, -1 | one colour for every laser this session; -1 back to the weapon's own |
| `TTWVRSetLaserTouch` / `TTWVRGetLaserTouch` | units (float) | the trigger-tap distance (ini fTouchDistance) for this session; 0 never |
| `TTWVRGetScopeZoom` | - | TTWVR's scope zoom level of the current weapon (0..2; -1 unknown) |
| `TTWVRStepScopeZoom` | - | TTWVR's own zoom step, as the trigger tap; 1 changed (no TTWVR scope: 0) |

What each numbered holster holds is the game's hotkey of the same number (TTWVR draws hotkey N from holster N): read it with JIP LN's hotkey commands.

Touch (other than the thumbrest) is not in TTWVR's input, so there is no touch command.

```
if TTWVRIsChambered == 0 && TTWVRGetRounds > 0
  TTWVRSetBoltHold 1
endif
TTWVRSetWeaponKey "openstroke" 1
```

Opcodes 0x4A00-0x4A3F (64 kept, 35 used). This range is NOT assigned by the xNVSE team yet: it is one no plugin on the author's
setup uses (nvse.log), and at load the extender checks with xNVSE's command table that none of it is taken -
if any is, it registers no command and logs it. Before a public release the range must be requested from the
xNVSE team; a new range means saving scripts that use these commands again in the GECK.

## Support-hand grip speed

TTWVR checks the support hand's points against the weapon's surface ("is this point inside the gun": rays
counted through its triangles). For a weapon it has no ready-made surface for (`grips.bin`: mod guns), the
surface is the drawn model, and its grid query took every cell of the box around each ray: on a dense mesh
(Gun and Friends' 10mm SMG, 22 000 triangles) holding the gun with the second hand gave frames of 140-200 ms.
The extender replaces that query with one that walks only the cells along the ray, on a finer grid of its own
(about two cells per triangle, built once per surface in ~7 ms), and asks TTWVR's own ray-triangle test with
TTWVR's own rule, so the answers are the same (`test gripfast <TTWVR.dll>`: 3000 rays on a 22 000-triangle mesh,
no difference, ~25x faster than TTWVR's query). Its segment test (does a segment cross the surface) gets the same
treatment (3000 segments, no difference). TTWVR's ready-made surfaces (`grips.bin` in TTWVR.dat, keyed
`<editor id>@<mod set>`, `research/nvg2.py` reads it) are the vanilla meshes as they are, not simplified ones,
so a dense mesh added there would be just as slow. Off: `[Grip] bFastInsideTest=0`.

A hitch sampler for such cases: `[Log] bHitchSampler=1` (or an empty file `hitch.on` in `My Games\FalloutNV\TTWVR Weapon Extender`) writes
every frame over 40 ms to `hitches.log` with the TTWVR code the game thread was in.

## Collimator shader v2

Made by `ttwvr-patch-kit\tools\holoshader2.py` from `shaderpackage013.sdp`. Only this mod ships it, so patches
cannot conflict over it. The plugin writes the global settings into its constants as it loads it:

```
; NVSE\Plugins\TTWVR\collimator.d\mysettings.txt (later files override earlier ones)
colour = 4.5, 0, 0        ; reticles whose height map has blue 0 (v1 overlays)
glint = 0.95, 0.75, 0.5   ; the glass' colour with the sun on the shooter's side
glint_power = 2           ; how fast the glass turns with the sun's angle
alpha_gain = 4            ; reticle coverage x this (more: a reticle stays solid over a bright sky)
brightness = 1            ; x the brightness in the height map's blue (overlays v2; above 1 the HDR washes red to orange)
```

The values above are the defaults. Overlays made for v1 look exactly as before:
the fixed colour, no glass. This was checked with a bytecode emulator against v1 on all 19 shaders. All 19 also
pass D3D9's own validation.

New overlay textures (made with `holotex.py`, put on the overlay with `holo2.py`):

- **Reticle colour per weapon**: `holotex.py <reticle> <out_h.dds> --brightness 6 --colour <out_c.dds> 0.1,1,0.2`
  writes the brightness into the height map's blue channel and makes a colour texture. Leave out `R,G,B` to take
  the reticle image's own colours (multi-colour reticles). Then use `holo2.py ... --colour <out_c.dds>`.
- **Glass**: `holotex.py ... --glass <out_g.dds> 0.35,0.55,1,0.12 --edge 0.25` makes the tint (rgb) and how
  much glass shows (alpha, rising toward the rim). Put it on with `holo2.py ... --glass <out_g.dds>`. The shader
  computes a per-pixel curved meniscus lens normal, true view-dependent Fresnel (`t6` per eye in VR), and a broad
  per-pixel Blinn-Phong sun reflection (`t1`, `c3`, `glint`, `glint_power`), so the center stays clear (`0.25x` mask)
  for aiming while edges and the sun-facing side shimmer smoothly from cool tint to warm dichroic amber. Only the
  sun counts, not point lights.

## Runtime NIF / KF recipes (`mesh_patches.d`)

Patches can edit original weapon `.nif` meshes and `.kf` animations at runtime instead of redistributing modified
assets. Recipes live in `Data\NVSE\Plugins\TTWVR\mesh_patches.d\*.txt` (loaded in alphabetical order; duplicate
`[path]` sections merge in order).

* **How it works:** the extender hooks `BSStream::LoadFile` in `FalloutNV.exe` (located by byte pattern, no hardcoded
  addresses) and intercepts every `.nif` and `.kf` load from `FalloutNV.exe`, `kNVSE`, and `TTWVR.dll` — both loose
  files and `.bsa` archives. If no `mesh_patches.d\*.txt` recipes are present, the hook is not installed; non-matching
  paths pass straight through, keeping 100% compatibility with traditional `.nif`/`.kf` patches.
* **Disk cache (`mesh_cache\`):** patched buffers are cached in
  `Documents\My Games\FalloutNV\TTWVR Weapon Extender\mesh_cache\<fnv1a64>.bin`. The cache key hashes the original
  file bytes, the recipe ops, and the last-write time + size of every referenced `attach_nif` addon, so edits to
  recipes, addons, or original weapon mods invalidate the cache automatically.
* **Syntax:**
  * Section header: `[meshes\weapons\MyMod\Gun.nif]` (case-insensitive, `meshes\` prefix normalized automatically).
  * Comments: lines starting with `;` or `#`. Quotes `"..."` may wrap arguments with spaces.
  * Target selectors: `"*"` = root node (block 0); `"NodeName"` = matching `NiAVObject` / `NiControllerSequence` block;
    `"#<idx>"` = exact block index (for unnamed or duplicate-named blocks).

### Virtual file alias

| directive | arguments | effect |
| --- | --- | --- |
| `source` | `"<orig_rel_path>"` | Redirects a non-existent virtual `.nif`/`.kf` path to load from `<orig_rel_path>` (loose or `.bsa`) before applying this section's operations (e.g. aliasing `2hr*` kfs to `2hl*` without duplicating files). |

### NIF operations (`20.2.0.7`, `bsver 34`)

| operation | arguments | effect |
| --- | --- | --- |
| `rename_node` | `"<target>" "<new_name>"` | Renames a `NiAVObject` node/shape (`"<target>"` may be a name or `#<idx>`). |
| `set_flags` | `"<target>" <=\|\|\|&> <u32>` | Sets (`=`), ORs (`\|`), or ANDs (`&`) the 32-bit `NiAVObject::flags` (e.g. `set_flags "Dot:0" \| 1` to hide, `= 0x8000F`). |
| `set_transform` | `"<target>" [t=x,y,z] [r=r0..r8] [s=scale]` | Sets local translation, 3×3 rotation matrix (row-major), and/or uniform scale on a `NiAVObject`. |
| `add_node` | `"<parent>" "<name>" [t=x,y,z] [r=r0..r8] [s=scale] [flags=u32]` | Creates a new `NiNode` (default `flags=0x000E`) and attaches it as a child of `<parent>` (`"*"` = root). Ideal for `##TTWVRLaser` and helper pivot nodes. |
| `reparent` | `"<node>" "<new_parent>"` | Moves `<node>` from its current parent to `<new_parent>` (updating parent child lists). |
| `remove_child` | `"<parent>" "<child>"` | Unlinks `<child>` from `<parent>`'s children list (removes painted laser beams, duplicate magazines, or old reticles without rebuilding block indices). |
| `shader_flags` | `"<shape>" <sf1\|sf2> <=\|\|\|&> <u32>` | Modifies `BSShaderProperty::flags1` (`sf1`) or `flags2` (`sf2`) on `<shape>` (e.g. `shader_flags "Glass:0" sf1 & 0xFFFFFF7E` to clear specular/env glare). |
| `set_texture` | `"<shape>" <slot> "<dds_path>"` | Replaces texture slot `0..5` in `<shape>`'s `BSShaderTextureSet` (0 = diffuse, 1 = normal, 3 = height/parallax, 5 = env mask). |
| `bake_shape` | `"<shape>"` | Bakes `<shape>`'s own local transform (`t`, `r`, `s`) into its vertices, normals, tangents, and bounding sphere, then resets its transform to identity. |
| `balance_mag` | `"<mag_node>" [axis]` | Adds unused anchor vertices to shapes under `<mag_node>` so TTWVR's spare-magazine pouch check passes (`balancemag.py` equivalent; pass `axis` for long rockets/cylinders). |
| `unshare_shader` | *(none)* | Duplicates any `BSShader*Property` + `BSShaderTextureSet` shared by multiple shapes so every geometry owns its own shader (prevents dropped geometry in Gamebryo). |
| `split_shape` | `"<src_shape>" "<new_parent>" "<new_node>" "<new_shape>" "<tri_spec>"` | Splits selected triangles (`<tri_spec>`, e.g. `"0-47,60-71"`) out of `<src_shape>` into a new `NiNode`/`NiTriShape` under `<new_parent>` with its own unshared shader (for separating charging handles or bolts). |
| `attach_nif` | `"<parent>" "<addon_nif_rel_path>"` | Merges an original mini-NIF (e.g. `meshes\TTWVR\addons\<mod>\<hash>.nif` containing `HoloSightLens` + `HoloSightOverlay` or procedural clip parts) under `<parent>`, remapping all block/string indices cleanly. |

### KF animation operations (`NiControllerSequence` / `BSAnimGroupSequence`)

| operation | arguments | effect |
| --- | --- | --- |
| `kf_rename` | `"<old_node>" "<new_node>"` | Renames a controlled block's target node name inside the `.kf` sequence. |
| `kf_priority` | `"<node>" <u8>` | Sets the blend priority (`0..255`) of `<node>`'s controlled block. |
| `kf_remove_block` | `"<node>"` | Removes `<node>`'s controlled block from the `.kf` sequence. |
| `kf_strip_text_keys` | `["<key_name>"]` | Removes matching text keys (e.g. `"interruptLoop"`) from `NiTextKeyExtraData`, or all text keys if omitted. |
| `kf_set_meta` | `[cycle=u32] [freq=f] [start=f] [stop=f]` | Updates sequence cycle type (`0` = loop, `2` = clamp), frequency, start time, and stop time. |
| `kf_hold_node` | `"<node>" x,y,z [priority]` | Adds or replaces a constant-position translation track holding `<node>` still at `(x,y,z)` (default priority `30`, useful for `y`-driven bolts during attack loops). |
| `kf_freeze_node` | `"<node>" x,y,z [qw,qx,qy,qz]` | Freezes an existing `<node>` transform interpolator to constant translation `(x,y,z)` and optional quaternion `(qw,qx,qy,qz)`. |
| `kf_cut_loop` | `["<node>"]` | Cuts secondary return bounce keys from a firing loop track (`amloops.py` equivalent; applies to `<node>` or all matching bolt tracks if omitted). |

Example (`NVSE\Plugins\TTWVR\mesh_patches.d\MyMod.txt`):
```ini
[meshes\weapons\MyMod\RifleRD.nif]
rename_node "##Bolt" "##MyBolt"
add_node "*" "##TTWVRLaser" t=18.5,1.2,0.0 r=0,1,0,-1,0,0,0,0,1 s=1 flags=0x8000E
remove_child "Laser" "LaserBeam:0"
bake_shape "##Mag:0"
balance_mag "##Mag"
attach_nif "*" "meshes\\TTWVR\\addons\\MyMod\\holo_kobra.nif"

[meshes\AnimGroupOverride\MyRifle\_1stPerson\2haAttackLoop.kf]
kf_strip_text_keys "interruptLoop"
kf_hold_node "##MyBolt" 0,0,0 55
```
- Under DLSS every visible pixel of the overlay writes the gun's motion. Keep the glass alpha low.

A patch that still ships `Shaders\Loose\PAR20xx.pso` is overruled, and the log names each such file. Move it with
`holomigrate.py <mod> <ns> R,G,B` (its old HOLO_COLOUR) and delete its `Shaders\Loose`. Done for the Another
Millenia and WNM patches (2026-11-19): their dots look as before (checked with the bytecode emulator).

## ProjectUITile in VR

Mods that render live UI tiles onto 3D weapon screens via JIP LN's `ProjectUITile` (e.g. Another Millenia's Heartbeat Sensor) hit two TTWVR issues:

1. **Empty render target (`0,0,0,0`):** TTWVR scales `Tile::x` on `HUDMainMenu` children for the VR HUD (`UI Scale`), shifting off-screen tiles (such as `x=-15000`) thousands of pixels outside `BSTextureManager::GenerateRenderedUITexture`'s capture frustum.
2. **Static texture under Full Body:** `Player.ProjectUITile` only swaps the texture on `Player->node1stPerson`, while TTWVR Full Body renders the 3rd-person weapon mesh at the same world pose with the original static texture.

With `[UI] bFixProjectUITile=1` (default), the extender patches JIP LN's `GenerateRenderedUITexture` in memory (found by byte pattern, no hardcoded addresses) to align the capture frustum to the tile's live `worldTranslate` (centered by the tile's `width`/`height` traits) and mirrors the resulting `NiRenderedTexture` onto the matching 3rd-person block via JIP LN's `NiReplaceObject`.

## Build

`build.bat` (Visual Studio 2019+, x86, static CRT) makes `build\ttwvr_weapon_extender.dll` and `build\test.exe`:

- `test scan <TTWVR.dll>`: finds the hook places in a mapped (not run) TTWVR.dll.
- `test weapons <data dir> <edid>`: reads weapons.d.
- `test exe <FalloutNV.exe>`: checks the shader and `BSStream::LoadFile` hook places in the game's exe (run it after any change to them).
- `test meshpatch <dir-or-file>`: lossless binary round-trip verification of the NIF/KF parser/serializer on every `.nif`/`.kf` under a directory.
- `test apply-recipes <recipe.txt> <orig_mod_dir> <data_dir>`: applies every recipe in `<recipe.txt>` to the original mod's files and verifies zero parse/apply errors.
- `test mp153 <Data folder> [--without]`: runs `tubechamber=` (the MP-153) against a model of TTWVR's tube-gun code, read from its disassembly and checked against probe.log, through 12 scenarios (the last two: the xNVSE events and the script commands, with a stand-in for xNVSE) (emptying, shells, trigger and hand release, hand lock, rack). `--without`: the same gun without the key - the scenarios must fail, as the gun did in game.
- `test openstroke <Data folder> <editor id> [--without]`: runs `openstroke=` against a model of TTWVR's open-bolt slide spring (full auto: the bolt must reach the front after each shot and be back before the next).
- `test collimator <data dir> <in.pso> <out.pso>`: applies collimator.d to a shader.
- `test cases` / `build` / `hook`: the Data Merge tests.

## Not yet

The next stages: magazine bay, grenade launcher,
two-mechanism guns, shell holders (a side saddle on the gun, such as the MP-153's and KS-23's, maybe a bandolier
on the body: shells put in and taken out by hand), an open bolt kept when the gun is put away.
