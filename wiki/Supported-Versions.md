# Supported versions

Only combinations in this table are supported. Update to the newest RTO build before reporting a
problem.

<!-- supported-table:start -->
| Minecraft | Loader | Java | Latest | Recommended | Support |
| --- | --- | --- | --- | --- | --- |
| 26.3 | NeoForge 26.3.0.84 or later | 25 | 0.6.0 | 0.6.0 | Stable |
| 26.3 | Fabric Loader 0.19.5 or later, with Fabric API and Forge Config API Port | 25 | 0.6.0 | 0.6.0 | Stable |
| 26.3 | Quilt Loader 0.30.2 or later, running the Fabric JAR, with Fabric API and Forge Config API Port | 25 | 0.6.0 | 0.6.0 | Stable |
<!-- supported-table:end -->

RTO must be installed on both the client and the server, with the same loader and the same RTO
version on both; a client without it cannot join a server that has it.

RTO has one JAR per loader:

- **NeoForge:** the `rto-neoforge-…` JAR. Some other mods need a newer NeoForge build than RTO does;
  use a NeoForge 26.3 build that satisfies every mod in your pack.
- **Fabric:** the `rto-fabric-…` JAR, with [Fabric API](https://modrinth.com/mod/fabric-api) and [Forge Config API Port](https://modrinth.com/mod/forge-config-api-port) for 26.3. Both are required.
- **Quilt:** Quilt Loader 0.30.2 or later runs the Fabric JAR, with the same two mods. Quilted Fabric
  API has no 26.3 build; use Fabric API.

Forge, Bukkit, Spigot, and other Minecraft versions are not supported.
