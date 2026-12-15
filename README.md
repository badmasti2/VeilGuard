[README (1).md](https://github.com/user-attachments/files/36368975/README.1.md)

<div align="center">

# VeilGuard

**Protect world information. Preserve gameplay.**

Server-side anti-X-ray, anti-freecam, anti-ESP and automatic base protection for Paper.

![Paper](https://img.shields.io/badge/Paper-26.3-5865F2?style=flat-square) ![Java](https://img.shields.io/badge/Java-25-E76F00?style=flat-square) ![Status](https://img.shields.io/badge/Status-Public%20beta-D29922?style=flat-square) ![License](https://img.shields.io/badge/License-GPL--3.0--only-238636?style=flat-square)

*Java Edition · Paper 26.3 build 277 · No client mods required*

[Releases](../../releases) · [Installation](#installation) · [Performance](#performance-at-a-glance) · [Documentation](#documentation) · [Report an issue](../../issues)

</div>

---

VeilGuard is the Java successor to [HorizonGuard](https://github.com/badmasti2/HorizonGuard), designed to combat X-ray, freecam, ESP, base finding and unauthorized world information gathering while keeping legitimate gameplay as close to vanilla Minecraft as possible.

Rather than detecting cheats on the client, VeilGuard manages the world information each player receives. Protection extends beyond ores to underground terrain, caves, bases, storage, spawners and entities.

> **Release status:** VeilGuard 26.3 (internal version `26.3-beta.9`) completed 122 automated checks with zero failures on December 15, 2026. Seven areas still require manual validation. Test on a backed-up staging server before production deployment.

## Installation

| Component | Requirement |
| --- | --- |
| Server | Paper 26.3 build 277 |
| Java | 25 |
| Plugin | VeilGuard JAR |
| Client mods | Not required |

1. Download a compatible JAR from [Releases](../../releases).
2. Stop your Paper server and back up its world and plugin data.
3. Place the JAR in `plugins/`. Remove older duplicate VeilGuard or HorizonGuard JARs.
4. Start the server and check the console and `/vgadmin status`.
5. Review `plugins/VeilGuard/config.yml` and verify protection using a non-exempt player.

<details>
<summary><strong>Upgrading from HorizonGuard</strong></summary>

The [migration script](Migrate-VeilGuard.ps1) copies legacy data into a separate VeilGuard directory. Stop Paper and back up your data before running it. See the [development documentation](DEVELOPMENT.md#upgrade-from-horizonguard) for migration and rollback instructions. Update old permission grants and command scripts.

</details>

## Performance at a glance

<table>
<tr><td align="center"><strong>66</strong><br>Simulated clients</td><td align="center"><strong>20.00</strong><br>Average TPS</td><td align="center"><strong>7.69 ms</strong><br>Median tick time</td><td align="center"><strong>13.17 ms</strong><br>P95 tick time</td></tr>
<tr><td align="center"><strong>50</strong><br>Underground clients</td><td align="center"><strong>19.98</strong><br>Average TPS</td><td align="center"><strong>2.04 ms</strong><br>Median tick time</td><td align="center"><strong>3.46 ms</strong><br>P95 tick time</td></tr>
</table>

*VeilGuard 26.3, controlled 60-second simulated-client benchmarks, December 15, 2026. Measurements represent total server performance, not plugin-only overhead.*

**122 automated checks passed · 0 failures · 0 inconclusive · 7 manual checks required**

## Documentation

*Expand a section for more information.*

<details>
<summary><strong>Features and protection</strong></summary>

### Advanced world concealment

- Per-player underground concealment across the Overworld, Nether and End.
- Progressive restoration of hidden caves and terrain during legitimate exploration.
- Automatic protection of natural caves, player-built bases, hidden rooms and underground farms.
- Support for large, multi-chunk structures and independent player visibility.
- Visibility handling for water, glass and partial blocks.
- Underground concealment without requiring evidence of player construction.

### Ore and storage protection

- Conceals ores until they become legitimately accessible.
- Protects supported chests, barrels, spawners and other storage blocks.
- Updates visibility as players mine, build and explore.
- Filters sensitive block entity information.

### Entity and effect protection

- Conceals supported mobs and dropped items inside protected areas.
- Restores entity visibility during legitimate exploration.
- Filters supported particles, locator and block activity updates.

### Natural lighting and seamless restoration

- Designed to preserve natural-looking illumination and minimize visible terrain pop-in.
- Filters lighting information associated with concealed areas.
- Handles changing light levels and dynamic block updates.
- Does not require forced night vision or add dynamic handheld lighting.

VeilGuard aims to keep the authoritative world unchanged. Classification is heuristic, and visual transitions and concealment limitations can still occur.

</details>

<details>
<summary><strong>Performance and methodology</strong></summary>

VeilGuard uses shared geometry, compact data structures, cached visibility masks, incremental processing and bounded processing budgets to reduce unnecessary processing and memory pressure.

### Latest benchmark results

| Metric | 50 underground clients | 66 mixed clients |
| --- | ---: | ---: |
| TPS | 19.98 | 20.00 |
| Median MSPT | 2.04 ms | 7.69 ms |
| P95 MSPT | 3.46 ms | 13.17 ms |
| P99 MSPT | 4.18 ms | 17.48 ms |
| Mean MSPT | 2.21 ms | 8.02 ms |
| Average CPU usage | 0.204 cores | 1.206 cores |
| Peak resident memory | 2,164 MiB | 2,665 MiB |
| Retained heap | 897.5 MiB | 1,290.7 MiB |
| Allocation rate | 11.35 MiB/s | 95.71 MiB/s |

### Mixed workload development comparison

| Metric | 26.3-beta.5 | 26.3-beta.9 |
| --- | ---: | ---: |
| Median MSPT | 7.43 | 7.69 |
| P95 MSPT | 12.81 | 13.17 |
| P99 MSPT | 15.64 | 17.48 |
| Average CPU usage (cores) | 1.215 | 1.206 |
| Peak resident memory (MiB) | 2,826 | 2,665 |
| Retained heap (MiB) | 1,344.4 | 1,290.7 |
| Allocation rate (MiB/s) | 95.04 | 95.71 |

Compared with beta.5, the latest mixed run used approximately 5.7% less peak resident memory and 4.0% less retained heap, while tick times increased. Both runs maintained approximately 20 TPS.

### Performance staying stable or rising by only a little is the best i can do every version improves on the hiding fetures while optimizing other stuff + it was already pretty well optimized in beta 5

These are short development runs with simulated clients, not controlled measurements of incremental plugin overhead. The mixed workload combines stationary underground, elevated and moving clients. Results do not establish maximum capacity or long-term stability. Real performance depends on hardware, terrain, player activity and configuration.

</details>

<details>
<summary><strong>Commands and permissions</strong></summary>

### Players

| Command | Purpose |
| --- | --- |
| `/antileak` | Toggle the bundled resource pack |
| `/antileak on` | Enable the pack |
| `/antileak off` | Remove the pack |
| `/antileak status` | Show client-reported pack status |
| `/vgpack on` / `/vgpack off` | Offer or remove the separately configured server pack |

Permissions: `veilguard.antileak` and `veilguard.pack` (everyone by default).

### Administrators

| Command | Purpose |
| --- | --- |
| `/vgadmin status` | Protection status |
| `/vgadmin help` | Available admin commands |
| `/vgadmin inspect <player>` | Viewer diagnostics |
| `/vgadmin refresh <player>` | Queue a viewer refresh |
| `/vgadmin reload` | Validate and reload configuration |
| `/vgadmin exemptions` | List exemptions |
| `/vgadmin chunk` | Local chunk diagnostics |
| `/vgbase status` / `here` / `rescan` | Base diagnostics and rescan |
| `/vgexempt <player>` | Temporarily exempt a player |
| `/vgunexempt <player>` | Restore protection |
| `/vg status` | Plugin status |

Administrative permission: `veilguard.admin` (operators by default). Exemptions expire on shutdown.

</details>

<details>
<summary><strong>Streamer protection</strong></summary>

The optional bundled [Magic Anti-Leak 5.3](https://modrinth.com/resourcepack/anti-leak-texturepack/version/DUxyp330) by MagicClutch reduces visual location clues in screenshots, streams and recordings. Enable it with `/antileak on`. It starts disabled each session and may require client acceptance.

The pack changes appearances, not actual world blocks. It can affect the visibility of ordinary gameplay objects. Remote downloads need a reachable pack URL; see [setup details](DEVELOPMENT.md#built-in-magic-anti-leak). It does not replace server-side concealment or guarantee location anonymity.

</details>

<details>
<summary><strong>Configuration, compatibility and limitations</strong></summary>

The [default configuration](src/main/resources/config.yml) documents available settings. See [DEVELOPMENT.md](DEVELOPMENT.md) for configuration, migration and operational details.

- Targeted at Paper 26.3 build 277. Other builds, proxies, Folia and packet-modifying plugins require separate compatibility testing.
- Room classification and visual concealment have limitations; legitimate lighting transitions can occur.
- Supported positional sounds can disclose location information when enabled.
- Filtering failure or failed plugin enablement must be addressed before allowing normal player access.
- Information already delivered to clients cannot be recalled.

</details>

<details>
<summary><strong>Testing and release status</strong></summary>

The December 15, 2026 GuardVerify report tested `VeilGuard-26.3.jar` (internal version `26.3-beta.9`).

| Validation result | Count |
| --- | ---: |
| Passed | 122 |
| Failed | 0 |
| Inconclusive | 0 |
| Skipped | 0 |
| Manual validation required | 7 |

Both quick performance workloads completed. Manual validation remains necessary for rendered lighting and terrain transitions, actual dungeon spawning, perceived sound, long-term resource reclamation, unscripted gameplay, cache provenance and optional configuration paths.

Read [CHANGELOG.md](CHANGELOG.md) for development history and [validation instructions](DEVELOPMENT.md#before-public-beta) for the release checklist. Historical [PARITY.md](PARITY.md) checkpoints do not independently validate the current build.

</details>

## Building from source

Requires JDK 25 and Gradle 9.5.1.

```sh
gradle jar
```

The build downloads and verifies pinned Paper and Mojang artifacts if needed. The output is under `build/libs/`. See [portable build documentation](DEVELOPMENT.md#portable-build) for offline configuration. No server launch is required to compile.

## Development and support

Open an [issue](../../issues) with the plugin version, Paper build, configuration, relevant logs and reproduction steps. Remove private data before sharing logs. Report sensitive security issues privately where possible.

### A note from the developer

VeilGuard is developed with substantial AI-assisted programming. I have personally invested considerable time into directing development, testing, benchmarking, identifying bugs and refining gameplay. My goal is to provide effective, performance-efficient server-side visibility protection without unnecessarily disrupting normal gameplay.

## License and credits

- VeilGuard: GPL-3.0-only ([license](LICENSE)).
- Magic Anti-Leak 5.3: MagicClutch, MIT ([third-party notice](THIRD_PARTY_LICENSES.txt)). The bundled pack has modified format metadata; its assets are unchanged.
- Paper provides the server platform.

---

<div align="center">

**VeilGuard** · Server-side world information protection

[Releases](../../releases) · [Issues](../../issues) · [Changelog](CHANGELOG.md)

</div>
