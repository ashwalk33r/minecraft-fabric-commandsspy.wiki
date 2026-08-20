CommandsSpy ships on four loaders — **Fabric, Quilt, Forge and NeoForge** — and its Fabric build is the coverage baseline every other loader is measured against: four era-specific jars cover Minecraft 1.14 through 1.21.x plus 26.1–26.2, with a single hole at 1.19.0. That hole is Minecraft's fault, not the loader's — 1.19.1 changed the shape of `CommandManager.execute` (wrapping the `ServerCommandSource` argument in `ParseResults`), so the mc1192 jar's mixin cannot apply on 1.19.0 (e2e-proven `InvalidInjectionException`), and the older mc114 jar's Java 8 hook was never built for the 1.19 runtime. Everything else in the baseline range boots and passes the full e2e assertion set.

## Where each loader stands today

| Loader | Jars | Minecraft covered | Gaps |
|---|---|---|---|
| Fabric | 4 (mc114, mc1192, mc121, mc26) | 1.14 – 1.21.x, 26.1 – 26.2 | 1.19.0 |
| Quilt | the same 4 jars | identical to Fabric | 1.19.0 |
| Forge | 4 (mc116, legacy, modern, eventbus7) | 1.14 – 26.2 | 1.17.0, 1.20.5 |
| NeoForge | **1 band jar** | 1.20.2 – 26.2 | none within NeoForge's own range |

Fabric and Quilt share one set of jars — Quilt Loader reads `fabric.mod.json` natively, and the bundled `quilt.mod.json` exists so the platform badge is an accurate claim rather than a compat assumption. Both loaders are booted in CI with an identical assertion set, so "supported on Quilt" means measured, not inferred.

## The remaining gaps

| Loader | Version(s) | Why unsupported | Chance to support |
|---|---|---|---|
| Fabric / Quilt | 1.19.0 | `CommandManager.execute` takes `(ServerCommandSource, String)` on 1.19.0 and `(ParseResults, String)` from 1.19.1 on. The mc1192 mixin cannot apply there (e2e-proven `InvalidInjectionException`), and the mc114 jar's Java 8 hook was never built for the 1.19 runtime. | Possible — it would take a fifth single-version source set for one point release nobody runs. Not planned. |
| Forge | 1.17.0 | Forge publishes no build for 1.17.0 at all; its 1.17-era line starts at 1.17.1. | None — there is nothing to run the mod on, and Forge will not publish new builds for a past version. |
| Forge | 1.20.5 | Forge publishes no build for 1.20.5 at all. This is the one-version gap between the legacy jar's 1.20.4 ceiling and the modern jar's 1.20.6 floor. | None — same reason as 1.17.0. |
| NeoForge | 1.14 – 1.20.1 | NeoForge does not exist for these versions: `net.neoforged:neoforge` starts at `20.2.12-beta` (Minecraft 1.20.2). 1.20.1 is MinecraftForge 47.1.x, a third and distinct loader contract — covered by the Forge legacy jar, not by this one. | None — a permanent floor by construction. |
| NeoForge | 26.3 and later | Not a defect, just the declared ceiling: the jar's metadata says `minecraft versionRange = "[1.20.2,26.3)"`. Nothing in the bytecode stops it. | Certain, when 26.3 exists and is measured — it is a one-line range bump, not a new jar. |

### Resolved, kept here for the record

