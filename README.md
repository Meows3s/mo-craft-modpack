![mo-craft](docs/poster.png)

# mo-craft

A **Create-focused** Minecraft server with a big pile of hand-picked mods.

- **Creative** — normal terrain, for building and testing contraptions. This is where everyone plays.
- **Survival** — regular terrain. Currently **offline** while it's being reset.

Everything runs on **Minecraft 1.21.1 / NeoForge 21.1.268**.

## Joining

| World | Address | Status |
|---|---|---|
| Creative | `mo-craft-creative.playit.plus` | live |
| Survival | `mo-craft.playit.plus` | offline while being reset |

Both servers are **whitelisted** — ask for your name to be added before you try to connect. The servers
are online-mode, so you need an account that owns Minecraft.

> Travel and a few other things are deliberately tuned here. See [How travel works](#how-travel-works)
> so you don't report a design choice as a bug.

## Installing the pack (Prism Launcher)

The pack is a [packwiz](https://packwiz.infra.link/) pack. You import it **once**, and from then on
Prism keeps your mods in sync on every launch — you never re-import, and you never copy jars by hand.

### What you need

- **[Prism Launcher](https://prismlauncher.org/)** (any recent version)
- **Java 21** (Prism can fetch it for you: Settings → Java → Download Java)
- A Microsoft account that owns Minecraft

### One-step install (recommended)

1. Open Prism → **Add Instance** → **Import from zip**
2. Paste this URL:

       https://github.com/Meows3s/mo-craft-modpack/releases/download/player-instance/mo-craft-instance.zip

3. Create the instance.
4. Press **Launch** — the first launch downloads every mod (a few hundred MB; give it a minute).

That zip is deliberately tiny: it contains only the instance config, an icon and the
`packwiz-installer-bootstrap` jar. **The mods are not baked in** — the bootstrap downloads and updates
them on every launch.

### Manual install

If you'd rather build the instance yourself:

1. **Add Instance** → Minecraft **1.21.1** → **NeoForge 21.1.268**
2. Edit the instance → **Settings → Custom commands**
3. Tick **Custom Commands** and set the **pre-launch command** to:

       "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://meows3s.github.io/mo-craft-modpack/pack.toml

4. Download [packwiz-installer-bootstrap.jar](https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest)
   into the instance's **`.minecraft`** folder.

### Recommended settings

- **Memory:** give the instance **4–6 GB** (Settings → Java → Maximum memory). The mod set is heavy.
- **Shaders:** optional — Iris + Sodium are included, so shaderpacks go in `shaderpacks/` as usual.

## Voice chat

The servers run **Simple Voice Chat** (proximity voice) and it's already in the pack — there's nothing
extra to install. In game, press **V** to open the voice settings and pick your microphone and output.
Voice is positional: people fade with distance, and terrain and structures muffle you thanks to
**Sound Physics Remastered**.

## What's in the pack

Around 66 mods, grouped by what they're for:

**Create and friends** — the core of the server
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

**Tech, utility and quality of life**
`CC: Tweaked` (computers) · `Sound Physics Remastered` · `Simple Voice Chat` · `Keep Some Modded
Inventory` · `Ametrin API` · `Architectury API` · `Athena` · `bad packets` · `Cloth Config API` ·
`Geckolib` · `GlitchCore` · `Kotlin for Forge` · `MezzConfig` · `playerAnimator` · `Resourceful Lib` ·
`Ritchie's Projectile Library` · `YUNG's API`

## How travel works

Some of this is intentionally different from vanilla — it's not a bug:

- **The Nether is 1:1.** Portals no longer give you an 8× distance shortcut, so the Nether is for
  resources, not fast travel. Build a rail line or take an airship.
- **Elytra can't be boosted with fireworks.** You can still glide from somewhere high, but you can't
  use rockets to keep flying.
- **The jetpack is a building tool.** Create's backtank becomes a jetpack once upgraded with brass —
  it runs on pressurized air (recharge it with your Create setup) and has a hover mode, which makes it
  great for placing blocks in 3D. It isn't meant to replace airships for long trips.
- **Power Loaders keep things running.** They load chunks so your trains, airships and farms keep
  working while you're elsewhere.

## Troubleshooting

- **Mods didn't update / something's missing** — just relaunch. The bootstrap re-reads `pack.toml` every
  launch.
- **Out of memory or stuttering** — raise the instance's maximum memory to 4–6 GB.
- **Can't connect** — check you're whitelisted, and that you own Minecraft (the servers are
  online-mode).
- **Voice chat is silent** — press **V**, check the input/output devices, and make sure your client has
  the mod (it ships with the pack).

## Maintaining the pack

`pack.toml` holds pack metadata and loader versions; `index.toml` is the generated file index;
`mods/*.pw.toml` is per-mod metadata (pinned version + hash + source). No mod jars live in this repo —
everything downloads from Modrinth's CDN.

    packwiz modrinth add --project-id <project> --version-id <version> -y   # add/pin a mod
    packwiz update --all                                                   # bump all mods
    packwiz refresh                                                        # rebuild index.toml
    git commit -am "..." && git push

Push to `main` and two GitHub Actions run: **Pages** republishes `pack.toml`/`index.toml`, and
**player-instance zip** rebuilds the importable release above. Existing players need no action — the
bootstrap picks changes up on their next launch.
