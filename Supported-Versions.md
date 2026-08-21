# Supported versions

The normative record of which Minecraft versions, loaders and Java versions
CommandsSpy is proven to run on. Every other page in this wiki defers to this
one and restates none of it.

Each row below is either regenerable by a command you can run against the
repository, or cited to a named CI job in a named run. Nothing here is
asserted from prose.

## Provenance

| | |
|---|---|
| Measurement run | GitHub Actions run **32489871115**, workflow `CI`, event `workflow_dispatch` |
| Commit | `858714e` (`858714e7c6e7a1c193e856068cbb243ddd38cf99`), branch `main` |
| Date | 2026-08-21 |
| Result | 196 jobs, 196 success, 0 failed; 182 e2e legs, no `[FAIL]` line in any leg |
| Durable artefact | `proven.csv` — 182 rows, columns `run,commit,version,loader,java,floor,jar,leg,job,verdict` |

Run logs on github.com expire around **2026-08-28**. After that the run id
remains a valid citation but the logs will not resolve; `proven.csv` is the
artefact that outlives them, and the `--print-*` commands quoted throughout
this page reproduce the routing half of every row from the repository at any
time.

## The guarantee refreshes on every PR

> **If a Minecraft version is booted at all, every pull request re-proves it at
> its Java floor. A full `workflow_dispatch` run only widens which JVM you are
> covered on.**

This is structural, not a property of this particular run. `tools/gen_matrix.go`
emits floor rows through `emit` and forward-JVM rows through `emitCoverage`;
only `emitCoverage` consults the event name. Every floor row is therefore
byte-identical between the two events, and only the coverage rows grow:

```
cd tools
REPO_ROOT=.. EVENT_NAME=pull_request     go run . gen-matrix > /tmp/pr.txt
REPO_ROOT=.. EVENT_NAME=workflow_dispatch go run . gen-matrix > /tmp/wd.txt
diff /tmp/pr.txt /tmp/wd.txt
```

At `858714e` the diff touches exactly six rows — `mc121_java25`,
`mc121_java26`, `t0_java25`, `t0_java26`, `mc1192_java21`, `mc114_java21` —
all of them forward-JVM coverage rows. Every band's floor row
(`mc121_java21`, `mc26_java25`, `mc26_java26`, `t0_java21`, `mc1192_java17`,
`mc114_java8`, `mc114_java17`) and every Forge and NeoForge row is unchanged.
The totals move from `GATED_PAIRS=75 / TOTAL_JOBS=138` to
`GATED_PAIRS=104 / TOTAL_JOBS=196`.

## How to read the tiers

The guarantee attaches to the **(Minecraft version, Java version) pair**, not
to the Minecraft version. A version can be Tier 1 on one JVM and Tier 2 on
another; that is the normal case for Fabric and Quilt.

