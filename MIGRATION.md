# Moving to TTWVR Weapon Extender

TTWVR Weapon Extender is one xNVSE plugin that takes over from **TTWVR Data Merge** (the table merger) and from
**Shader Loader - NVSE** (loose shaders), and adds per-weapon switches, script commands and events, lasers, scope
reticles and more (see `README.md`). This page is for players moving from the old setup and for authors moving a
patch to it. A Russian version is in `MIGRATION.ru.md`.

## For players

1. **Turn the old pieces off.**
   * the mod **TTWVR Data Merge** (`ttwvr_data_merge.dll`): disable it in the mod manager;
   * if you used them instead: the MO2 plugin `plugins\ttwvr_data_merge` (MO2 Settings > Plugins) or the Vortex
     extension of that name;
   * **Shader Loader - NVSE**, if TTWVR patches were the only reason you had it (the extender reads
     `Data\Shaders\Loose` the same way, so nothing else loses it).
2. **Install TTWVR Weapon Extender** like any mod. Its place in the load order does not matter. Requirements:
   xNVSE, JIP LN NVSE, TTWVR 1.1.7 (1.1.2 works for everything but the newest features).
3. **Update the weapon patches** to their Weapon Extender versions (Another Millenia patch, WNM patch, ...). Old
   versions still work: their table fragments are merged the same way, and a patch that still ships
   `Shaders\Loose\PAR20xx.pso` is overruled by the extender's own collimator shader (the log names each such file).
4. **Start the game once and read the log**:
   `Documents\My Games\FalloutNV\TTWVR Weapon Extender\TTWVR Weapon Extender.log`. You want to see
   `redirect installed ... TTWVR.dat is read from the merged archive`, the `weapons.d: N weapon(s)` line and no
   `skipped` lines. The old merger's folder `Documents\My Games\FalloutNV\TTWVR Data Merge` can be deleted.
