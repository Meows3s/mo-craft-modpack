# mo-craft-modpack

A [packwiz](https://packwiz.infra.link/) modpack for the **mo-craft** Minecraft server.

- Minecraft **1.21.1** / **NeoForge 21.1.268**
- Mod list is derived from the server's `mods/` folder
- Mods are referenced from Modrinth and download from Modrinth's CDN — **no mod jars are stored in this repo**

## Consuming the pack (players)

Prism Launcher imports a preconfigured instance **once**; from then on every launch
auto-syncs through `packwiz-installer-bootstrap`, which reads:

    https://meows3s.github.io/mo-craft-modpack/pack.toml

## Maintaining the pack

    packwiz modrinth add --project-id <project> --version-id <version> -y   # add/pin a mod
    packwiz update --all                                                   # bump all mods
    packwiz refresh                                                        # rebuild index.toml
    git commit -am "..." && git push

`pack.toml` holds pack metadata + loader versions; `index.toml` is the generated file index;
`mods/*.pw.toml` are per-mod metadata (pinned version + hash + source).