| Tier | Pairs | Meaning |
|---|---|---|
| **Tier 1** | 119 | Booted and asserted on every pull request. A regression cannot merge. |
| **Tier 2** | 58 | Booted and asserted only by a manual `workflow_dispatch` run. All Fabric/Quilt, all forward-JVM, **zero Forge, zero NeoForge**. |
| **Tier 3** | 68 pairs | Inside a declared metadata range, booted by **no CI event**. Support is an argument from the jar's declared range and the band's interior uniformity, not a measurement. Counted against every Mojang release in the interval; see [Two denominators](#two-denominators-and-the-repo-has-not-chosen-between-them) for the other reading, which gives 50. |

119 + 58 = 177 in-range `(loader, version, java)` triples. The 182 CSV rows are
those 177, plus two proven-refusal rows (see
[Refused, by assertion](#refused-by-assertion)) and three triples that carry a
second leg (Fabric `1.21.11`/21 and Quilt `1.21.11`/21 as both gate canary and
config-behaviours leg, NeoForge `1.21.1`/21 as both a standard and a
config-behaviours leg).

The 182 also reconciles against the grid independently: `gen-matrix` on
`workflow_dispatch` reports `TOTAL_JOBS=196`, of which 24 are fixed jobs. Ten of
those 24 are e2e legs — 4 gate canaries, 4 config-behaviours legs, 2 refusal
guards — leaving 14 non-e2e jobs, and 196 − 14 = 182.

### CI samples each declared range; it does not enumerate it

**Read this before the tables.** Every table below lists the versions that were
booted, and nothing else. A version's *absence* from a table is meaningful: it
means no leg ran it, not that the row was omitted for space.

The declared ranges are contiguous; the proof is not. **68 (loader, version)
pairs sit inside a declared range and are booted by no CI event of any kind** —
19 on Fabric, 19 on Quilt, 15 on Forge, 15 on NeoForge. That is Tier 3, and it
is not shrunk by running the full grid: `workflow_dispatch` adds JVMs to
versions already booted and adds no new Minecraft versions.

So "supported" in the jar metadata sense and "proven" in the CI sense are two
different claims, and this page keeps them apart. Tier 1 and Tier 2 are proven.
Tier 3 is declared.

## Fabric and Quilt

The two loaders share one set of four era jars and one set of legs. Every
Fabric leg has a `-quilt` twin with an identical version list and an identical
assertion set, so every row below holds for both loaders — asserted, not
inferred. This is checked, not assumed: in `proven.csv` the Fabric and Quilt
row sets are identical under `(version, java, jar, floor)`.

Regenerate any row's jar family and Java floor with
`scripts/e2e-run-one.sh --print-routing <version>` (prints `<jar-suffix>
<floor>`, e.g. `121 21`) or `--print-java <version>`.

27 of the 46 Minecraft releases inside the four declared ranges appear below.
The other 19 are [Tier 3](#tier-3--declared-but-never-booted) — declared by the
jar, booted by nothing.

| Minecraft | Era jar | Java floor | Tier 1 JVMs | Tier 2 JVMs |
|---|---|---|---|---|
| `1.14.4` | `mc114` | 8 | 8, 21 | — |
| `1.15.2` | `mc114` | 8 | 8 | 21 |
| `1.16.5` | `mc114` | 8 | 8 | 21 |
| `1.17.1` | `mc114` | 17 | 17 | 21 |
| `1.18.2` | `mc114` | 17 | 17, 21 | — |
| `1.19.2` | `mc1192` | 17 | 17, 21 | — |
| `1.19.4` | `mc1192` | 17 | 17 | 21 |
| `1.20.1` | `mc1192` | 17 | 17 | 21 |
| `1.20.2` | `mc1192` | 17 | 17, 21 | — |
| `1.20.3` | `mc121` | 21 | 21, 25, 26 | — |
| `1.20.4` | `mc121` | 21 | 21 | 25, 26 |
| `1.20.5` | `mc121` | 21 | 21 | 25, 26 |
| `1.20.6` | `mc121` | 21 | 21, 25, 26 | — |
| `1.21` | `mc121` | 21 | 21, 25, 26 | — |
| `1.21.1` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.2` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.3` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.4` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.5` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.6` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.7` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.8` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.9` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.10` | `mc121` | 21 | 21 | 25, 26 |
| `1.21.11` | `mc121` | 21 | 21, 25, 26 | — |
| `26.1` | `mc26` | 25 | 25, 26 | — |
| `26.2` | `mc26` | 25 | 25, 26 | — |

27 versions; 82 Tier 1 pairs (41 Fabric + 41 Quilt) and all 58 Tier 2 pairs (29 + 29).

Notes on individual rows:

- **`1.20.3` – `1.20.6`** run the `mc121` jar, whose bytecode floor is Java 21,
  even though vanilla Minecraft's own floor there is 17. `--print-java 1.20.3`
  returns `21` for that reason.
- **`1.21.11` (Java 21)** and **`26.2` (Java 25)** are the gate canaries: they
  run in `e2e-gate` ahead of the rest of the grid, not in a band job. Jobs
  `e2e-gate (1.21.11, java 21, fabric)`, `e2e-gate (26.2, java 25, quilt)` and
  their twins.
- **`1.21.11` (Java 21)** additionally carries the config-behaviours leg for
  both loaders — jobs `e2e config-behaviors (fabric) / 1.21.11` and
  `e2e config-behaviors (quilt) / 1.21.11`. See
  [The config-behaviours leg](#the-config-behaviours-leg).
- **Quilt below 1.18** — `1.14.4`, `1.15.2`, `1.16.5`, `1.17.1` — does not print
  the startup banner. See [Quilt below 1.18](#quilt-below-118).

### The standard assertion set

Each Fabric/Quilt leg above asserts twelve behaviours plus a boot check, in
`scripts/e2e-entrypoint.sh`: mod loaded, `preLaunch` entrypoint invoked, mixin
applied, console command logged, non-existent command logged, RCON command
logged under the era-correct source name, config file present *at boot*, config
content matching the documented initial schema, `logArguments=false` logging the
bare name, `logArguments=false` not leaking arguments, player command attributed
to the right player, and a silent second player never attributed anything. On
Forge and NeoForge the `preLaunch` and mixin assertions are skipped — neither
jar ships a mixin — leaving ten.

## Forge

Four jars. Forge legs are floor rows only: no forward-JVM coverage rows exist
for Forge at any version (issue
[#58](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/58)),
so every Forge pair below is Tier 1 and none is Tier 2.

The **Jar bytecode floor** column is the Forge jar's own floor, which is what
`tools/gen_matrix.go` routes on for this loader — not the Minecraft-era Java
floor that `--print-java` reports. That is why the `eventbus7` rows show floor
21 while the `26.x` legs boot on Java 25.

Regenerate the band with `scripts/e2e-run-one.sh --print-forge-routing
<version>`, which prints `<band> <expect-refused>`.

30 of the 45 Minecraft releases inside the four declared ranges appear below;
the other 15 are [Tier 3](#tier-3--declared-but-never-booted).

| Minecraft | Forge jar band | Jar bytecode floor | JVM booted | Leg |
|---|---|---|---|---|
| `1.14.4` | `mc116` | 8 | 8 | standard |
| `1.15.2` | `mc116` | 8 | 8 | standard |
| `1.16.1` | `mc116` | 8 | 8 | standard |
| `1.16.2` | `mc116` | 8 | 8 | standard |
| `1.16.3` | `mc116` | 8 | 8 | standard |
| `1.16.4` | `mc116` | 8 | 8 | standard |
| `1.16.5` | `mc116` | 8 | 8 | standard |
| `1.17.1` | `legacy` | 17 | 17 | standard |
| `1.18` | `legacy` | 17 | 17 | standard |
| `1.18.1` | `legacy` | 17 | 17 | standard |
| `1.18.2` | `legacy` | 17 | 17 | standard |
| `1.19.1` | `legacy` | 17 | 17 | standard |
| `1.19.2` | `legacy` | 17 | 17 | standard |
| `1.20.1` | `legacy` | 17 | 17 | standard |
| `1.20.2` | `legacy` | 17 | 17 | standard |
| `1.20.3` | `legacy` | 17 | 17 | standard |
| `1.20.4` | `legacy` | 17 | 17, 21 | standard |
| `1.20.6` | `modern` | 21 | 21 | standard |
| `1.21.1` | `modern` | 21 | 21 | **config-behaviours only** |
| `1.21.5` | `modern` | 21 | 21 | standard |
| `1.21.6` | `eventbus7` | 21 | 21 | standard |
| `1.21.7` | `eventbus7` | 21 | 21 | standard |
| `1.21.8` | `eventbus7` | 21 | 21 | standard |
| `1.21.9` | `eventbus7` | 21 | 21 | standard |
| `1.21.10` | `eventbus7` | 21 | 21 | standard |
| `1.21.11` | `eventbus7` | 21 | 21 | standard |
| `26.1` | `eventbus7` | 21 | 25 | standard |
| `26.1.1` | `eventbus7` | 21 | 25 | standard |
| `26.1.2` | `eventbus7` | 21 | 25 | standard |
| `26.2` | `eventbus7` | 21 | 25 | standard |

30 versions, 31 Tier 1 pairs.

Notes:

- **`1.20.4` is the only Forge version booted on two JVMs**, and it is not a
  forward-JVM coverage row. It routes to the `legacy` jar in range
  (`--print-forge-routing 1.20.4` → `legacy 0`) and rides both the
  `forge_legacy_java17` job and the `forge_java21` job, which is the legacy
  jar's ceiling exercised on a modern JVM. `tools/gen_matrix.go` keys it on the
  legacy band's presence for exactly that reason.
- **`1.21.1` is proven only by the config-behaviours leg.** See below.

### Forge 1.21.1 is not equivalent to 1.20.6 or 1.21.5

`1.21.1` appears in no Forge band list in `tools/gen_matrix.go`. Its only leg in
run 32489871115 is `e2e config-behaviors (forge) / 1.21.1`. That leg:

- asserts **four** behaviours plus a boot check — mod loaded, blacklisted `list`
  suppressed, non-blacklisted RCON command still logged, `logArguments=true`
  logging the arguments — where a standard Forge leg asserts ten plus boot;
- **seeds `config/commands-spy.json` before the server starts**
  (`{"blacklist": ["list"], "logArguments": true}`), so it cannot exercise
  config auto-creation, the config-at-boot assertion, or the default
  `logArguments=false` path at all.

So the modpack-dominant Forge line is proven under a hand-seeded non-stock
config, against a third of the default assertion set. It is **not** equivalent
to `1.20.6` or `1.21.5`. Tracked as issue
[#57](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/57).

## NeoForge

One band jar, `commandsspy-<ver>+mc1.20.2-26.2-neoforge.jar`. Like Forge, floor
rows only — no forward-JVM coverage (issue
[#58](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/58)).
NeoForge `1.21.1` on Java 25 has never been booted by anything.

Which NeoForge build each Minecraft version installs, and NeoForge's own Java
floor for it, come from the routing table in `scripts/e2e-run-one.sh`; query it
with `--print-neo-routing <version>`, which prints `<build> <floor>`.
`scripts/test-jar-routing.sh` fails if that table drifts.

**6 of the 21 Minecraft releases inside `[1.20.2,26.3)` appear below.** The
other 15 are [Tier 3](#tier-3--declared-but-never-booted), and seven of those
are stable, non-beta NeoForge lines. A NeoForge user on `1.21.4` is inside the
declared range with no booted leg behind them.

| Minecraft | NeoForge build | NeoForge Java floor | JVM booted | Leg |
|---|---|---|---|---|
| `1.20.2` | `20.2.93` | 17 | 17 | standard |
| `1.20.4` | `20.4.251` | 17 | 17 | standard |
| `1.20.6` | `20.6.139` | 21 | 21 | standard |
| `1.21.1` | `21.1.248` | 21 | 21 | standard, config-behaviours |
| `1.21.11` | `21.11.45` | 21 | 21 | standard |
| `26.2` | `26.2.0.64` | 25 | 25 | standard |

6 versions, 6 Tier 1 pairs.

## Coverage percentages across loaders are not comparable

| Loader | Booted | Declared | Ratio |
|---|---|---|---|
| Fabric / Quilt | 27 | 46 | 59% |
| Forge | 30 | 45 | 67% |
| NeoForge | 6 | 21 | 29% |

Reading those three numbers against each other is a mistake. The legs are
chosen on different arguments, and `tools/gen_matrix.go` states each one:

- **Forge `legacy`, `mc116` and `eventbus7` boot every measured version, not
  just the band edges**, because cross-major stability *is* the claim being
  proven — SRG member-id stability across Forge majors 37–49 for `legacy`,
  across 28/31/32/33/34/36 for `mc116`, and EventBus-7 registration across
  majors 56–65 for `eventbus7`. A floor-and-ceiling pair would not exercise it.
  Forge `modern` boots edges only (`1.20.6`, `1.21.5`), because the mapping
  regime and EventBus generation are uniform inside it.
- **NeoForge boots the band edges plus the three Java floors NeoForge itself
  changes at** (17 to line 20.4, 21 through 21.11, 25 on 26.x), plus `1.21.1` as
  the modpack-dominant interior line. `gen_matrix.go` states explicitly that
  these legs are *not* a cross-major stability proof, "because there is no
  second jar whose overlap could drift". There is only ever one jar; nothing can
  disagree with anything.
- **Fabric/Quilt** sample each band and then widen the JVM axis, which is where
  the entire Tier 2 population comes from.

A low NeoForge ratio therefore reflects that the thing needing proof is smaller,
not that less of it was proved.

`26.1.1` and `26.1.2` are a visible consequence: Tier 1 on Forge, Tier 3 on
Fabric, Quilt and NeoForge. `docs/version-matrix.md` → *Default e2e version
list* records why the Fabric default list stops at `26.1` and `26.2`.

## Not supported

Two distinct states, which this page keeps apart.

### Refused, by assertion

A real e2e leg boots the version, hands the server the jar an operator would
actually install, and asserts that the loader **rejects** the mod. This is
proven behaviour, not an absence.

| Loader | Minecraft | Job in run 32489871115 | Verdict |
|---|---|---|---|
| Fabric | `1.19` | `e2e out-of-range refusal (fabric) / 1.19` | `E2E 1.19 PASS fabric-out-of-range-refused-as-expected` |
| Quilt | `1.19` | `e2e out-of-range refusal (quilt) / 1.19` | `E2E 1.19 PASS fabric-out-of-range-refused-as-expected` |

`1.19.0` falls in the crack between `minecraft_range_114` (`>=1.14 <1.19`) and
`minecraft_range_1192` (`>=1.19.1 <1.20.3`) in `gradle.properties`.
`scripts/e2e-run-one.sh --print-routing 1.19` exits 2 with the reason;
`--print-fabric-routing 1.19` prints `1192 1`, the `1` being the
expect-refused flag. Why the boundary sits there:
[Loader Coverage Gaps](Loader-Coverage-Gaps).

### Uncovered, with the guard written but never run

Forge declares no support at `1.17` or `1.20.5` — both sit outside all four
`minecraft_range_*` keys in `forge/gradle.properties`, between the `mc116`
ceiling and the `legacy` floor, and between the `legacy` ceiling and the
`modern` floor. The refusal guard for them is implemented:

```
scripts/e2e-run-one.sh --print-forge-routing 1.17     # -> legacy 1
scripts/e2e-run-one.sh --print-forge-routing 1.20.5   # -> modern 1
```

The trailing `1` is `FORGE_EXPECT_REFUSED`, and `scripts/e2e-entrypoint.sh`
honours it. **Nothing runs it.** Neither version appears in any band list in
`tools/gen_matrix.go`, so no CI job ever sets it, and run 32489871115 contains
no Forge leg at either version. Tracked as issue
[#56](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/56).
Until it closes, these two are uncovered rather than proven-refused.

Two further Forge versions would produce a refusal leg rather than a coverage
leg if added to the grid, so they belong to #56's territory rather than to Tier
3's coverage argument:

- `1.14` — `--print-forge-routing 1.14` returns `mc116 1`;
  `FORGE_KNOWN_GOOD_MC116` lists `1.14.4` but not plain `1.14`.
- `1.19` — does not reach the Forge routing table at all. The shared era gate in
  `scripts/e2e-run-one.sh` rejects it first, and the escape hatch is
  `FABRIC_EXPECT_REFUSED=1` — a `FABRIC_`-prefixed variable — even under
  `LOADER=forge`. With it set, `--print-forge-routing 1.19` resolves to
  `legacy 1`.

### Below a loader's floor

- **NeoForge below `1.20.2`** — `net.neoforged:neoforge` starts at
  `20.2.12-beta`. `--print-neo-routing 1.17` prints `unsupported 0`.
- **Forge below `1.14`** — `1.13.2` is below the harness's own floor, so no
  sub-floor refusal guard exists on that side.

## Tier 3 — declared but never booted

Versions inside a loader's declared metadata range that **no CI event boots**.
Not "proven only by a full run" — running the full grid does not move a single
one of them. The `workflow_dispatch` grid adds Java versions to Minecraft
versions already booted; its Minecraft version axis is identical to the
pull-request grid's, 36 versions either way:

```
cd tools
for ev in pull_request workflow_dispatch; do
  REPO_ROOT=.. EVENT_NAME=$ev go run . gen-matrix \
    | grep -oE '\["[^]]*\]' | tr -d '[]"' | tr ',' '\n' | sort -u > /tmp/$ev.txt
done
wc -l < /tmp/pull_request.txt   # 36
diff /tmp/pull_request.txt /tmp/workflow_dispatch.txt && echo IDENTICAL
```

Support for a Tier 3 version rests on the jar's declared range plus the
band-interior uniformity argument, not on a measurement.

### Two denominators, and the repo has not chosen between them

"Declared range" has two defensible readings, and nothing in the repository
settles which one a coverage count should use. Uncovered versions per loader,
shown as `in-range` → `uncovered`:

| Reading | Fabric | Quilt | Forge | NeoForge | Total uncovered |
|---|---|---|---|---|---|
| **A — every Mojang release in the interval** | 46 → **19** | 46 → **19** | 45 → **15** | 21 → **15** | **68** |
| **B — every release this project's docs enumerate** | 40 → **13** | 40 → **13** | 39 → **9** | 21 → **15** | **50** |

Both are computed from the identical booted set — 27 Fabric, 27 Quilt, 30 Forge,
6 NeoForge distinct in-range versions in `proven.csv`. Only the denominator
moves. Reading B's 50 is the figure in issue
[#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59),
which asks the maintainer to decide; until it closes, the question is open and
this page reports both.

**The two readings differ by exactly six versions, the same six for Fabric,
Quilt and Forge:** `1.14.1` `1.14.2` `1.14.3` `1.15` `1.15.1` `1.16`. They are
real Mojang releases inside `>=1.14 <1.19` and `[1.14,1.17)` that the 41-release
axis omits. NeoForge is 15 under both readings — its range starts at `1.20.2`,
above the disputed span.

**The tables below count against Reading A**, and the argument for it is that a
server operator runs a Mojang release, not a documentation row. A jar declaring
`>=1.14 <1.19` will be offered to a `1.14.2` server by the loader's own
resolver, whether or not any file in this repository names `1.14.2`. Reading B
answers a different and also useful question — *of the versions this project has
chosen to reason about, how many are proven* — but it cannot answer "am I
covered", because a version can be missing from the axis and still be a version
someone is running. Issue #59 makes the same point against its own number:
"50 is a floor, not a ceiling", and notes that `1.16` is already a named
boundary probe in `scripts/test-jar-routing.sh` and is booted by nothing.

### The versions (Reading A)

| Loader | Count | Versions |
|---|---|---|
| Fabric / Quilt | 19 each | `1.14` `1.14.1` `1.14.2` `1.14.3` `1.15` `1.15.1` `1.16` `1.16.1` `1.16.2` `1.16.3` `1.16.4` `1.17` `1.18` `1.18.1` `1.19.1` `1.19.3` `1.20` `26.1.1` `26.1.2` |
| Forge | 15 | `1.14` `1.14.1` `1.14.2` `1.14.3` `1.15` `1.15.1` `1.16` `1.19` `1.19.3` `1.19.4` `1.20` `1.21` `1.21.2` `1.21.3` `1.21.4` |
| NeoForge | 15 | `1.20.3` `1.20.5` `1.21` `1.21.2` `1.21.3` `1.21.4` `1.21.5` `1.21.6` `1.21.7` `1.21.8` `1.21.9` `1.21.10` `26.1` `26.1.1` `26.1.2` |

Drop the six disputed versions from the Fabric/Quilt and Forge rows to get
Reading B's 13 / 13 / 9.

The declared ranges the enumeration runs over:

| Loader | Property file | Keys |
|---|---|---|
| Fabric / Quilt | `gradle.properties` | `minecraft_range_114` `>=1.14 <1.19`, `minecraft_range_1192` `>=1.19.1 <1.20.3`, `minecraft_range_121` `>=1.20.3 <1.22`, `minecraft_range_26` `>=26.1 <26.3` |
| Forge | `forge/gradle.properties` | `minecraft_range_mc116` `[1.14,1.17)`, `minecraft_range_legacy` `[1.17.1,1.20.5)`, `minecraft_range_modern` `[1.20.6,1.21.6)`, `minecraft_range_eventbus7` `[1.21.6,26.3)` |
| NeoForge | `neoforge/gradle.properties` | `minecraft_range_neo_all` `[1.20.2,26.3)` |

To regenerate either count: take the 36-version axis from the `gen-matrix`
command above as the booted set, enumerate the declared ranges under whichever
reading, and subtract. Per-loader booted sets come from `proven.csv`.

### Not all Tier 3 versions are equally unlikely to matter

- **NeoForge: 8 of the 15 are beta-only lines** — `--print-neo-routing` returns a
  `*-beta` build for `1.20.3` `1.20.5` `1.21.2` `1.21.6` `1.21.7` `1.21.9`
  `26.1` `26.1.1`. The other **seven are stable published lines**: `1.21`
  `1.21.3` `1.21.4` `1.21.5` `1.21.8` `1.21.10` `26.1.2`. "Beta-only,
  deliberately skipped" is a defensible sampling rule; it is not written
  anywhere the grid can enforce it, and it does not cover those seven.
- **Some Tier 3 versions are demonstrably installable in this harness**, which
  rules out "that version probably cannot run a server" as an explanation:

  | Version(s) | Booted by | Not booted by |
  |---|---|---|
  | `1.16.1` – `1.16.4` | Forge (`forge_mc116_java8`) | Fabric, Quilt |
  | `26.1.1`, `26.1.2` | Forge (`forge_eventbus7_java25`) | Fabric, Quilt, NeoForge |
  | `1.19.4` | Fabric, Quilt (`mc1192_java17`) | Forge, though `FORGE_KNOWN_GOOD_LEGACY` lists it as measured-good |

  The Fabric-side reason for skipping `26.1.1`/`26.1.2` is recorded in
  `docs/version-matrix.md` → *Default e2e version list* (mapping breaks land on
  minor boundaries, and each extra version costs a full server download). It is
  a good reason. It is also a paragraph rather than a rule the grid enforces.

Any Tier 3 version can be run by hand:

```
make e2e VERSIONS="1.19.3" LOADER=fabric
make e2e VERSIONS="26.1.1 26.1.2" LOADER=neoforge
```

## Known limits of this evidence

Each of these is a real hole in what the tables above prove, not a caveat about
the mod.

| Limit | Effect | Tracked |
|---|---|---|
| Forge `1.21.1` has only a config-behaviours leg | The modpack-dominant Forge line is proven under a seeded non-stock config, on 4 of the 10 a standard Forge leg asserts | [#57](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/57) |
| The Forge out-of-range refusal guard is never exercised | `1.17` and `1.20.5` are uncovered, not proven-refused | [#56](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/56) |
| Forge and NeoForge have no forward-JVM coverage rows | e.g. NeoForge `1.21.1` on Java 25 has never been booted | [#58](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/58) |
| Tier 2 is not re-proven per PR | 58 pairs can regress silently until the next manual full run | — |
| Tier 3 is 68 (loader, version) pairs booted by no CI event | Support there is argued from declared ranges, not measured; 7 of the NeoForge 15 are stable, non-beta lines | [#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59) |
| The coverage denominator is undecided | 68 pairs against Mojang's release list, 50 against this project's 41-release axis; the repo has not chosen | [#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59) |
| This wiki is a separate git repo with no CI | Nothing can fail when a number here drifts from the code | [#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59) |

### The config-behaviours leg

Four legs in `ci.yml`, one per loader, all pinned at or above `1.18`:
Fabric/Quilt on `1.21.11`, Forge and NeoForge on `1.21.1`. Each seeds
`config/commands-spy.json` before boot and swaps in its own four-assertion set,
because the default assertions all assume the stock config and would be wrong
against a seeded one. `E2E_CONFIG_VARIANT=1` in `scripts/e2e-entrypoint.sh` is
the switch. On Fabric, Quilt and NeoForge this leg is *additional* to a standard
leg at the same version; on Forge it is the only leg.

### Quilt below 1.18

Quilt Loader never invokes the `ModInitializer` `main` entrypoint on dedicated
servers below Minecraft 1.18 — silently, no crash, no exception. **The gap is
cosmetic: it costs the startup banner and nothing else.**

`preLaunch` is a different call site, invoked by Knot before the game's main
class loads, and it fires on every version including Quilt 1.14–1.17; mixins are
applied by SpongePowered Mixin independently of entrypoint invocation. All
twelve behavioural assertions pass on all four affected versions — `1.14.4`,
`1.15.2`, `1.16.5`, `1.17.1` — with the banner assertion inverted to
expected-absent rather than skipped, so CI turns red the day upstream fixes it.

The affected set is **four** versions, not three. The gate in
`scripts/e2e-entrypoint.sh` is `1.14|1.14.*|1.15|1.15.*|1.16|1.16.*|1.17|1.17.*`
under `QUILT_ENTRYPOINT_GAP`, and `1.15.2` is in the `mc114_java8` band that
runs on every PR. Earlier versions of this wiki listed only `1.14.4`, `1.16.5`
and `1.17.1`; that was wrong.

Upstream analysis: `docs/quilt-entrypoint-gap-upstream.md`.

## Regenerating this page

| To reproduce | Run |
|---|---|
| Which jar and Java floor a version routes to (Fabric/Quilt) | `scripts/e2e-run-one.sh --print-routing <version>` |
| The Java floor alone | `scripts/e2e-run-one.sh --print-java <version>` |
| The Fabric/Quilt refusal flag | `scripts/e2e-run-one.sh --print-fabric-routing <version>` |
| The Forge band and refusal flag | `scripts/e2e-run-one.sh --print-forge-routing <version>` |
| The NeoForge build and its Java floor | `scripts/e2e-run-one.sh --print-neo-routing <version>` |
| The whole grid for either event | `cd tools && REPO_ROOT=.. EVENT_NAME=<pull_request\|workflow_dispatch> go run . gen-matrix` |
| One leg locally | `make e2e VERSIONS="<version>" LOADER=<fabric\|quilt\|forge\|neoforge>` |
| A fresh full measurement | dispatch the `CI` workflow manually; `gh run view <id> --json jobs` yields the job names cited here |

Every jar, floor and band in the tables above was cross-checked against these
commands at `858714e` before publication, with zero mismatches against
`proven.csv`.

### Why this page lists commands rather than asking to be trusted

This wiki is a **separate git repository with no CI attached**. Nothing here is
built, tested or linted; no check can fail when a number on this page drifts
away from the code it describes. That is not hypothetical — the predecessor of
this page stated the Quilt pre-1.18 gap as three versions when the gate in
`scripts/e2e-entrypoint.sh` has always matched four, and nothing caught it.

So every number above carries the command that regenerates it. Check rather than
trust. Generating the coverage tables from `gen-matrix` output, so they cannot
drift at all, is proposed in issue
[#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59);
the tables here are laid out per band and per loader to match that output.

## See also

- [Loader Coverage Gaps](Loader-Coverage-Gaps) — *why* the boundaries sit where
  they do, and why NeoForge takes one jar where Forge takes four
- [Fabric Version Predicates](Fabric-Version-Predicates) — `fabric.mod.json` and
  `quilt.mod.json` version-range syntax
- `docs/version-matrix.md` in the repository — per-version boot tables, crash
  signatures, `javap` evidence, the routing tables' rationale
- `docs/e2e-harness.md`, `docs/ci.md` — how the legs and the grid are built