| Loader | Version(s) | What happened |
|---|---|---|
| Forge | 1.16.4 | Forge 35.x ships a pre-2022 ModLauncher that links against the internal `sun.security.util.ManifestEntryVerifier` constructor that JDK 8u321+ removed, so on an unpatched install every current JDK 8 crashes in `SecureJarHandler.createCodeSource` before any mod code runs ([modlauncher#91](https://github.com/McModLauncher/modlauncher/issues/91)); Forge fixed it only on the frozen-elsewhere 1.16.5 branch (36.2.26+). The e2e harness works around this at install time by replacing the server's ModLauncher 8.0.x jar with the fixed ModLauncher 8.1.3 (sha256-pinned download), after which 1.16.4 boots on current JDK 8 (Temurin 1.8.0_492, "ModLauncher 8.1.3 starting") and passes the full e2e assertion set. It runs in CI as part of the mc116 Java 8 matrix leg. |
| NeoForge | 1.20.2 – 26.2 | **This page previously claimed NeoForge needed one jar per Minecraft version, and that only 1.21.1 and 26.2 had shipped. That was wrong, and it has been measured wrong.** One band jar, `commandsspy-<ver>+mc1.20.2-26.2-neoforge.jar`, covers every Minecraft version NeoForge has ever published for. Tracked in [#33](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/33), delivered in [#36](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/36). See below for why. |

### Not a coverage gap: the Quilt banner below 1.18

On Quilt Loader, the mod's entrypoint is never invoked on dedicated servers below Minecraft 1.18 — silently, no crash, no exception. This costs the startup banner and nothing else: mixins are applied by SpongePowered Mixin independently of the loader's entrypoint invocation, so console, RCON and player command logging are all asserted and all pass on 1.14.4, 1.16.5 and 1.17.1. The defect is upstream in quilt-loader's mod-loading pipeline, is not fixable by choosing a different loader version, and no upstream issue reports it. CI asserts the banner **expected-absent** below 1.18 on Quilt, so the day upstream fixes it, CI fails and tells us to update this page.

## Why NeoForge takes one jar and Forge takes four

The old version of this page attributed NeoForge's narrow coverage to missing mapping stability. The opposite is true, and it was verified twice over independently: `javap` over 13 published `neoforge-<v>-universal.jar` artifacts from `20.2.93` to `26.2.0.64`, and reading the NeoForge / FancyModLoader / EventBus sources across their branches.

- **There is no SRG era for NeoForge at all.** It has shipped Mojang official names since `20.2`, its first release. The mapping wall that forces the Forge jars apart has no analogue here.
- **`net.neoforged.neoforge.event.CommandEvent` is identical on every line**, fired from `Commands.performCommand` — the same instruction the Fabric mc26 mixin injects at, so coverage is identical.
- **`NeoForge.EVENT_BUS` is `public static final IEventBus` on every line.** NeoForge never adopted Forge's per-event `CommandEvent.BUS` — the exact seam that forced the Forge eventbus7 jar into existence.
- **Every Minecraft symbol the mod touches is unchanged 1.20.2 → 26.2**, including through the 26.x rename wave.

So the mapping picture is the reverse of what this page used to say:

| Loader | What moves across versions | Jars needed |
|---|---|---|
| Fabric / Quilt | the *toolchain* axis — intermediary mappings, mixin compat levels, bytecode floors | 4 |
| Forge | the *mapping* axis (SRG ids, then official names) and the *EventBus* axis | 4 |
| NeoForge | neither | 1 |

The only thing that could have split the NeoForge jar is metadata this repo writes itself. FML's mod-metadata contract changed twice — the filename (`META-INF/mods.toml` for FML 1.x/2.x, `META-INF/neoforge.mods.toml` for FML 3.x+) and the dependency key (`mandatory = true` for FML 1.x/2.x, `type = "required"` for FML 4.x+). The jar ships **both files**, templated from the same values. Each FML major reads only the filename it knows and never looks at the other, so the incompatible dependency keys never meet. That is the whole trick.

It is measured, not argued: the one jar boots real NeoForge dedicated servers on 1.20.2 (FML 1.0.16), 1.20.4 (2.0.17), 1.20.6 (3.0.45), 1.21.1 (4.0.43), 1.21.11 (10.0.36) and 26.2 (11.0.16) — six FML majors, from a loader that demands `mandatory` to one that demands `type` — passing the full assertion set on every row.

## Where the evidence lives

All measurements behind this page — per-version boot tables, crash signatures, `javap` evidence, the 21-row NeoForge version → loader-build → Java-floor routing table — live in [docs/version-matrix.md](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/blob/main/docs/version-matrix.md) in the repository. Note that CI *samples* each declared range rather than enumerating it, so a version being in-range and absent from a boot table means untested, not broken; `make e2e VERSIONS=...` runs any of them by hand.
