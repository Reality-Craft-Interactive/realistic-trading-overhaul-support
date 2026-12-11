# Installation

## Requirements

- Minecraft Java Edition 26.3
- Java 25
- One loader:
  - NeoForge 26.3.0.84 or later, with the `rto-neoforge-…` JAR; or
  - Fabric Loader 0.20.1 or later, with the `rto-fabric-…` JAR, [Fabric API](https://modrinth.com/mod/fabric-api) for 26.3 and
    [Forge Config API Port](https://modrinth.com/mod/forge-config-api-port) for 26.3; or
  - Quilt Loader 0.30.2 or later, with the same Fabric JAR and the same two mods (Quilted Fabric API
    has no 26.3 build).
- Realistic Trading Overhaul on both the client and the server, with the same loader and RTO version

Optional on Fabric and Quilt: [Mod Menu](https://modrinth.com/mod/modmenu), which opens RTO's config
screen from the mod list. Without it, edit the files under `config/`. NeoForge needs no extra mod for
that.

Single player already runs an integrated server, so installing the mod in the local profile covers
both sides. A client without RTO cannot join a server that has it.

## CurseForge App

1. Create or select a Minecraft 26.3 profile for NeoForge, Fabric or Quilt.
2. If the current file is an alpha or beta, allow that release type for the profile. CurseForge hides
   pre-release files from profiles set to Release only.
3. Install Realistic Trading Overhaul from its [CurseForge project](https://www.curseforge.com/minecraft/mc-mods/realistic-trading-overhaul). The app picks the
   file for the profile's loader and, on Fabric and Quilt, installs Fabric API and Forge Config API
   Port with it.
4. Launch once and confirm the mod list shows the expected RTO version.

## Modrinth

Install Realistic Trading Overhaul from its [Modrinth project](https://modrinth.com/mod/kLwCf21s) in the Modrinth App or
another launcher that reads Modrinth, in a Minecraft 26.3 profile for NeoForge, Fabric or Quilt. Pick
the version for your loader; on Fabric and Quilt, also install Fabric API and Forge Config API Port,
which the version lists as required.

## Dedicated server

1. Install a Minecraft 26.3 server for your loader: NeoForge 26.3.0.84 or later, Fabric Loader
   0.20.1 or later, or Quilt Loader 0.30.2 or later.
2. Place the official RTO JAR for that loader in the server's `mods` directory. On Fabric and Quilt,
   add Fabric API and Forge Config API Port there too.
3. Install the same JAR, and on Fabric and Quilt the same two mods, in every connecting client's
   `mods` directory.
4. Start the server once. RTO creates `config/realistictradingoverhaul-local.toml`
   (see [Configuration](Configuration)).
5. Join with a matching client and trade with one villager before opening the server publicly.

Download RTO only from CurseForge or Modrinth, never from rehosting sites.
