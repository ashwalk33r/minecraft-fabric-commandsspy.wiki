# Loader Popularity For Servers

## Overview

CommandsSpy is a server-side command auditing/telemetry mod. This page
evaluates mod-loader ecosystems as candidates for the *next* loader to
support, judged on technical viability (can a command-interception hook
even be built) and server-side popularity (is anyone running it).

> **Status update.** This page was written when the mod shipped on
> Fabric and Quilt only, and its top recommendation was
> "NeoForge and Forge — largest addressable audience". **That
> recommendation has been acted on: both now ship** — and so does the
> second, Babric. The mod supports **five** loaders — Fabric, Quilt,
> Forge, NeoForge and Babric. Which Minecraft and Java versions each one
> covers is recorded in
> [Supported Versions](Supported-Versions); this page makes no version
> claims. The remaining candidates below — Ornithe/Legacy Fabric and the
> Java-agent approach — are untouched and still open questions.

> **A note on sourcing.** This page carries forward citation markers
> (`[n]`) from the research pass that produced it, resolving to the
> [Sources](#sources) list at the bottom. Two specific quantitative
> claims below — a NeoForge-vs-Forge performance benchmark table and a
> CurseForge/Modrinth download-count comparison — were spot-checked
> against their cited sources while writing this page. The benchmark
> table's cited source (a hosting-company blog post) does **not**
> actually contain those figures, and the download-count claim's cited
> source (a Reddit thread) could not be independently verified. Both
> are marked inline as **illustrative, not verified statistics** — treat
> them as "this is the shape of the claim people make," not as sourced
> data. Every other citation below was spot-checked and resolves to
> real, relevant content (e.g. the NeoForge `CommandEvent` API details
> were verified directly against the linked javadoc).

## Summary table

| Platform / Ecosystem | Primary Target Era | Architectural Paradigm | Server-Side Viability |
| --- | --- | --- | --- |
| **NeoForge** | Modern (1.20.2+) | Event Bus / Mixin Hybrid | Extremely High |
| **Minecraft Forge** | Legacy Modern (1.12.2 – 1.20.1) | Event Bus | Extremely High |
| **Babric / BTA** | Retro Revival (Beta 1.7.3) | Fabric-fork Intermediary | High (Niche Monopoly) |
| **Java Agent** | Universal (Version Agnostic) | JVM Bytecode Instrumentation | High (Enterprise Focus) |
| **Ornithe / Legacy Fabric** | Historical (Pre-1.14) | Intermediary Mappings | Moderate |
| **LiteLoader** | Transitional (1.7.10 – 1.12.2) | Interface Injection | Non-Viable (Obsolete) |
| **Risugami's ModLoader** | Ancient Beta | Base Class Modification | Non-Viable (Obsolete) |
| **Rift** | Transitional (1.13.x) | Mixin-based Lightweight | Non-Viable (Unstable) |

## NeoForge and Forge: the modern heavyweight ecosystems

The modding ecosystem split in late 2023 when NeoForge forked from the
original Forge project, modernizing the codebase and moving to current
Java standards (Java 21 for Minecraft 1.20.5+)[5]. That split created
two distinct, both highly viable, targets:

- **NeoForge (1.20.2+)** now hosts the flagship modpacks of the
  1.21+ era (e.g. *All the Mods 10*, *FTB NeoTech*)[5]. It provides a
  well-documented event bus for command interception: `CommandEvent`
  fires on the logical server after Brigadier parses a command but
  before it executes, exposes the Brigadier `ParseResults`, and
  implements `ICancellableEvent` — so a hook can log *and*, if wanted,
  cancel a command[7]. (Verified directly against the NeoForge
  javadoc.)
- **Legacy Forge (1.12.2, 1.16.5, 1.20.1)** still holds the long-lived
  "golden age" modpacks (e.g. *All the Mods 9*, *FTB Inferno*) whose
  communities have no migration incentive[5]. Porting to Forge 1.20.1
  is close to identical work to NeoForge, since the two loaders shared
  near-parity at that version before diverging[6].

A frequently-repeated performance comparison (server start time, idle
RAM, TPS, chunk-gen time, sequential vs. parallel mod loading) favoring
NeoForge over legacy Forge circulates in hosting-provider marketing
content[5]. **This page does not reproduce those specific numbers**:
the cited source does not contain a benchmark table, so the figures
could not be traced to an actual methodology. Take away only the
qualitative, independently-plausible claim — NeoForge's parallelized
mod-loading and modernized internals are generally regarded as faster
than legacy Forge — not any specific percentage.

Existing competition in this space includes CommandSpy (samo_lego) and
AdminTrollCommands' `/spy` command[9], but a background-only telemetry
logger (no admin commands, no items, minimal overhead) is still an
underserved niche given the size of the NeoForge/Forge server base.

## Babric / Better Than Adventure: the retro-modern niche

Babric is a Fabric fork built specifically for Minecraft Beta
1.7.3[12], underpinning *Better Than Adventure!* (BTA), a total-conversion
mod with an active dedicated-server toolchain (official server jars,
RCON support, custom dimension toggles)[13][14]. Because the underlying
game is Beta 1.7.3, none of the modern Spigot/Paper/Fabric admin
tooling applies — server operators are limited to raw console/log
output today[15].

Technically, this is a good fit: Babric shares Fabric's Mixin
architecture[16], and command processing pre-dates Brigadier, so
interception means a direct Mixin hook into the server's chat/command
processing path rather than a Brigadier event — a different, but not
harder, integration shape. There is currently no dedicated command
auditing tool for BTA servers[15], so a port would face zero direct
competition.

### Babric: the live path is Ornithe

Written after the port shipped, because it is what explains the build's
shape and would otherwise be re-derived by the next reader. The
assessment above — "shares Fabric's Mixin architecture, a different but
not harder integration shape" — was right about the *seams* and silent
about the *toolchain*, which is where the actual cost was.

**Babric's own toolchain is frozen.** Its loader fork's last tag is
`0.15.6-babric.2` and its last commit is 2024-02-08; its mappings froze
2023-01-25; `babric-example-mod`, the canonical starting point, was
archived 2025-11-20; and `barn`, the mappings set, is incomplete — the
server command classes this mod has to hook are unmapped in it. A port
built the way the Babric docs describe would be built against a dead
toolchain against classes it cannot name.

**The live path is Ornithe**, whose Calamus intermediary and biny
mappings do name those classes, via the Ploceus Gradle plugin. So the
mod compiles against Ornithe and then *reverse-converts* the output to
the Babric intermediary namespace, shipping a Babric artifact. `babric`
today is best understood as a launch patch over upstream Fabric Loader
`0.19.3` rather than as a separate loader implementation — `0.19.3` is
what both `meta.babric.glass-launcher.net/v2/versions/loader` and an
Ornithe install actually serve, and the e2e leg pins it precisely so a
drift back onto the frozen fork fails by name instead of passing quietly.

**Why ship the Babric artifact rather than an Ornithe one**, when the
build is Ornithe's: because that is what users install. RetroCommands
0.7.5 shows 202 downloads of its babric jar against 32 of its ornithe
jar. Build where the tools are alive; ship where the users are.

The distribution figures behind "the ecosystem exists", and the reason
this page publishes no server-count percentage for Babric, are in
[Supported Versions → Babric](Supported-Versions#demand-and-why-no-population-figure-appears-here).

## Ornithe / Legacy Fabric: technically easy, small audience

Ornithe and Legacy Fabric target historical Fabric-lineage versions —
Legacy Fabric focuses on 1.8.9/1.12.2, Ornithe spans pre-classic
through 1.14.4 via its own mapping toolchain (Feather mappings, Calamus
intermediary, the Ploceus Gradle plugin)[19]. Porting is close to
mechanical given the shared Fabric DNA, but the active community here
skews heavily client-side (rendering/optimization mods, platform
bugfixes)[21], not multiplayer server administration. Worth doing only
if the goal is exhaustive historical-version coverage, not user
adoption.

## Java Agent: a loader-independent alternative

A Java Agent isn't a mod loader at all — it's a `.jar` attached to the
JVM at startup via `-javaagent`, using `java.lang.instrument` to rewrite
bytecode as classes load, independent of any specific loader or game
version[22]. This is how server operators patched Log4Shell
(CVE-2021-44228) across mixed Vanilla/Forge/Spigot/Fabric fleets in
2021, without per-loader patches[23][24], and it's the mechanism behind
generic observability tools like the OpenTelemetry Java Agent, which
enterprise server networks attach for JVM/GC/network metrics[25].

| Feature | Traditional Mod Loader (e.g. NeoForge) | Java Agent |
| --- | --- | --- |
| Version compatibility | Bound to specific game updates | Compatible across JVM instances generally |
| Deployment | `mods/` directory | JVM startup flag (`-javaagent:spy.jar`) |
| Loader dependency | Needs maintenance for API changes | Framework-agnostic (Vanilla, Spigot, Forge, ...) |
| Development complexity | Low–Moderate (uses provided APIs) | High (raw bytecode manipulation, no stable API) |

The tradeoff is real: without a loader's API to lean on, the agent has
to either target Java's own I/O/network classes generically (higher
risk of false positives/negatives) or maintain its own obfuscation-map
handling across versions. High payoff (one artifact audits every
loader) for high effort — an R&D-track option, not a quick port.

## Not worth porting to

- **LiteLoader** (1.7.10–1.12.2, interface injection) — had a real
  server-side story once, but active deployment today is negligible;
  fully superseded by Fabric/NeoForge[27].
- **Rift** (1.13.x, Mixin-based transitional loader) — 1.13 itself is
  widely regarded as one of the least stable versions for server
  performance; near-zero active server population[21].
- **Risugami's ModLoader / NilLoader** (Alpha/Beta-era, base-class
  patching) — no event bus, no Mixin support, no active multiplayer
  community to serve[21].

