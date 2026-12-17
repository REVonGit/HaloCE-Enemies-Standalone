# Halo CE Enemies, standalone version

Halo: Combat Evolved's enemies (Covenant, Flood, Sentinels and Marines), plus the Digsite / SPV3 / Halo 2 enemies (all in the Covenant pack) and Mercury Rising's (its six Sentinels, the Artybug, the Geist, the Dr'aeth, female Marines and field medics), as UZDoom / GZDoom monsters that need **no HaloDoom Evolved**. They play on any IWAD, next to other gameplay and weapon mods.

What the standalone core (inside the Covenant pack) adds over the HDE version:
* **Built-in API:** the enemy API is inside the core, as `HCES_EnemyBase`.
* **Own projectiles and shields:** projectiles, grenades, explosions and shields are ported from HDE (`hces_lib.zsc`), with HDE's sprites, models and sounds renamed `HCES_` / `HZ**` / `HCES/...`, so nothing clashes with other mods.
* **Loot director:** `hces_loot.zsc` drops vanilla Doom weapons, ammo, health and armor by what the player needs.

For shared AI changes, run `python -B devtools/sync_standalone_ai.py --check` from the sibling
**HaloCE-Enemies-HDE** checkout. Use `--write` there after reviewing edits to the shared files.
The standalone test in HDE-Maps' `tools/enemylab` runs against Doom II and these four packs alone.

The carried gun name controls combat roles and weapon limits. It also determines the Marine's
repair eligibility and the weapon a Flood form inherits from a living host. Standalone's loot
director still selects Doom items. Ballista bolts stick before bursting into 45 needles, and
the Gorgon's splinters fly straight.

**Halo CE AI** exposes the loot amount (`hces_loot`) and the Doom weapon toggle
(`hces_loot_weapons`). Unclaimed weapons from the loot director expire after 60 seconds by
default. Set `hce_dropdespawn` to 0 to keep them. Map weapons, collected guns, health,
armor, ammo and non-weapon replacements are exempt.

## Layout

```
packs/<Pack>/        each folder is exactly the root of one pk3: edit files here
  HaloCE_Standalone_Covenant/    the main pack: the Core (enemy AI, HDE-derived projectiles / effects, loot director,
                                 handler, CVars, console commands), the Covenant (Grunts, Jackals, Elites, Hunters, and
                                 the Digsite / SPV3 / Halo 2 enemies: Drones, Brutes, Engineer, Blind Wolf,
                                 Slug Men, Drinol, carbine Elites) and the enemy dialogue
  HaloCE_Standalone_Marines/     the Marines, their arsenal and Sergeant Johnson, with the Marine dialogue
  HaloCE_Standalone_Flood/  _Sentinels/
build.py, Build_PK3s.bat   compile packs/ into dist/*.pk3, plus the merged pack
Build_Halo_NPCs.bat        just the merged pack, every pack in one file (build.py --combined)
tools/                     merge_hce_packs.py (merging)
docs/PACK_README.md        the full player-facing manual
docs/HACKING.md            forking and editing: where to change what, the rules that keep forks compatible
```

## Compiling

You need Python 3 and nothing else. On Windows, double-click `Build_PK3s.bat`.

```
python build.py              # every pack -> dist/<Pack>.pk3, plus the merged pack
python build.py Covenant     # just the packs whose folder name contains "Covenant"
python build.py --no-merged  # skip the merged pack
python build.py --combined   # only the merged pack (Build_Halo_NPCs.bat)
python build.py --force      # rebuild everything, changed or not
```

* **Incremental:** only what changed is rebuilt. A pack whose files are the same as at its last build is skipped (`dist/.buildcache.json` remembers), so a full build takes about 20 s and a rebuild after one edit about a second.
* **Compression:** sounds and images, which are compressed already, are stored as they are, and text and models are deflated. That took a full build from about 18 s to about 4 s, for about 1 MB more per pk3.
* **Byte-stable:** the same files always give the same pk3.

**GitHub Actions** (`.github/workflows/build.yml`) compiles everything (`--force`) on every push to `main`. The pk3s are under the run's *Artifacts*. Pushing a tag such as `v1.2` also attaches them to a GitHub Release:

```
git tag v1.2 && git push origin v1.2
```

## Load order

```
HaloCE_Standalone_Covenant.pk3 -> HaloCE_Standalone_Flood / _Sentinels / _Marines.pk3 (any) -> other mods -> nashgore.pk3 (optional, last)
```

* **Covenant first:** `HaloCE_Standalone_Covenant.pk3` carries the Core, so it's the one pk3 that's always needed; Flood, Sentinels and Marines load after it.
* **Everything in one file:** `Halo NPCs Standalone.pk3` (double-click `Build_Halo_NPCs.bat`, or `python build.py --combined`).
* **Don't mix:** don't load the merged pack together with the separate packs, and don't load old `HaloCE_Standalone_Core`, `HaloCE_Enemies_Voices` or `HDE_CE_Covenant_Standalone` pk3s from an earlier download: the Covenant pack contains them now. Delete them from your `dist/` folder.

## Editing notes

* **Core sources:** the core's own sources (in `packs/HaloCE_Standalone_Covenant/`) are `ZScript/HaloCE/hces_api.zsc` (enemy AI), `hces_lib.zsc` (projectiles, effects, shields), `hces_loot.zsc` (loot director) and `hce_handler.zsc` (Doom monster replacement).
* **ZScript:** `packs/HaloCE_Standalone_Covenant/zscript.txt` includes the Core, Covenant and Digsite files in load order.
* **Regenerating:** the HDE repo's `generator/build_standalone.py` writes separate Covenant and Digsite packs. Merge fresh ones into one Covenant folder: `python tools/merge_hce_packs.py HaloCE_Standalone_Covenant.pk3 HaloCE_Standalone_Digsite.pk3 -o cov.pk3`, then unpack it over `packs/HaloCE_Standalone_Covenant/`. Back up local edits before regenerating. The generator now reuses this checkout's particle library, beam effects and textures when the two repositories sit side by side. To refresh just the shared AI, see the HDE repository's `devtools/sync_standalone_ai.py` and run it first with `--check`.
* **Defaults:** Core's `cvarinfo.txt` holds the defaults: `hces_loot`, `hces_loot_weapons`, `hce_nerf_projectiles` (0.3 here), `hce_nerf_health` and `hce_nerf_shields`.

## Credits and rights

* **Halo assets:** Halo, its characters, models, textures and sounds are property of Microsoft / 343 Industries / Bungie, used under the Game Content Usage Rules (non-commercial).
* **Digsite and SPV3:** the Digsite enemies (in the Covenant pack) use Digsite source assets (licensed for MCC projects only) and SPV3 content. **Keep this repository private** unless you have cleared that.
* **HaloDoom Evolved:** the projectile, effect and shield code and its sounds, sprites and models are ported from HaloDoom Evolved (Local_DEV); see `CREDITS_STANDALONE.txt` in the core.
* **Gore:** the gore stumps and gore textures are by Tropical Thunder 98, from the XAM Campaign Overhaul.
* **Engineer:** from Halo CE Ruby's Rebalance.
* **Blind Wolf:** created by SOI_7.
* **Marine kit:** the extra Marine accessories and permutations are Elefant's.
* **Additional Brute and Elite content:** by Shigure (the Ultra Zealot's armour and arm shield among it).
* **Elite Vanguard animations:** by Masterz1337 and Ruby of Blue (the shield Elite's animations, which the Ultra Zealot's sword stance uses).
* **Flood Jackal and Flood Wolf:** from SPV3 (CMT); their new voices and sounds by REV; the bile puddle's acid sounds from Left 4 Dead 2's Spitter (Valve); the acid effects from Brackeys' VFX bundle (CC0: particle textures by Kenney and Picster, impact sheet by CodeManu).
* **Other credits:** Lewisk3/HaloDoomEnemies (voice files). Nash's Gore Mod is optional and not included.
