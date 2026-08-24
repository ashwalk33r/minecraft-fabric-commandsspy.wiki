# Loader coverage gaps

Why the version boundaries sit where they do, and why one loader needs four
jars where another needs one.

**This page states no coverage.** Which Minecraft, loader and Java versions are
supported, and how strongly, is recorded once in
[Supported Versions](Supported-Versions). This page explains the shape that
page reports.

## Two different things get called a gap

Read this before the table. "Not supported" splits in two, and only the first
kind is a boundary this page explains:

| | Meaning | Where it is recorded |
|---|---|---|
| **No jar reaches it** | No declared `minecraft_range_*` covers the version. It is outside the product. | The table below |
| **Declared but never booted** | A jar declares the version, and no CI leg has ever run it. It is inside the product and unproven. | [Supported Versions → Tier 3](Supported-Versions#tier-3--declared-but-never-booted) |

The second kind is larger than the first, though far less so than it was.
**15 (loader, version) pairs sit inside a declared range and are booted by no CI
event** — 0 Fabric, 4 Quilt, 3 Forge, 8 NeoForge, **0 Babric, 0 BTA** — against
the seven boundary rows in the table below. That was 68 before the deep sweep
landed
([#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59)),
which cut it to 17, and
[#84](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/84) took
it to 15 by measuring against the versions the project *publishes* rather than
the ones it names: `workflow_dispatch` now boots each band's whole declared range
bar its written exclusions, and 11 of the 15 survivors *are* those exclusions.
The other four, Quilt `1.14`-`1.14.3`, are the exception that proves the rule's
shape: they are a *loader* gap inside a band both loaders otherwise boot, which a
per-band exclusion cannot express, so they are a fabric-only grid row instead.
An earlier revision of this page said 17 and split it 2/3/4/8; the per-loader
figures come from
[Supported Versions → Tier 3](Supported-Versions#tier-3--declared-but-never-booted),
which is where they are derived. Adding BTA moved none of them: all seven of its
declared releases are booted.

An earlier revision of this page listed NeoForge's gaps as "none within
NeoForge's own range". Read as a boundary statement that was true; read as a
coverage statement, which is how a NeoForge user will read it, it was wrong. The
table below therefore states boundaries only, and defers every coverage question
to the reference page.

CI *samples* each declared range rather than enumerating it, so a version being
in-range and absent from a boot table means untested, not broken.

### The sampling rule

Where the sample stops is no longer prose. Each band in `tools/gen_matrix.go`
carries a coverage table with four fields — the `declared` range on the release
axis this repository names, the `sampled` list every pull request boots, the
`deep` list `workflow_dispatch` boots, and a written reason for every declared
version booted by neither — and three checks hold it in place, all offline, all
in the `contracts` job:

- `deep + excluded == declared`, exactly, per band. A version cannot leave the
  grid by being deleted from a list; it can only leave by acquiring a reason
  someone had to type.
- The emitted grid must boot exactly `sampled` on `pull_request` and exactly
  `deep` on `workflow_dispatch`, so the table cannot describe a grid the
  generator does not produce.
- Every exclusion whose reason is a claim this repository can check gets
  re-probed: `scripts/test-jar-routing.sh` reads the table back with
  `go run . gen-matrix --coverage` and checks that each excluded NeoForge line
  still resolves to a `*-beta` build, and that each excluded Forge version is
  still unbootable. The day NeoForge promotes one, `contracts` fails rather
  than the exclusion quietly outliving its reason.

Three situations end up in `excluded`, and the reason says which: the loader
**refuses** the version, or this harness **gates** it (both re-probeable); the
loader project **never published a build**, so there is nothing to install at all
— Forge `1.14`, `1.16` and `1.21.2`, which are unbootable permanently rather
than merely unproven, and which no offline check can verify because the
promotions feed is a network call; or it is a **judgement call** with no
executable form, like the `26.x` mappings skip on Fabric and Quilt.

A trap worth knowing when reading the harness: `FORGE_EXPECT_REFUSED` is raised
by absence from the hand-maintained `FORGE_KNOWN_GOOD_*` lists, so it means *"CI
has not measured this"* rather than *"the loader will refuse this"*. Forge `1.19`
is the case that separates the two — Forge publishes `41.1.0` for it and would
load the mod; what excludes it is the shared era-routing gate, which rejects
`1.19` for a *Fabric* jar-floor reason before any loader routing runs.

The four rules the sample follows, and why they differ per band:

| Band shape | Rule | Why |
|---|---|---|
| Cross-major proof — Forge `legacy`, `mc116`, `eventbus7` | Every measured version, sample and deep alike | The claim *is* stability across Forge majors; a floor-and-ceiling pair would not exercise it |
| Uniform interior — Forge `modern`, Fabric/Quilt `t0`, `mc1192`, `mc114`, `mc26` | Band edges plus era-boundary versions in the sample; the interior in the deep sweep | Mapping regime and EventBus generation are uniform across the range, so a middle failure with both edges passing is not a thing that happens — which argues for not paying per pull request, not for never checking. Forge `modern` samples one interior version anyway, `1.21.1`, on the separate ground that it is the line real servers run |
| One band jar — NeoForge | Band edges, NeoForge's own three Java floors, and `1.21.1` as the modpack-dominant interior line; the stable interior in the deep sweep | One jar spans `1.20.2`–`26.2`, so there is no second jar whose overlap could drift |
| Single-version band — Babric | The one version, on both events. `declared`, `sampled` and `deep` are the same one-element list, so **sample equals deep** and the band is exhaustive by construction | There is nothing to sample. `deep + excluded == declared` holds trivially with `excluded` empty, and the deep sweep adds no leg the pull-request grid does not already boot. A Tier 2 row here would be a row that rots unnoticed on a frozen platform, so the band is Tier 1 on every event instead |
| Enumerated multi-version band — BTA | Three of the seven declared releases in the sample, all seven in the deep sweep. `deep == declared`, `excluded` empty | The band is not an interval and cannot be one: BTA's version strings are not semver, so a `>=7.3` predicate is parsed as a `StringVersion` and refuses most of the list. That makes the declared set a typed list, which changes what a sample has to buy — not band edges, but the three facts a reviewer would otherwise have to take on trust: the seam floor (`bta7.3`), the point where the release asset is renamed and the normalized `7.3.N` predicate first has to match (`bta7.3_04`), and the head across a BTA major (`bta8.0.1`). The other four are patches inside an already-proven line, which is what the deep sweep is for. Frozen-platform reasoning does not apply here — BTA keeps releasing — so the band earns a Tier 2 half that Babric's cannot |

And the two standing exclusion reasons: **stable NeoForge lines only** (eight
lines whose newest build is a beta are skipped, because a green CI run should not
depend on prerelease loader code) and **26.x patch releases excluded on
Fabric/Quilt** (mapping breaks land on the minor boundaries, and each extra
version costs a full server download — [Supported Versions → The Makefile's
default version list](Supported-Versions#the-makefiles-default-version-list)).

## Why each boundary exists

| Loader | Version(s) | Why | Chance to change |
|---|---|---|---|
| Fabric / Quilt | `1.19.0` | `CommandManager.execute` takes `(ServerCommandSource, String)` on 1.19.0 and `(ParseResults, String)` from 1.19.1 on. The `mc1192` mixin cannot apply there — e2e-proven `InvalidInjectionException` — and the `mc114` jar's Java 8 hook was never built for the 1.19 runtime. It falls in the crack between `minecraft_range_114` (`>=1.14 <1.19`) and `minecraft_range_1192` (`>=1.19.1 <1.20.3`). | Possible, and not planned: a fifth single-version source set for one point release nobody runs. CI already asserts the refusal, so the boundary is proven rather than assumed. |
| Forge | `1.17` | Forge publishes no build for 1.17.0 at all; its 1.17-era line starts at 1.17.1. | None — there is nothing to run the mod on, and Forge will not publish new builds for a past version. |
| Forge | `1.20.5` | Forge publishes no build for 1.20.5 at all. This is the one-version gap between the `legacy` jar's 1.20.4 ceiling and the `modern` jar's 1.20.6 floor. | None — same reason as 1.17. |
| NeoForge | below `1.20.2` | NeoForge does not exist there: `net.neoforged:neoforge` starts at `20.2.12-beta` (Minecraft 1.20.2). 1.20.1 is MinecraftForge 47.1.x, a third and distinct loader contract, served by the Forge `legacy` jar. | None — a permanent floor by construction. |
| NeoForge | `26.3` and later | Not a defect, just the declared ceiling: `minecraft_range_neo_all` is `[1.20.2,26.3)`. Nothing in the bytecode stops it. | Certain, once 26.3 exists and is measured — a one-line range bump, not a new jar. |
| BTA | below `7.3` | The seam is not there. `net/minecraft/core/net/command/CommandManager.class` — the Brigadier dispatcher the BTA jar's single mixin targets — is absent from the BTA 7.1 and 7.2 server jars, which carry the pre-Brigadier `Command`/`CommandHandler` pair instead, so there is nothing to inject into. Regenerate: `unzip -l bta-<ver>-server.jar \| grep -c 'core/net/command/CommandManager\.class'` — `0` on 7.1 and 7.2, `1` from 7.3 on. Above the floor the declared set is **enumerated, not an interval**: BTA's version strings are not semver, so a `>=7.3` predicate is parsed as a `StringVersion` and refuses most of the line. | Possible below the floor, and not planned: it would need Babric's two-hook shape on a game that has a dispatcher three releases later. Above it, a new BTA release is a four-place edit rather than a range bump — [Supported Versions → BTA](Supported-Versions#bta). |
| Babric | everything except `b1.7.3` | The loader does not exist anywhere else. Babric is a Fabric fork built for Minecraft Beta 1.7.3 and only that version, so this is not a range with edges to widen — it is a single point. `minecraft_range_babric` is the exact string `1.0.0-beta.7.3`, never an interval. `scripts/e2e-run-one.sh` refuses `LOADER=babric` with any other version *and* `b1.7.3` under any other loader; both directions are asserted offline in `scripts/test-jar-routing.sh`. | None — a permanent boundary by construction, the same shape as NeoForge below `1.20.2`. Nothing upstream could move it without Babric becoming a different project. |

**Babric and BTA are two platforms, not one range with edges.** They sit in the
same table because they cover the same era of the same game, and that is the
whole of what they share. Babric is a *loader* for vanilla Beta 1.7.3, which has
no command registry at all, so the mod hooks two seams there. BTA is a *fork of
the game* — its own binary, shipped unobfuscated, with its own class layout, its
own version line from 7.3 up, its own `fabric-loader` fork bundled inside every
release package, and a Brigadier dispatcher both of its command paths converge
on, so the mod hooks one. Neither jar can load on the other's server: the classes
the BTA mixin names exist in no other Minecraft, and no other jar carries the
seam BTA dispatches through. Which is why the two are not a floor and a ceiling
of one interval but two disjoint points on the `LOADER` axis, and why
`scripts/e2e-run-one.sh` asserts *four* pairings rather than two —
`LOADER=babric` needs `b1.7.3`, `LOADER=bta` needs a `bta*` token, and each is
refused under the other. `scripts/test-jar-routing.sh` runs all four offline.

Fabric and Quilt share one set of jars: Quilt Loader reads `fabric.mod.json`
natively, and the bundled `quilt.mod.json` exists so the platform badge is an
accurate claim rather than a compat assumption. Both loaders are booted in CI
with an identical assertion set, so "supported on Quilt" means measured, not
inferred.

One version is booted on Fabric and not on Quilt: `1.14`, which Quilt Loader
has never published a build for. It is a gap in the loader, not in the jar or
in the assertion set — the `mc114` jar declares `1.14` and Fabric boots it
green in the same run. Every other version the two share is still measured on
both. [Supported Versions → Fabric and Quilt](Supported-Versions#fabric-and-quilt)
has the mechanism and the count.

## Why NeoForge takes one jar and Forge takes four

An earlier version of this page attributed NeoForge's narrow *sampling* to
missing mapping stability. The opposite is true, and it was verified twice over
independently: `javap` across 13 published `neoforge-<v>-universal.jar`
artifacts from `20.2.93` to `26.2.0.64`, and reading the NeoForge /
FancyModLoader / EventBus sources across their branches.

- **There is no SRG era for NeoForge at all.** It has shipped Mojang official
  names since `20.2`, its first release. The mapping wall that forces the Forge
  jars apart has no analogue here.
- **`net.neoforged.neoforge.event.CommandEvent` is identical on every line**,
  fired from `Commands.performCommand` — the same instruction the Fabric `mc26`
  mixin injects at, so coverage is identical.
- **`NeoForge.EVENT_BUS` is `public static final IEventBus` on every line.**
  NeoForge never adopted Forge's per-event `CommandEvent.BUS` — the exact seam
  that forced the Forge `eventbus7` jar into existence.
- **Every Minecraft symbol the mod touches is unchanged 1.20.2 → 26.2**,
  including through the 26.x rename wave.

So the mapping picture is the reverse of what this page used to say:

| Loader | What moves across versions | Jars needed |
|---|---|---|
| Fabric / Quilt | the *toolchain* axis — intermediary mappings, mixin compat levels, bytecode floors | 4 |
| Forge | the *mapping* axis (SRG ids, then official names) and the *EventBus* axis | 4 |
| NeoForge | neither | 1 |
| Babric | nothing — there is one game version, so no axis has a second value | 1 |
| BTA | nothing that reaches the seam — the packet handler's own method name moves across the line (`handleChat` on 7.3, `handleMessage` on 8.0.1), which is exactly why the mixin targets `CommandManager` instead | 1 |

The only thing that could have split the NeoForge jar is metadata this repo
writes itself. FML's mod-metadata contract changed twice — the filename
(`META-INF/mods.toml` for FML 1.x/2.x, `META-INF/neoforge.mods.toml` for FML
3.x+) and the dependency key (`mandatory = true` for FML 1.x/2.x,
`type = "required"` for FML 4.x+). The jar ships **both files**, templated from
the same values. Each FML major reads only the filename it knows and never
looks at the other, so the incompatible dependency keys never meet. That is the
whole trick.

It is measured, not argued: the one jar boots real NeoForge dedicated servers
across six FML majors, from a loader that demands `mandatory` to one that
demands `type`. The versions and builds:
[Supported Versions → NeoForge](Supported-Versions#neoforge).

### Why that produces different sampling, not different confidence

Because there is only ever one NeoForge jar, there is no second jar whose
overlap could drift, so the NeoForge legs are deliberately *not* a cross-major
stability proof — they are the band edges plus the Java floors NeoForge itself
changes at, plus `1.21.1`, which is also the one NeoForge version booted above
its own floor. The Forge `legacy`, `mc116` and `eventbus7` bands boot every
measured version precisely because cross-major SRG and EventBus stability **is**
the claim there. Comparing the two loaders' coverage ratios therefore compares
two different questions; [Supported Versions](Supported-Versions#coverage-percentages-across-loaders-are-not-comparable)
sets the numbers side by side and says why they do not divide.

## Not a coverage gap: the Quilt banner below 1.18.2

On Quilt Loader the mod's `main` entrypoint is never invoked on dedicated
servers below Minecraft 1.18.2 — silently, no crash, no exception. **This costs
the startup banner and nothing else.** Mixins are applied by SpongePowered
Mixin independently of entrypoint invocation, and the `preLaunch` entrypoint is
a separate call site that fires on every version, so console, RCON and player
command logging all pass on every affected version.

The affected set is every release from `1.14.4` to `1.18.1` that Quilt publishes
a build for — four of them (`1.14.4`, `1.15.2`, `1.16.5`, `1.17.1`) in the
pull-request sample and the rest on the deep sweep. The gate in
`scripts/e2e-entrypoint.sh` is
`1.14|1.14.*|1.15|1.15.*|1.16|1.16.*|1.17|1.17.*|1.18|1.18.1`; `1.18` and
`1.18.1` joined it when the #84 sweep booted them for the first time and found
the banner missing there too. Earlier revisions of this page listed three
versions, omitting `1.15.2`; that was wrong, and `1.15.2` runs in the
`mc114_java8` band on every pull request.

The defect is upstream in quilt-loader's mod-loading pipeline, is not fixable
by choosing a different loader version, and no upstream issue reports it. CI
asserts the banner **expected-absent**, not skipped, so the day upstream fixes
it CI fails and tells us to update this page. Full analysis:
`docs/quilt-entrypoint-gap-upstream.md`.

## Resolved, kept here for the record

**Forge 1.16.4 — the JDK 8 ModLauncher wall.** Forge 35.x ships a pre-2022
ModLauncher that links against the internal
`sun.security.util.ManifestEntryVerifier` constructor that JDK 8u321+ removed,
so on an unpatched install every current JDK 8 crashes in
`SecureJarHandler.createCodeSource` before any mod code runs
([modlauncher#91](https://github.com/McModLauncher/modlauncher/issues/91)).
Forge fixed it only on the frozen-elsewhere 1.16.5 branch (36.2.26+). The e2e
harness works around this at install time by replacing the server's ModLauncher
8.0.x jar with the fixed ModLauncher 8.1.3 (sha256-pinned download), after which
1.16.4 boots on current JDK 8 (Temurin 1.8.0_492, "ModLauncher 8.1.3 starting")
and passes the full e2e assertion set.

**NeoForge — the one-jar correction.** This page previously claimed NeoForge
needed one jar per Minecraft version, and that only 1.21.1 and 26.2 had shipped.
That was wrong, and it has been measured wrong. One band jar,
`commandsspy-<ver>+mc1.20.2-26.2-neoforge.jar`, covers every Minecraft version
NeoForge has ever published for. Tracked in
[#33](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/33),
delivered in
[#36](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/36).

## Where the evidence lives

- [Supported Versions](Supported-Versions) — the normative matrix, with the
  regenerating command or CI job behind every row.
- [Version Boundaries and Root Causes](Version-Boundaries-And-Root-Causes) — per-version boot tables, crash
  signatures, `javap` evidence, and the routing tables' rationale.

The sampling rule and its cost are stated at the top of this page;
[Supported Versions → Tier 3](Supported-Versions#tier-3--declared-but-never-booted)
lists exactly which versions go unbooted and gives the commands to regenerate
every count. The denominator that count is measured against is settled — every
release this repository names, with Mojang's release list deciding which
versions earn a name — and recorded in
[Supported Versions → The denominator](Supported-Versions#the-denominator-settled).
`make e2e VERSIONS=... LOADER=...` runs any of them by hand.

This wiki is a separate git repository with no CI attached, so no check can fail
when a number here drifts from the code. Prefer the reference page's commands
over any figure quoted in prose — including in this paragraph.
