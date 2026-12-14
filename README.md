[README.md](https://github.com/user-attachments/files/36333362/README.md)
# VeilGuard<div align="center">

# VeilGuard

**Protect the world information. Preserve the gameplay.**

Server-side anti-X-ray, anti-freecam, anti-ESP and automatic base protection for Paper.

![Paper](https://img.shields.io/badge/Paper-26.3-5865F2?style=flat-square) ![Java](https://img.shields.io/badge/Java-25-E76F00?style=flat-square) ![Status](https://img.shields.io/badge/Status-beta%20candidate-D29922?style=flat-square) ![License](https://img.shields.io/badge/License-GPL--3.0--only-238636?style=flat-square)

*Java Edition · Paper 26.3 build 277 · No client mods required*

[Releases](../../releases) · [Installation](#installation) · [Performance](#performance-at-a-glance) · [Documentation](#documentation) · [Report an issue](../../issues)

</div>

---

VeilGuard is the Java successor to [HorizonGuard](https://github.com/badmasti2/HorizonGuard). Instead of relying on client-side cheat detection, it filters concealed world information separately for each player. It is designed to protect more than ores: underground terrain, bases, storage, spawners and entities, while retaining normal server-side gameplay.

> **Beta candidate:** The supplied build is internally versioned `1.1.23-paper.20-preview`. It has been compiled, but its runtime validation is pending. Use on a backed-up staging server before production deployment.

## Installation

| Component | Requirement |
| --- | --- |
| Server | Paper 26.3 build 277 |
| Java | 25 |
| Plugin | VeilGuard JAR |
| Client mods | Not required |

1. Download the JAR from [Releases](../../releases) once published.
2. Stop your Paper server and back up its world and plugin data.
3. Place the JAR in `plugins/`. Remove older duplicate VeilGuard or HorizonGuard plugin JARs.
4. Start the server and check the console and `/vgadmin status`.
5. Review `plugins/VeilGuard/config.yml` and verify protection using a non-exempt player.

<details>
<summary><strong>Upgrading from HorizonGuard</strong></summary>

The supplied [migration script](Migrate-VeilGuard.ps1) copies legacy data into a separate VeilGuard directory. Stop Paper and back up your data before running it. See the [development documentation](DEVELOPMENT.md#upgrade-from-horizonguard) for migration and rollback instructions. Update old permission grants and command scripts.

</details>

## Performance at a glance

<table>
<tr><td align="center"><strong>66</strong><br>Simulated clients</td><td align="center"><strong>20.00</strong><br>Average TPS</td><td align="center"><strong>7.18 ms</strong><br>Median tick time</td><td align="center"><strong>12.51 ms</strong><br>P95 tick time</td></tr>
</table>

*Preview 19, controlled 60-second mixed-client benchmark. Not a measurement of Preview 20 or plugin-only overhead.*

![Mixed workload tick times](performance.svg)

## Documentation

*Expand a section for more information.*

<details>
<summary><strong>Features and protection</strong></summary>

| Area | Intended protection |
| --- | --- |
| Terrain | Per-player underground concealment and progressive cave reveals |
| Bases | Automatic room classification and independent visibility |
| Ores | Concealment and legitimate exposure updates |
| Storage and spawners | Concealment of supported targets and sensitive metadata |
| Entities | Filtering of supported mobs and dropped items |
| Lighting | Selective light filtering with natural-looking visible illumination |
| Effects | Filtering of supported particles, locator and block activity updates |
| Streamer privacy | Optional Magic Anti-Leak resource pack |

VeilGuard aims to keep the authoritative world unchanged. It does not apply automatic night vision and does not add dynamic handheld lighting. Classification is heuristic and the plugin cannot guarantee protection against every information leak.

</details>

<details>
<summary><strong>Performance and methodology</strong></summary>

| Metric | Preview 16 | Preview 19 |
| --- | ---: | ---: |
| Median MSPT | 6.71 | 7.18 |
| P95 MSPT | 12.22 | 12.51 |
| P99 MSPT | 15.92 | 15.57 |
| Peak resident memory | 2,505 MiB | 2,895 MiB |
| Retained heap | 1,187 MiB | 1,358 MiB |
| Allocation rate | 96.05 MiB/s | 96.52 MiB/s |

These are separate short development runs with simulated clients, not controlled measurements of incremental plugin overhead. The mixed workload uses 22 underground stationary clients, 22 elevated stationary clients and 22 moving clients. The Preview 19 comparison is documented in [CHANGELOG.md](CHANGELOG.md). Results do not establish maximum capacity or long-term stability. No Preview 20 measurements are supplied.

VeilGuard uses shared geometry, compact data structures, incremental updates and bounded processing budgets. Real performance depends on hardware, player activity, terrain and configuration.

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

The latest supplied source is a compiled beta candidate. Preview 19's GuardVerify run recorded 99 passes, 12 failures and 7 inconclusive checks; both quick performance workloads passed. Preview 20 addresses the reported issues, but fresh runtime validation is required before claiming they are resolved.

Read [CHANGELOG.md](CHANGELOG.md) for the development history and [validation instructions](DEVELOPMENT.md#before-public-beta) for the release checklist. Historical [PARITY.md](PARITY.md) checkpoints do not validate the current build.

</details>

## Building from source

Requires JDK 25 and Gradle 9.5.1.

```sh
gradle jar
```

The build downloads and verifies pinned Paper and Mojang artifacts if needed. The output is under `build/libs/`. See [portable build documentation](DEVELOPMENT.md#portable-build) for offline configuration. No server launch is required to compile.

## Development and support

Open an [issue](../../issues) with the plugin version, Paper build, configuration, relevant logs and reproduction steps. Remove private data before sharing logs. Report sensitive security issues privately where possible.

VeilGuard was developed with substantial AI-assisted programming and human-directed development, testing, benchmarking and optimization. The goal is effective visual protection with minimal disruption to normal gameplay.

## License and credits

- VeilGuard: GPL-3.0-only ([license](LICENSE)).
- Magic Anti-Leak 5.3: MagicClutch, MIT ([third-party notice](THIRD_PARTY_LICENSES.txt)). The bundled pack has modified format metadata; its assets are unchanged.
- Paper provides the server platform.

---

<div align="center">

**VeilGuard** · Server-side world information protection

[Releases](../../releases) · [Issues](../../issues) · [Changelog](CHANGELOG.md)

</div>
