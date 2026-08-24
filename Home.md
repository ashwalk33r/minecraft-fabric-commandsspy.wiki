Welcome to the minecraft-fabric-commandsspy wiki.

CommandsSpy ships on six loaders — Fabric, Quilt, Forge, NeoForge, Babric and
BTA — from eleven jars over one shared implementation.

**Which Minecraft, loader and Java versions are supported is recorded in one
place: [Supported Versions](Supported-Versions).** That page is normative. No
other page here restates it; where a version question comes up elsewhere in this
wiki it links there.

Two things that page will tell you and a contiguous version range will not. A
pull request boots each band's **sample**; a manual `workflow_dispatch` run
boots the **whole declared range** — every Mojang release the jar's metadata
accepts, which is also every version the project advertises on Modrinth — bar a
short list of written exclusions. 15 (loader, version) pairs sit inside a
declared range and are booted by no CI event at all, each excluded on purpose,
with a reason the `contracts` job re-checks. And the guarantee attaches to the
(Minecraft version, Java version) **pair**, not the Minecraft version — 125
pairs are re-proven on every pull request, 115 only by a manual run.

Two of those six loaders are not like the others, and they are both Beta 1.7.3
era — which does not make them the same platform. Babric covers exactly one
Minecraft version, Beta 1.7.3, and is the only platform where the mod hooks
something other than a Brigadier dispatcher — the game predates Brigadier, RCON,
player UUIDs and Mojang publishing a server jar for it at all. BTA is a *fork of
that game*: seven declared releases on their own version line, unobfuscated
classes, a `fabric-loader` fork bundled per release, and a Brigadier dispatcher
after all, so neither jar loads on the other's server. What the two rows do and
do not prove is spelled out at
[Supported Versions → Babric](Supported-Versions#babric) and
[Supported Versions → BTA](Supported-Versions#bta).

## Pages

- **[Supported Versions](Supported-Versions)** — the measured (Minecraft, loader, Java) matrix, tiered by how often each pair is re-proven, with the command or CI job behind every row
- [Loader Coverage Gaps](Loader-Coverage-Gaps) — why the boundaries sit where they do, and why NeoForge takes one jar where Forge takes four
- [Version Boundaries and Root Causes](Version-Boundaries-And-Root-Causes) — the engineering record under that: the boot campaigns that established each jar's range, and the root cause of every boundary
- [Fabric Version Predicates](Fabric-Version-Predicates) — `fabric.mod.json` and `quilt.mod.json` version-range syntax, and why inline `||` fails
- [Loader Adding Playbook](Loader-Adding-Playbook) — the repeatable process for adding the next loader
- [Loader Popularity For Servers](Loader-Popularity-For-Servers) — which ecosystems are worth targeting
