![mo-craft](docs/poster.png)

# mo-craft

## Two Main Worlds:
- **Creative**: `mo-craft-creative.playit.plus` : Testing + building zone
- **Survival**: `mo-craft.playit.plus` : the classic survival experience

Everything runs on **Minecraft 1.21.1 / NeoForge 21.1.268**.

## Joining
Both servers are **whitelisted**. Ask me to be put on the whitelist.

## Installing the pack (Prism Launcher)
The pack is a [packwiz](https://packwiz.infra.link/) pack. You import it **once**, and from then on
Prism keeps your mods in sync on every launch in case of changes.

### What you need
- **[Prism Launcher](https://prismlauncher.org/)** (any recent version)
- **Java 21** (Prism can fetch it for you: Settings → Java → Download Java)
- A Microsoft account that owns Minecraft

### One-step install (for the lazy)
1. Open Prism → **Add Instance** → **Import from zip**
2. Paste this URL:

       https://github.com/Meows3s/mo-craft-modpack/releases/download/player-instance/mo-craft-instance.zip

3. Create the instance.
4. Press **Launch**. the first launch downloads every mod (a few hundred MB; give it a minute).
5. You're done!

### Manual install (for the crazy)
If you'd rather build the instance yourself:

1. **Add Instance** → Minecraft **1.21.1** → **NeoForge 21.1.268**
2. Edit the instance → **Settings → Custom commands**
3. Tick **Custom Commands** and set the **pre-launch command** to:

       "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://meows3s.github.io/mo-craft-modpack/pack.toml

4. Download [packwiz-installer-bootstrap.jar](https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest)
   into the instance's **`.minecraft`** folder.

### Recommended settings

- **Memory:** give the instance **5-8 GB** (Settings → Java → Maximum memory). The mod set is heavy.
- **Shaders:** Shaders are optional, but Iris + Sodium are included in the pack. Shaderpacks go in `shaderpacks/` as usual.

## What's in the pack?!

Around 73 mods, grouped by what they're for:

**Create and Create adjacent**

`Create` · `Create Aeronautics` (+ Toolgun, Avionics) · `Create: Loconautics` · `Create Propulsion:
Simulated` · `Create: Power Grid` · `Create: Diesel Generators` · `Create Big Cannons` · `Create Deco`
· `Create: Lightworks` · `Create: Mobile Packages` · `Create: Proximity` · `Create: Sound of Steam` ·
`Create Jetpack` · `Create: Power Loader` · `Create Ore Excavation` · `Sable` (+ Sable Power Loader Compat)

> **Ore Excavation is tuned server-side, not by the pack.** The survival world carries a datapack
> (`world/datapacks/mo-ore-tuning/`) that overrides all 29 of the mod's vein + drilling recipes:
> every vein is **infinite** (`finite: "never"`), **2x rarer** than shipped, and **hardened** — every
> extraction costs lava plus the drill matching the ore's tier (iron `drill` + 250 mB for coal/copper/
> iron/zinc/lapis/redstone/quartz/glowstone; `diamond_drill` + 500 mB for gold/emerald/nether gold;
> `netherite_drill` + 1000 mB for diamond/hardened diamond/netherite) and runs ~3x faster than shipped.
> The drill tiering is deliberately kept so no tier is dead weight. Veins are seed-derived (computed per
> chunk, no blocks placed), so tuning changes need only a `/reload` and never a world regeneration.

**World generation**

`Biomes O' Plenty` (+ Block Variants support) · `Even Better Nether` · `BetterEnd: New Dawn` (+ `BCLib`,
`WorldWeaver`, `WunderLib`) · `TerraBlender` · `Lithostitched` · YUNG's suite (`Better Caves`,
`Desert Temples`, `Dungeons`, `Jungle Temples`, `Mineshafts`, `Nether Fortresses`, `Ocean Monuments`,
`Strongholds`, `Witch Huts`, `Cave Biomes`, `Extras`)

> **The End is BetterEnd's.** BetterEnd: New Dawn replaces the End's world generator and overhauls the
> central island (pillars, exit portal, spawn platform, dragon fight). YUNG's Better End Island was
> removed because it overhauls exactly the same central-island systems and the two cannot both apply.
> The End was never generated before the switch, so nothing was lost — existing End chunks (if any
> player already has them cached) just stay vanilla at the seam.

**Performance and visuals**

`Sodium` · `Iris Shaders` · `Entity Culling` · `ImmediatelyFast` · `BadOptimizations` · `FerriteCore`

**Maps and information**

`Xaero's World Map` (+ `MapSyncer`) · `Just Enough Items (JEI)` · `WTHIT` (what am I looking at)

**Tech, utility and QOL**

`CC: Tweaked` (computers) · `Sound Physics Remastered` · `Simple Voice Chat` · `Keep Some Modded
Inventory` · `Ametrin API` · `Architectury API` · `Athena` · `bad packets` · `Cloth Config API` ·
`Geckolib` · `GlitchCore` · `Kotlin for Forge` · `MezzConfig` · `playerAnimator` · `Resourceful Lib` ·
`Ritchie's Projectile Library` · `YUNG's API`

## Distant Horizons (optional client mod — NOT in the pack)

The **server** runs **Distant Horizons 3.4.1**, so it can pre-generate and stream distant LOD terrain
to clients. DH is a **client-side rendering mod**, and it is deliberately **not** shipped in this pack
— it causes rendering problems on some machines, so it's opt-in only.

Players who don't install DH are completely unaffected: the server doesn't require it, and normal
terrain renders exactly as before.

### Installing it yourself

1. Download **Distant Horizons 3.4.1** for **1.21.1 / NeoForge** — this exact build:

       https://cdn.modrinth.com/data/uCdwusMi/versions/BoqqUsRP/DistantHorizons-3.4.1-1.21.1-fabric-neoforge.jar

   (Modrinth page: <https://modrinth.com/mod/distanthorizons/version/BoqqUsRP>)
2. Drop the `.jar` into your instance's `mods/` folder. (It is not managed by the pack, so the
   pre-launch sync will never add or remove it.)
3. **Turn OFF the auto-updater**: in-game → DH settings → Advanced → Auto Updater.

### The client version MUST match the server: 3.4.1

The server only serves LODs to clients running the **same DH build**. A mismatch — most likely caused
by the auto-updater pulling a newer build — makes you join and get **no distant terrain**, with the
server logging `IncompatibleMessageInternalEvent`. Keep DH pinned at **3.4.1**.

If your LODs break after a DH update, or the game reports `Client level loading failed`, quit the game
and delete the per-server LOD store so DH rebuilds it:

    <instance>/.minecraft/Distant_Horizons_server_data/<server name>/

## Tweaks
Some changes have been made to encourage use of Create content. Here are the biggest differences from vanilla:

- **The Nether is 1:1.** Portals no longer give you an 8× distance shortcut.
- **The jetpack** is intended to replace scaffolding when building. You can use it to hover and fly around slowly. It needs to be filled with compressed air to function.

## Troubleshooting
- **Mods didn't update / something's missing**: just relaunch. The bootstrap re-reads `pack.toml` every
  launch.
- **Out of memory or stuttering**: raise the instance's maximum memory, lower your render distance, or
  uninstall Distant Horizons if you added it yourself.
- **Added Distant Horizons and have no distant terrain / LODs**: your DH build doesn't match the
  server's — see the Distant Horizons section above.
- **Can't connect**: make sure you are on the whitelist.
