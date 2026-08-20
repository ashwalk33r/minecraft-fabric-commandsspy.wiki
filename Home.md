Welcome to the minecraft-fabric-commandsspy wiki!

## Supported loaders

CommandsSpy ships on four loaders. Nine jars, one shared implementation:

| Loader | Minecraft | Jars |
|---|---|---|
| Fabric | 1.14 – 1.21.x, 26.1 – 26.2 (not 1.19.0) | 4 era jars |
| Quilt | identical to Fabric | the same 4 jars |
| Forge | 1.14 – 26.2 (not 1.17.0, not 1.20.5) | 4 jars |
| NeoForge | 1.20.2 – 26.2 | 1 band jar |

Per-version detail, the reasons behind each boundary, and the measured boot
tables live in
[docs/version-matrix.md](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/blob/main/docs/version-matrix.md);
[Loader Coverage Gaps](Loader-Coverage-Gaps) summarizes what is missing and why.

## Pages

- [Loader Coverage Gaps](Loader-Coverage-Gaps) — what each loader covers, the remaining gaps, and why NeoForge needs one jar where Forge needs four
- [Fabric Version Predicates](Fabric-Version-Predicates) — `fabric.mod.json` version-range syntax, and why inline `||` fails
- [Loader Adding Playbook](Loader-Adding-Playbook) — the repeatable process for adding the next loader
- [Loader Popularity For Servers](Loader-Popularity-For-Servers) — which ecosystems are worth targeting
