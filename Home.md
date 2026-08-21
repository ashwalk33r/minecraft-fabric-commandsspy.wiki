Welcome to the minecraft-fabric-commandsspy wiki.

CommandsSpy ships on four loaders — Fabric, Quilt, Forge and NeoForge — from
nine jars over one shared implementation.

**Which Minecraft, loader and Java versions are supported is recorded in one
place: [Supported Versions](Supported-Versions).** That page is normative. No
other page here, and no line in the README, restates it; where a version
question comes up elsewhere in this wiki it links there.

## Pages

- **[Supported Versions](Supported-Versions)** — the measured (Minecraft, loader, Java) matrix, tiered by how often each pair is re-proven, with the command or CI job behind every row
- [Loader Coverage Gaps](Loader-Coverage-Gaps) — why the boundaries sit where they do, and why NeoForge takes one jar where Forge takes four
- [Fabric Version Predicates](Fabric-Version-Predicates) — `fabric.mod.json` and `quilt.mod.json` version-range syntax, and why inline `||` fails
- [Loader Adding Playbook](Loader-Adding-Playbook) — the repeatable process for adding the next loader
- [Loader Popularity For Servers](Loader-Popularity-For-Servers) — which ecosystems are worth targeting
