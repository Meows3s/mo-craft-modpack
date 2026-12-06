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

Around 66 mods, grouped by what they're for:

**Create and Create adjacent**

`Create` · `Create Aeronautics` (+ Toolgun, Avionics) · `Create: Loconautics` · `Create Propulsion:
Simulated` · `Create: Power Grid` · `Create: Diesel Generators` · `Create Big Cannons` · `Create Deco`
· `Create: Lightworks` · `Create: Mobile Packages` · `Create: Proximity` · `Create: Sound of Steam` ·
`Create Jetpack` · `Create: Power Loader` · `Sable` (+ Sable Power Loader Compat)

**World generation**

`Biomes O' Plenty` (+ Block Variants support) · `Even Better Nether` · `TerraBlender` · `Lithostitched`
· YUNG's suite (`Better Caves`, `Desert Temples`, `Dungeons`, `End Island`, `Jungle Temples`,
`Mineshafts`, `Nether Fortresses`, `Ocean Monuments`, `Strongholds`, `Witch Huts`, `Bridges`,
`Cave Biomes`, `Extras`)

**Performance and visuals**

`Sodium` · `Iris Shaders` · `Entity Culling` · `ImmediatelyFast` · `BadOptimizations` · `Distant
Horizons` (long-distance terrain) · `FerriteCore`

**Maps and information**

`Xaero's World Map` (+ `MapSyncer`) · `Just Enough Items (JEI)` · `WTHIT` (what am I looking at) ·
`Chunky` (pre-generation)

**Tech, utility and QOL**

`CC: Tweaked` (computers) · `Sound Physics Remastered` · `Simple Voice Chat` · `Keep Some Modded
Inventory` · `Ametrin API` · `Architectury API` · `Athena` · `bad packets` · `Cloth Config API` ·
`Geckolib` · `GlitchCore` · `Kotlin for Forge` · `MezzConfig` · `playerAnimator` · `Resourceful Lib` ·
`Ritchie's Projectile Library` · `YUNG's API`

## Tweaks
Some changes have been made to encourage use of Create content. Here are the biggest differences from vanilla:

- **The Nether is 1:1.** Portals no longer give you an 8× distance shortcut.
- **Elytra can't be boosted with fireworks.** Removing the elytra entirely felt too severe, so they have been nerfed instead. You can still glide, but you can't use rockets to keep flying (make an airship or use a jetpack)
- Speaking of, **the jetpack** is intended to replace scaffolding when building. You can use it to hover and fly around slowly. It needs to be filled with compressed air to function.

## Troubleshooting
- **Mods didn't update / something's missing**: just relaunch. The bootstrap re-reads `pack.toml` every
  launch.
- **Out of memory or stuttering**: raise the instance's maximum memory or disable distant horizons.
- **Can't connect**: make sure you are on the whitelist.