## Distribution notes

CurseForge remains the dominant distribution channel for Forge/NeoForge
traffic specifically, even as Modrinth has gained developer favor
elsewhere (better payout structure, GitHub-adjacent workflow)[11][32].
A specific side-by-side download-count comparison between the two
platforms is sometimes cited (a particular mod seeing low six figures
on Modrinth against several million on CurseForge)[11] — **that exact
comparison could not be independently verified** (the source is a
Reddit discussion thread, not a platform-reported statistic) and should
be read as illustrative of the general gap, not a hard number. The
practical takeaway that *is* solid: any Forge/NeoForge port should
cross-publish to CurseForge, not rely on Modrinth alone, to reach that
audience; Babric/Ornithe communities lean Modrinth/GitHub instead.

## Recommended priority order

1. ~~**NeoForge and Forge**~~ — **done.** Largest addressable server base,
   well-documented `CommandEvent` hook, existing but thin competition. Both
   shipped: Forge across four jars, NeoForge in a single band jar. Versions:
   [Supported Versions](Supported-Versions).
2. ~~**Babric / BTA**~~ — **done.** Zero existing command-auditing
   competition and a Mixin-based port that was straightforward in shape
   but not in toolchain: one jar, one Minecraft version (`b1.7.3`), one
   JVM, and the only platform where the mod hooks something other than a
   Brigadier dispatcher. Versions and the five things the row does not
   cover: [Supported Versions](Supported-Versions#babric). Why it builds
   against Ornithe: [below](#babric-the-live-path-is-ornithe).
3. **Java Agent** — highest effort, but the only option that sidesteps
   loader fragmentation entirely; treat as an R&D track, not a quick win.
4. **Ornithe / Legacy Fabric** — low priority; do only for completeness,
   not adoption.
5. **Skip**: LiteLoader, Rift, Risugami's ModLoader, NilLoader — no
   active server population to serve.

## Sources

1. [1.0.0 - CommandsSpy - Modrinth](https://modrinth.com/mod/commandsspy/version/1.0.0)
2. [CommandsSpy - Minecraft Mod - Modrinth](https://modrinth.com/mod/commandsspy)
3. [CommandSpy - Minecraft Mods - CurseForge](https://www.curseforge.com/minecraft/mc-mods/commandspy)
5. [Forge vs NeoForge in 2026: Which One Should You Actually Use? - Space-Node](https://space-node.net/blog/forge-vs-neoforge-modloader-comparison-2026) — note: does not contain the benchmark figures sometimes attributed to it; treat performance claims as illustrative only.
6. [Modern Mod Loader: NeoForge for Minecraft - GPORTAL](https://www.g-portal.com/wiki/en/minecraft-neoforge/)
7. [CommandEvent (NeoForge 1.20.6-20.6.119) javadoc](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.20.6-neoforge/net/neoforged/neoforge/event/CommandEvent.html)
9. [AdminTroll Commands - CurseForge](https://www.curseforge.com/minecraft/mc-mods/admintrollcommands)
11. ["Is it true that Modrinth is used over CurseForge nowadays?" - r/feedthebeast](https://www.reddit.com/r/feedthebeast/comments/1jnj5d0/is_it_true_that_modrinth_is_used_over_curseforge_nowadays/) — note: specific download-count comparison here could not be independently verified.
12. [Babric - toolchain home](https://babric.github.io/)
13. [Better than Adventure! Wiki - Miraheze](https://bta.miraheze.org/wiki/Main_Page)
14. [Setting up a server - BTA Wiki](https://bta.miraheze.org/wiki/Setting_up_a_server)
15. [RetroSkinLoader - Modrinth](https://modrinth.com/mod/retroskinloader)
16. [Modding - BTA Wiki](https://bta.miraheze.org/wiki/Modding)
19. [OrnitheMC](https://ornithemc.net/)
21. [Ornithe/Legacy Fabric release notes - r/legacyfabricmc](https://www.reddit.com/r/legacyfabricmc/comments/1s9fk0u/ornithe_release_mc115104_fix_for_113x_114_to_1143/)
22. [Java Agent - OpenTelemetry docs](https://opentelemetry.io/docs/zero-code/java/agent/)
23. [What is Apache Log4J Vulnerability and How to Prevent It? - Medium](https://medium.com/purplebox/log4j-2564454c5c0e)
24. [Minecraft: Java Edition Security Vulnerability (CVE-2021-44228) - Nodecraft](https://nodecraft.com/blog/service-updates/minecraft-java-edition-security-vulnerability)
25. [Monitoring Minecraft with OpenTelemetry - Dash0](https://www.dash0.com/blog/monitoring-minecraft-with-opentelemetry)
27. [litematica README (Ornithe 1.12.2 branch)](https://github.com/maruohon/litematica/blob/ornithe/1.12.2/README.md)
32. ["Modrinth pays over 100x more than CurseForge??" - r/feedthebeast](https://www.reddit.com/r/feedthebeast/comments/1knw0hh/modrinth_pays_over_100x_more_than_curseforge/)

*Numbering follows the original research pass and is not contiguous —
sources cited in that pass but not referenced in the trimmed text above
were dropped.*