5. **Settings** live in `Data\NVSE\Plugins\ttwvr_weapon_extender.ini` (grip speed, logs, laser buttons; the file
   explains each key). Collimator (red dot) colour and glass in `Data\NVSE\Plugins\TTWVR\collimator.d\`.

Going back: disable the extender and enable TTWVR Data Merge again. Nothing on disk was changed.

## For patch authors

Nothing you made has to be redone. In order of importance:

1. **Table fragments** (`NVSE\Plugins\TTWVR\<table>.d\<mod>.txt`): unchanged format, unchanged folders, merged the
   same way (a record replaces TTWVR's record with the same key; between two mods the file whose name sorts later
   wins). `tools\validate.py` of the patch kit still checks them.
2. **Requirements**: replace "TTWVR Data Merge" and "Shader Loader - NVSE" by "TTWVR Weapon Extender".
3. **Shaders**: ship none. Move the reticle colour of your red dots into textures and delete your
   `Shaders\Loose`:
   `python K\tools\holomigrate.py <your mod folder> <namespace> R,G,B` (R,G,B = the HOLO_COLOUR your shaders had).
   It writes the height maps with the brightness in blue and a colour texture under
   `textures\effects\TTWVR\<namespace>\`; the dots look as before.
4. **Name tricks by script** (renaming a weapon so TTWVR takes it for an open-bolt SMG or a shotgun) are no longer
   needed: one line in `NVSE\Plugins\TTWVR\weapons.d\<mod>.txt` per weapon, e.g.
   ```
   weapmymp40     openbolt=1
   weapmypumpgun  shotgun=1
   ```
   Remove the `SetName` lines from your `gr_` script afterwards (or the weapon keeps its odd name).
5. **New things you can add** (all per weapon in `weapons.d`, see the README):
   * `openstroke=1` - an open-bolt gun's bolt cycles on every shot;
   * `boltlock=0`, `manuallock=0`, `semiauto=1`, `selfloading=1`, `tubechamber=1`, `noport=1`,
     `shellrelease=1` - bolt and tube behaviour;
   * `boltride=<node>` (+ `boltridetravel`, `boltridescale`, `boltrideslide`) - slave a sibling bolt, slide, or
     slide-catch node to the weapon's main `y` node on every shot, manual rack, and empty-magazine bolt lock;
   * `scopereticle=<dds>` (+ `scopehideopen=1`) - the weapon's own reticle in TTWVR's 3D scope (`K\tools\reticletex.py`
     draws duplex, mil-dot, German #1, PSO-1, ACOG, SUSAT, PGO-7 and others), with optional hiding while a
     break-action hinge is open;
   * `laser=<node>` (+ `lasercolour`, `laserrange`, `laserhideopen=1`) - a working laser sight from a node of the mesh
     (`K\tools\lasernode.py` puts the node where a painted beam starts, or at the front of a laser module), with
     optional hiding while a break-action hinge is open;
   * `bayonet=<node_or_shape>` (+ `bayonetmod`, `bayonetweap`, `bayonetx`) - a working bayonet on a firearm (front
     blade stabs, slow-stabs, and slashes with **Melee Weapons** scaling, blade impact sounds, and slash decals on
     actors; rear stock bashes stay **Unarmed**; supports weapon-mod bayonets via `bayonetmod=<1|2|3|imodEditorID[,...]>`
     — single or comma-separated mod slots / IMOD EditorIDs, e.g. `bayonetmod=3` or `bayonetmod=2,3` — checking
     `ExtraWeaponModFlags` `0x8D` plus live 1st-person scene-graph visibility);
   * `removemag=1` - one-shot launchers whose rocket is a magazine: the shot takes the magazine away.
6. **Scripts** can read and drive TTWVR now: 35 commands (`TTWVRGetRounds`, `TTWVRSetBoltHold`,
   `TTWVRGetVRButtons`, `TTWVRSetLaser`, `TTWVRGetScopeZoom`, ...) and 13 events (`TTWVR:OnShot`,
   `TTWVR:OnMagOut`, `TTWVR:OnDraw`, `TTWVR:OnLaser`, `TTWVR:OnZoomChange`, ...) - README sections "xNVSE events"
   and "Script commands". The opcode range 0x4A00-0x4A3F is not assigned by the xNVSE team yet; scripts compiled
   against it may need recompiling after a release that changes it.
7. **Kit changes** worth knowing (patch kit README, "What changed" and rules sections): the AM examples take their
   paths from `examples\am\amwork.py` (environment variables `AMWORK`, `AMMODS`, `AMBSA`); `balancemag.py --axis` for
   long magazines; `lasernode.py`, `reticletex.py`, `sameworld.py` fixed for two arguments; `validate.py` knows all
   new `weapons.d` keys (`boltride*`, `scopehideopen`, `laserhideopen`, `bayonet*`); full recipes added for
   break-action 3D scopes/lasers, working bayonets, and ESP-less Akimbo-to-single pistol conversions.
8. **Migrating to a zero-asset patch (no modified `.nif` / `.kf` files):**
   You no longer need to redistribute modified `.nif` meshes or `.kf` animations from the original weapon mod.
   TTWVR Weapon Extender patches them in memory at load time from `NVSE\Plugins\TTWVR\mesh_patches.d\<mod>.txt`
   (see `README.md`, "Runtime NIF / KF recipes").
   * **Convert an existing manual patch automatically:**
     ```powershell
     python K\tools\patch_to_recipe.py "<mods\OriginalWeaponMod>" "<mods\TTWVR - MyMod Patch>" "<mods\TTWVR - MyMod Patch>" <mod>
     ```
     The tool diffs every `.nif` and `.kf` in your patch against the original weapon mod, emits declarative recipe
     ops (`rename_node`, `add_node`, `remove_child`, `bake_shape`, `balance_mag`, `split_shape`, `set_texture`,
     `kf_*`, `source`, etc.), and extracts any newly added geometry (such as `HoloSightLens` + `HoloSightOverlay`)
     into deduplicated, 100%-original mini-NIFs under `meshes\TTWVR\addons\<mod>\`.
   * **Verify before deleting old files:**
     ```powershell
     test.exe apply-recipes "<patch>\NVSE\Plugins\TTWVR\mesh_patches.d\<mod>.txt" "<mods\OriginalWeaponMod>" "<patch>"
     ```
     Confirm `0 fail`, then delete the copied original `.nif`/`.kf` folders from `<patch>\meshes\` (keeping only
     `meshes\TTWVR\addons\<mod>\`). Also replace any derived third-party `.dds` textures (such as cleaned sight
     glass) with procedural textures under `textures\effects\TTWVR\` via `set_texture`.
   * **Backwards compatibility & cache:** old manual `.nif`/`.kf` patches still work unchanged. For recipe patches,
     patched buffers are cached in `Documents\My Games\FalloutNV\TTWVR Weapon Extender\mesh_cache\` and invalidated
     automatically whenever a recipe, addon `.nif`, or original mod file changes.
