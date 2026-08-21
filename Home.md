Welcome to the minecraft-fabric-commandsspy wiki.

CommandsSpy ships on four loaders — Fabric, Quilt, Forge and NeoForge — from
nine jars over one shared implementation.

**Which Minecraft, loader and Java versions are supported is recorded in one
place: [Supported Versions](Supported-Versions).** That page is normative. No
other page here restates it; where a version question comes up elsewhere in this
wiki it links there.

Two things that page will tell you and a contiguous version range will not. CI
**samples** each declared range rather than enumerating it: a pull request boots
each band's sample, a manual `workflow_dispatch` run boots the whole declared
range bar a short list of written exclusions, and 17 (loader, version) pairs sit
inside a declared range and are booted by no CI event at all — each of them
excluded on purpose, with a reason the `contracts` job re-checks. And the
guarantee attaches to the (Minecraft version, Java version) **pair**, not the
Minecraft version — 121 pairs are re-proven on every pull request, 94 only by a
manual run.

## Pages

- **[Supported Versions](Supported-Versions)** — the measured (Minecraft, loader, Java) matrix, tiered by how often each pair is re-proven, with the command or CI job behind every row
- [Loader Coverage Gaps](Loader-Coverage-Gaps) — why the boundaries sit where they do, and why NeoForge takes one jar where Forge takes four
- [Version Boundaries and Root Causes](Version-Boundaries-And-Root-Causes) — the engineering record under that: the boot campaigns that established each jar's range, and the root cause of every boundary
- [Fabric Version Predicates](Fabric-Version-Predicates) — `fabric.mod.json` and `quilt.mod.json` version-range syntax, and why inline `||` fails
- [Loader Adding Playbook](Loader-Adding-Playbook) — the repeatable process for adding the next loader
- [Loader Popularity For Servers](Loader-Popularity-For-Servers) — which ecosystems are worth targeting
