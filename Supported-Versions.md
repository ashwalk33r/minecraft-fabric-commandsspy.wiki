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
| Babric run | GitHub Actions run **32564565629**, workflow `CI`, event `pull_request`, [PR #83](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/83), commit `0cf278833352bb2c8c48ff76f3f57cfadfd90036`, branch `feat/babric-loader-support`, 2026-08-22. 146 jobs: 145 success, 1 skipped, **0 failures**. The skip is `e2e 1.14-1.16 java 8 (fabric, no quilt build)`, the fabric-only `1.14` row, which is deep-only and does not run on a pull request. The Babric leg is job `e2e b1.7.3 java 21 (babric) / b1.7.3`, job id `97011719849` — quoted in full under [Babric](#babric). That branch head is not on `main` yet, which is why the sha is cited here and not in the Applies-to row below: the wiki-links check pins the shas in that row to `main`'s history, deliberately. |
| Applies to | The grid **as it stood at `858714e`**, plus the Babric band, whose figures are read off `main` at `fbbda69` with PR #83 applied. Four changes have merged since, and each moved the grid: the Forge refusal guard ([#56](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/56)), Forge `1.21.1` as a band leg ([#57](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/57)), forward-JVM rows for Forge and NeoForge ([#58](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/58)), and the deep sweep ([#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59)). All four are closed and merged; the grid described here is the one at `8dd09ec`. Rows marked *since #56/#57/#58* or *since the deep sweep* below are read off `gen-matrix` — regenerable, offline, exact — but the legs they add have not yet been executed by any run cited on this page. They are scheduled, not proven, until the next one, except where a row says it was booted. The first dispatch on `8dd09ec`, run 32516478415, was not green: it failed one leg, `E2E 1.21.2 java21 FAIL no-forge-build-for-version`, and [#67](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/67) moves Forge `1.21.2` out of the deep list in response. [#70](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/70) fixes the two remaining ways that sweep could not go green: Quilt `1.14`, which Quilt Loader has no build for, and the 1.18/1.18.1 boot budget. The figures below are the post-#67, post-#70 ones. A fifth change has landed since: Babric ([#82](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/82), PR #83), which adds one band, one build job and one e2e caller. Unlike the four above, its leg is not merely scheduled — it was executed and passed in the Babric run, and every count on this page that it moves is recomputed below rather than projected. |

Run logs on github.com expire around **2026-08-28**. After that the run id
remains a valid citation but the logs will not resolve; `proven.csv` is the
artefact that outlives them, and the `--print-*` commands quoted throughout
this page reproduce the routing half of every row from the repository at any
time.

## The guarantee refreshes on every PR

> **If a Minecraft version is in its band's sample, every pull request re-proves
> it at its Java floor. A `workflow_dispatch` run widens both axes: more JVMs
> over the sampled versions, and the rest of each declared range at its floor.**

This is structural, not a property of any particular run. Each band in
`tools/gen_matrix.go` carries a coverage table naming its `sampled` list and its
`deep` list; floor rows boot the first on `pull_request` and the second on
`workflow_dispatch`, and forward-JVM rows boot the sample's ends, the whole
sample, or — on Forge and NeoForge — one named version on every event. Nothing
a pull request boots is ever dropped by the deep sweep — `deep`
is asserted to be a superset of `sampled` — so the pull-request guarantee is a
floor under the dispatch one:

```
cd tools
REPO_ROOT=.. EVENT_NAME=pull_request     go run . gen-matrix > /tmp/pr.txt
REPO_ROOT=.. EVENT_NAME=workflow_dispatch go run . gen-matrix > /tmp/wd.txt
diff /tmp/pr.txt /tmp/wd.txt
```

At `858714e` the diff touched exactly six rows — `mc121_java25`,
`mc121_java26`, `t0_java25`, `t0_java26`, `mc1192_java21`, `mc114_java21` —
all of them forward-JVM coverage rows over Minecraft versions the pull-request
grid already booted. That was the defect issue
[#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59)
found: the grid named "full" added no Minecraft versions at all.

*Since the deep sweep*, the diff touches **fourteen** of the grid's 25 band
rows. Seven are floor rows — `mc1192_java17`, `mc114_java8`, `mc114_java17`,
`forge_java21`, `forge_legacy_java17`, `neo_java21`, `neo_java25` — and every
version they add is one no pull request boots; `mc114_java8_fabric` is the
fourteenth, the fabric-only `1.14` row [#70](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/70)
added, empty on `pull_request` and one version on `workflow_dispatch`. (An
earlier revision of this page said thirteen and listed ten identical; that was
written before #70 split the row, and is corrected here rather than left to
drift.) **Eleven** rows are identical between the events — `mc121_java21`,
`mc26_java25`, `mc26_java26`, `t0_java21`, `forge_mc116_java8`,
`forge_eventbus7_java21`, `forge_eventbus7_java25`, `neo_java17`, the two
forward-JVM rows `forge_java26` and `neo_fwd_java25` which run on every event by
design, and `babric_java21` — because those bands already boot their whole
declared range bar the written exclusions. `babric_java21` is identical for a
stronger reason than the rest: its band declares one version, so `declared`,
`sampled` and `deep` are the same one-element list and the two events cannot
differ. See [Babric](#babric).

The totals move from `GATED_PAIRS=78 / TOTAL_JOBS=142` to
`GATED_PAIRS=133 / TOTAL_JOBS=238` on `workflow_dispatch`, and from `78 / 142`
to `79 / 144` on `pull_request`. Babric contributes exactly one gated pair and
two jobs on each event: one `build-babric` job and one e2e caller. Adding a
loader therefore moves `TOTAL_JOBS` twice, in two different places — once in the
band arithmetic and once in the fixed-job count, which went 25 to 26 when
`build-babric` joined the nine build jobs. `tools/gen_matrix_test.go` spells the
split out.

The deep sweep left the pull-request figures alone; they moved from `75 / 138`
at `858714e` to `78 / 142` for other reasons — the Forge refusal guard took
fixed jobs from 24 to 25 (#56), Forge `1.21.1` became a band leg (#57), and the
two forward-JVM rows added a pair each (#58) — and then to `79 / 144` when
Babric landed.

## How to read the tiers

The guarantee attaches to the **(Minecraft version, Java version) pair**, not
to the Minecraft version. A version can be Tier 1 on one JVM and Tier 2 on
another; that is the normal case for Fabric and Quilt.

| Tier | Pairs | Meaning |
|---|---|---|
| **Tier 1** | 119 → **122** *(since #57, #58, #82)* | Booted and asserted on every pull request. A regression cannot merge. Two of the three added are Forge `26.2` on Java 26 and NeoForge `1.21.1` on Java 25 — the two forward-JVM rows; Forge `1.21.1`/21 was already Tier 1 through the config-behaviours leg and simply gained a standard leg. The third is Babric `b1.7.3` on Java 21, the whole of the Babric band. |
| **Tier 2** | 58 → **94** *(since the deep sweep; unmoved by #82)* | Booted only by a manual `workflow_dispatch` run. At `858714e` this was 58 pairs, all Fabric/Quilt, all forward-JVM, **zero Forge, zero NeoForge**. The deep sweep adds 36 more, and they are the opposite shape: floor legs on Minecraft versions no pull request boots, Forge and NeoForge included. None of the 36 has been executed by a green dispatch run; the two that have been executed at all, Forge `1.21.2` and Quilt `1.14`, both failed, which is why this figure is 36 and not 38. |
| **Tier 3** | 68 → **17** *(since the deep sweep; unmoved by #82)* | Inside a declared metadata range, booted by **no CI event**. Babric adds nothing here: its band declares one version and excludes none, so it is exhaustive by construction. Fabric and Quilt `26.1.1`/`26.1.2`, Forge `1.14`/`1.16`/`1.19`/`1.21.2`, the eight beta-only NeoForge lines, and Quilt `1.14` — the only one of the 17 that is not a `gen_matrix.go` exclusion, because it is a *loader* gap inside a booted band rather than a band-level one. See [The denominator](#the-denominator-settled) for what the count is measured against. |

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

*Since the deep sweep* fixed jobs are 25, not 24 — #56 added the Forge refusal
guard — and *since #82* they are **26**, because `build-babric` joined the nine
build jobs. Eleven of the 26 are e2e legs (4 gate canaries, 4 config-behaviours
legs, 3 refusal guards; Babric adds none of these), so the non-e2e remainder is
**15**. The same arithmetic gives 238 − 15 = **223 legs**. Four triples carry a
second leg — Forge `1.21.1`/21 has a standard leg alongside its
config-behaviours one — and there are three refusal legs: 223 − 3 − 4 = **216
in-range triples**, 122 Tier 1 and 94 Tier 2. A green dispatch run should
therefore produce a `proven.csv` of 223 rows. On `pull_request` the same
subtraction gives 144 − 15 − 3 − 4 = **122**, which is Tier 1 exactly.

Babric's single row moves both halves of that by one and nothing else: one e2e
leg on both events, one non-e2e build job. It carries no gate canary, no
config-behaviours leg and no refusal guard, so the eleven-e2e-legs figure inside
the fixed count is unchanged.

### CI samples each declared range; it does not enumerate it

**Read this before the tables.** Every table below lists the versions that were
booted, and nothing else. A version's *absence* from a table is meaningful: it
means no leg ran it, not that the row was omitted for space.

The declared ranges are contiguous; the proof is not. At `858714e`, **68
(loader, version) pairs sat inside a declared range and were booted by no CI
event of any kind** — 19 on Fabric, 19 on Quilt, 15 on Forge, 15 on NeoForge —
and running the full grid did not shrink that by one, because
`workflow_dispatch` added JVMs to versions already booted and added no new
Minecraft versions.

*Since the deep sweep*, `workflow_dispatch` boots each band's whole declared
range bar its written exclusions, and 17 pairs remain: Fabric and Quilt
`26.1.1`/`26.1.2`, Forge `1.14`/`1.16`/`1.19`/`1.21.2`, eight beta-only
NeoForge lines, and Quilt `1.14`. Sixteen of the 17 are entries in the coverage
table in `tools/gen_matrix.go` with a reason attached, and
`tools/gen_matrix_test.go` fails if a declared version is neither booted nor
excluded with one. Quilt `1.14` is the seventeenth and is asserted differently:
it is a name in the `quiltUnavailable` set, and the same test fails if that name
does not leave the shared row for a `_fabric` one, or stops being booted by any
row at all. A pull request still boots only the sample, so the
distinction this section draws is unchanged — what changed is that a version can
no longer fall out of the grid unnoticed.

So "supported" in the jar metadata sense and "proven" in the CI sense are two
different claims, and this page keeps them apart. Tier 1 and Tier 2 are proven.
Tier 3 is declared.

## Fabric and Quilt

The two loaders share one set of four era jars, and every row in the table
below is booted on both, with an identical assertion set — asserted, not
inferred. In run 32489871115's `proven.csv` the Fabric and Quilt row sets are
identical under `(version, java, jar, floor)`.

**They are no longer identical everywhere**, and this is the first version at
which they part. Minecraft `1.14` is booted on Fabric and on nothing else:
Quilt Loader has never published a build for it — `meta.quiltmc.org/v3/versions/game`
lists `1.14.4` and not plain `1.14` — so the installer produces no
`quilt-server-launch.jar` and the leg dies at `Unable to access jarfile`,
before a server exists. That is a Quilt fact, not a jar fact: the `mc114` jar
declares `1.14` and serves it. `1.14` is deep-only, so no pull request is
affected, and [#70](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/70) gives it a fabric-only row rather than dropping
the version or keeping a permanently red Quilt leg. It appears below as a
Fabric-only Tier 2 version and as Quilt's third
[Tier 3](#tier-3--declared-but-never-booted) entry.

Regenerate any row's jar family and Java floor with
`scripts/e2e-run-one.sh --print-routing <version>` (prints `<jar-suffix>
<floor>`, e.g. `121 21`) or `--print-java <version>`.

27 of the 46 Minecraft releases inside the four declared ranges appear below.
The other 19 were [Tier 3](#tier-3--declared-but-never-booted) at `858714e` —
declared by the jar, booted by nothing. *Since the deep sweep* twelve of them
are booted at their floor by `workflow_dispatch` (`1.14` `1.16` `1.16.1`
`1.16.2` `1.16.3` `1.16.4` `1.17` `1.18` `1.18.1` `1.19.1` `1.19.3` `1.20`) —
eleven of them on Quilt, which cannot boot `1.14` — leaving seven for Fabric
and eight for Quilt: `26.1.1` and `26.1.2`, which are excluded by name, the
five Mojang releases the repository does not name, and on Quilt `1.14`.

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

27 versions; 82 Tier 1 pairs (41 Fabric + 41 Quilt), and the Tier 2 JVMs column
above is all 58 of the forward-JVM Tier 2 pairs (29 + 29). *Since the deep
sweep* Fabric has 41 Tier 2 pairs and Quilt 40, not 29 each: the extra are the
twelve versions named above, each booted at its floor only and none with a row
in this table — eleven of them on Quilt, which cannot boot `1.14`.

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

Babric skips none of them, and **replaces two**. The RCON assertion becomes a
proven-absence check and the `preLaunch` assertion becomes a loader-version pin;
both are asserted rows that fail loudly, not skips. See [Babric](#babric) for
the verbatim result block and `docs/e2e-harness.md` → "Babric assertion
differences" for the mechanism.

## Forge

Four jars. Forge legs are floor rows plus **one** forward-JVM row *(since
issue [#58](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/58),
closed)*: `forge_java26` boots `26.2`, the `eventbus7` band's ceiling, on Java
26. One row rather than one per band, because what it probes is the JVM — and
because the `modern` band cannot have one at any JVM, which is
[its own section below](#forge-modern-is-java-21-only). Every version in the
table below is booted on both events, so every pair there is Tier 1 and none is
Tier 2; the six Forge versions the deep sweep adds are Tier 2 and have no row
here.

The **Jar bytecode floor** column is the Forge jar's own floor, which is what
`tools/gen_matrix.go` routes on for this loader — not the Minecraft-era Java
floor that `--print-java` reports. That is why the `eventbus7` rows show floor
21 while the `26.x` legs boot on Java 25.

Regenerate the band with `scripts/e2e-run-one.sh --print-forge-routing
<version>`, which prints `<band> <expect-refused>`.

30 of the 45 Minecraft releases inside the four declared ranges appear below;
the other 15 were [Tier 3](#tier-3--declared-but-never-booted) at `858714e`.
*Since the deep sweep* six of them are booted at their floor by
`workflow_dispatch` (`1.19.3` `1.19.4` `1.20` `1.21` `1.21.3` `1.21.4`), leaving
nine: `1.14`, `1.16` and `1.21.2`, for which Forge has never published a build at
all; `1.19`, which Forge *does* publish and which this harness gates for a
Fabric-side reason; and the five Mojang releases the repository does not name.
`1.21.2` is on that list because the first deep sweep booted it and it could not
install — see [Tier 3](#tier-3--declared-but-never-booted).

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
| `1.20.6` | `modern` | 21 | 21 (ceiling, [#66](#forge-modern-is-java-21-only)) | standard |
| `1.21.1` | `modern` | 21 | 21 (ceiling, [#66](#forge-modern-is-java-21-only)) | standard *(since #57)*, config-behaviours |
| `1.21.5` | `modern` | 21 | 21 (ceiling, [#66](#forge-modern-is-java-21-only)) | standard |
| `1.21.6` | `eventbus7` | 21 | 21 | standard |
| `1.21.7` | `eventbus7` | 21 | 21 | standard |
| `1.21.8` | `eventbus7` | 21 | 21 | standard |
| `1.21.9` | `eventbus7` | 21 | 21 | standard |
| `1.21.10` | `eventbus7` | 21 | 21 | standard |
| `1.21.11` | `eventbus7` | 21 | 21 | standard |
| `26.1` | `eventbus7` | 21 | 25 | standard |
| `26.1.1` | `eventbus7` | 21 | 25 | standard |
| `26.1.2` | `eventbus7` | 21 | 25 | standard |
| `26.2` | `eventbus7` | 21 | 25, 26 *(26 in run 32499679004)* | standard |

30 versions, 32 Tier 1 pairs.

Notes:

- **`1.20.4` reaches two JVMs without a forward-JVM row.** It routes to the
  `legacy` jar in range
  (`--print-forge-routing 1.20.4` → `legacy 0`) and rides both the
  `forge_legacy_java17` job and the `forge_java21` job, which is the legacy
  jar's ceiling exercised on a modern JVM. `tools/gen_matrix.go` keys it on the
  legacy band's presence for exactly that reason.
- **`1.21.1` is a `modern` band leg on every event**, not only the
  config-behaviours leg it used to be — issue
  [#57](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/57), closed.
  Until that landed its only leg was
  `e2e config-behaviors (forge) / 1.21.1`, which seeds a non-stock config and
  asserts four behaviours where a standard leg asserts ten — so the
  modpack-dominant Forge line was proven against a third of the assertion set
  and never against the stock config. It now carries both legs.
  `gen_matrix.go` records that it is sampled *because* it is the line real
  operators run, not as a mapping-regime probe, so it cannot be tidied back out
  on the grounds that both band edges already pass.
- **`26.2` is the only Forge version booted above its floor by a row that
  exists to do it** — the `forge_java26` row, added by #58. Java 26 is observed,
  not scheduled: job `e2e 1.21.5, 26.2 java 26 (forge, above floor) / 26.2`
  succeeded in run **32499679004**, on the #64 branch at `3315129`, before
  `1.21.5` was dropped from the row. That run is not in this page's provenance
  and its commit is no longer in history; the next dispatch supersedes it. The
  `modern` band has no such row and cannot have one.

### Forge `modern` is Java 21 only

The `modern` band (`[1.20.6,1.21.6)`) has **no forward-JVM headroom above its
floor at all** — not "one JVM up works and two do not".
`net.minecraftforge.bootstrap` 2.1.7 fails module resolution before Minecraft
starts, because `com.nimbusds.jose.jwt` requires `jdk.crypto.ec`, a JDK module
**removed in Java 24** (its EC support folded into `java.base`):

```
java.lang.module.FindException: Module jdk.crypto.ec not found, required by com.nimbusds.jose.jwt
	at net.minecraftforge.bootstrap@2.1.7/net.minecraftforge.bootstrap.Bootstrap.moduleMain(Bootstrap.java:166)
```

| Minecraft / band | JVM | Result |
|---|---|---|
| `1.21.5`, `modern` | 21 (the band's floor) | **PASS** — the `forge_java21` leg |
| `1.21.5`, `modern` | 25 | crash, before Minecraft starts |
| `1.21.5`, `modern` | 26 | same crash, twice in CI |
| `26.2`, `eventbus7` | 26 | **PASS** — the `forge_java26` leg; a later Forge generation does not have the problem |

The last two rows are the same CI matrix, same JVM, same jar-staging path, in
run **32499679004** (#64 branch, `3315129`, while `forge_java26` still carried
both versions):

```
success   e2e 1.21.5, 26.2 java 26 (forge, above floor) / 26.2
failure   e2e 1.21.5, 26.2 java 26 (forge, above floor) / 1.21.5
```

So both halves are measured rather than inferred. `1.21.5` failed on both CI
runs with the trace above, and a local Java 25 run reproduced it. 21/25/26 is
the whole ladder above the band's floor, so there is no lower rung to retreat
to, and there is no install-time cure — you cannot `--add-modules` a module the
JDK no longer contains.

**An operator running the `modern` band should run it on Java 21.** The bug is
upstream Forge's, not this mod's, and it is recorded as a settled compatibility
fact rather than as a CI leg: an inverted guard could never change state, and
"the boot failed" goes green for any failure, including one this mod causes.
Issue [#66](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/66)
tracked it and is closed as documented — closed because the fact is written
down and CI's `forge_java26` row is pinned to the `eventbus7` band that boots,
not because upstream Forge has fixed anything. Not yet reported upstream.

## NeoForge

One band jar, `commandsspy-<ver>+mc1.20.2-26.2-neoforge.jar`. Like Forge, floor
rows plus one forward-JVM row — issue
[#58](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/58), closed:
`neo_fwd_java25` boots `1.21.1` on Java 25 on every event. NeoForge's own floor
for `1.21.1` is 21, so that is a real step up, and it is the combination a
modpack server most plausibly runs. Unlike the other rows added since
`858714e`, this one is not merely scheduled — NeoForge `21.1.248` on Minecraft
`1.21.1` under Java 25 was booted when the row was added and passed the full
assertion set. It is deliberately *not* folded into `neo_java25`:
`floors_test.go` pins every `neo_java<N>` row to *every version's NeoForge floor
is exactly N*, which is the tripwire for an upstream floor moving, and folding
would have meant weakening that equality on all three floor rows.

Which NeoForge build each Minecraft version installs, and NeoForge's own Java
floor for it, come from the routing table in `scripts/e2e-run-one.sh`; query it
with `--print-neo-routing <version>`, which prints `<build> <floor>`.
`scripts/test-jar-routing.sh` fails if that table drifts.

**6 of the 21 Minecraft releases inside `[1.20.2,26.3)` appear below.** The
other 15 were [Tier 3](#tier-3--declared-but-never-booted) at `858714e`, seven
of them stable, non-beta NeoForge lines — a NeoForge user on `1.21.4` was inside
the declared range with no booted leg behind them. *Since the deep sweep* those
seven (`1.21` `1.21.3` `1.21.4` `1.21.5` `1.21.8` `1.21.10` `26.1.2`) are booted
at their NeoForge floor by `workflow_dispatch`. The remaining eight are the
beta-only lines, excluded by name with the beta build quoted, and re-probed by
`scripts/test-jar-routing.sh` so the exclusion cannot outlive its reason.

| Minecraft | NeoForge build | NeoForge Java floor | JVM booted | Leg |
|---|---|---|---|---|
| `1.20.2` | `20.2.93` | 17 | 17 | standard |
| `1.20.4` | `20.4.251` | 17 | 17 | standard |
| `1.20.6` | `20.6.139` | 21 | 21 | standard |
| `1.21.1` | `21.1.248` | 21 | 21, 25 *(25 since #58)* | standard, config-behaviours |
| `1.21.11` | `21.11.45` | 21 | 21 | standard |
| `26.2` | `26.2.0.64` | 25 | 25 | standard |

6 versions, 7 Tier 1 pairs.

## Babric

One jar, `commandsspy-<ver>+mcb1.7.3-babric.jar`, for one Minecraft version:
Beta 1.7.3. Babric is a Fabric fork that exists for that version and no other,
so the version axis has exactly one value and `scripts/e2e-run-one.sh` exits
non-zero on any other version under `LOADER=babric` — and on `b1.7.3` under any
other loader. Both directions are asserted.

| Minecraft | Jar | Java floor | Tier 1 JVMs | Tier 2 JVMs |
|---|---|---|---|---|
| `b1.7.3` | `babric` | 21 | 21 | — |

1 version, 1 Tier 1 pair, 0 Tier 2 and 0 Tier 3. Regenerate the row with
`scripts/e2e-run-one.sh --print-routing b1.7.3`, which prints `BABRIC 21`.

The band is single-version: `declared`, `sampled` and `deep` are the same
one-element list, so the `pull_request` grid and the deep sweep boot the
identical leg and `deep + excluded == declared` holds trivially. That is the
intended shape for a Tier 1 single-version band, not a missing entry —
`tools/gen_matrix_test.go` asserts it directly. Confirm it with
`cd tools && REPO_ROOT=.. go run . gen-matrix --coverage | grep babric`, which
prints three lines and no `excluded`.

**This is the only loader where the mod hooks something other than a Brigadier
dispatcher**, because Beta 1.7.3 has no Brigadier. The two seams are
`ServerPlayNetworkHandler#handleCommand(String)` for player-typed commands and
`ServerCommandHandler#executeCommand(Command)` for the console and op path.

### The measurement

Job `e2e b1.7.3 java 21 (babric) / b1.7.3` (job id `97011719849`) in run
**32564565629**, verbatim:

```
[e2e] Assertion results:
  [PASS] mod loaded (Loading CommandsSpy)
  [PASS] mixin applied (no missing-target report)
  [PASS] console command logged
  [PASS] non-existing command logged
  [PASS] b1.7.3 has no RCON, as expected (asserted absent, not skipped)
  [PASS] loader version pinned: Beta 1.7.3 on Fabric Loader 0.19.3 (upstream, not the frozen babric fork)
  [PASS] config/commands-spy.json existed at boot, before any command ran
  [PASS] config/commands-spy.json auto-created with the documented initial schema
  [PASS] logArguments=false (default): 'say e2e-args-probe' logged as bare 'say'
  [PASS] player command logged as [Player: e2e_player1] me
  [PASS] cross-check: 0 'Player: e2e_player2' lines (silent player never attributed)
E2E b1.7.3 PASS
```

and the log lines behind it, from the same job:

```
2026-08-22 09:24:02 [INFO] Done (15009338025ns)! For help, type "help" or "?"
[09:24:02] [Server thread/INFO]: [CommandsSpy] [CONSOLE] list
[09:24:05] [Server thread/INFO]: [CommandsSpy] [CONSOLE] notacommand
[09:24:07] [Server thread/INFO]: [CommandsSpy] [CONSOLE] say
[09:24:14] [Server thread/INFO]: [CommandsSpy] [Player: e2e_player1] me
```

Both log formats are visible there in four lines: the vanilla server writes
`YYYY-MM-DD HH:MM:SS [INFO]` and the loader writes log4j's
`[HH:MM:SS] [Server thread/INFO]`, in the same file. The ready line is
nanoseconds, not seconds — a matcher written as `Done \([\d.]+s\)!` never fires
here.

### What this row does not cover

Five limits. None is a caveat about the mod; each is a property of Beta 1.7.3 or
of how its bytes are distributed, and each changes what a downstream consumer of
the log can assume.

**1. No RCON, structurally.** RCON postdates b1.7.3: there is no `enable-rcon`
key and no listener to enable. The assertion is not skipped — it is inverted.
The leg asserts RCON's *absence*, checking that no `rcon.*` key appears in the
properties file the server rewrites at boot and that nothing answers on the RCON
port, and fails as `babric-rcon-appeared-update-docs` if either changes. That is
the `[PASS] b1.7.3 has no RCON, as expected (asserted absent, not skipped)` line
above, and it is a proven-absence row of the same shape as the two
[refusal rows](#refused-by-assertion): a positive claim that can go red, not a
gap in the table.

**2. The command surface is thin, and that is the game, not the mod.** On a
*vanilla* b1.7.3 server the player seam fires only for `/me`, `/tell`, `/kill`
and the op set — that is the whole player-reachable command list of the era.
Mod-added commands are logged **if and only if** the adding mod dispatches after
`ServerPlayNetworkHandler#handleCommand`. RetroCommands, StationAPI mods and BTA
all do, so their commands are seen. A mod that registers by another route is
not. That is the ceiling, and no configuration lifts it: there is no registry to
enumerate on this version, only a seam to sit in front of.

**3. No UUIDs.** Attribution is `player.name`, a plain `String` — b1.7.3 has no
player UUIDs at all. Anything downstream that assumes stable identity across a
rename does not hold on this row. `[Player: e2e_player1]` is a name, and names
are reusable.

**4. The console source name is `CONSOLE`, not `Server`.** Every other loader on
this page logs `[CommandsSpy] [Server] list`; Babric logs
`[CommandsSpy] [CONSOLE] list`. The token is the game's own
`CommandOutput.getName()`, not the mod's — b1.7.3 vanilla prints
`CONSOLE: Stopping the server..` for the same reason — and it reaches the log
through the untouched shared core. The consequence is practical: **a log-grepping
consumer written against `[Server]` silently matches nothing on this loader.**
Not fewer lines, no error — zero matches, which reads exactly like a quiet
server. The harness hit this itself: ten hardcoded `[Server]` literals in
`scripts/e2e-entrypoint.sh` had to be parameterised, and several of the greps
were single-quoted, so the substitution would not have expanded and the
assertion would have silently never matched.

**5. The server jar is not Mojang-signed, and no Mojang b1.7.3 server jar
exists.** Mojang publishes no b1.7.3 server download at all — the
`version_manifest_v2` entry for `b1.7.3` carries a `client` key and no `server`
key. Check it:

```
curl -s https://piston-meta.mojang.com/v1/packages/44f6969326bd45aa00dcd3c4ca3a7c05ebb24c04/b1.7.3.json \
  | jq '.downloads | keys'     # ["client"]
```

(that URL is the one `version_manifest_v2.json` gives for `b1.7.3`.) The harness fetches a hash-pinned jar from `files.betacraft.uk`, a single
community mirror: size `503100`, sha256
`033a127e4a25a60b038f15369c89305a3d53752242a1cff11ae964954e79ba4d`, verified
after install, with the leg failing as `babric-server-jar-hash-mismatch` on any
other bytes. **Every other row on this page boots a Mojang-published server.**
Stated in advance rather than discovered later: **if that mirror disappears,
this row drops tier** — the hash makes the failure loud, but no hash conjures
bytes nobody hosts. There is no second source to fall back to.

### Demand, and why no population figure appears here

**No server-count telemetry covers Babric.** bStats plugin id 1 is the
Bukkit/Spigot/Paper metrics service and structurally cannot observe a Babric
server, so any share-of-servers figure derived from it measures the instrument
and not the population. This page does not publish one.

What is measurable is distribution, not population, and it is a different claim:

| Signal | Value | Regenerate |
|---|---|---|
| Modrinth projects tagged `babric` | 223 | `curl -s 'https://api.modrinth.com/v2/search?facets=%5B%5B%22categories:babric%22%5D%5D&limit=1' \| jq .total_hits` |
| …of those, `server_side: required` | 136 | same, adding the `["server_side:required"]` facet |
| StationAPI downloads | 57,391 | `curl -s https://api.modrinth.com/v2/project/stationapi \| jq .downloads` |
| RetroCommands downloads | 15,206 | `curl -s https://api.modrinth.com/v2/project/retrocommands \| jq .downloads` |
| RetroCommands 0.7.5, babric jar vs ornithe jar | 202 vs 32 | per-version download counts on that project's Modrinth page |

Measured 2026-08-22; these are live counters and will move. They say the
ecosystem exists and skews server-side; they say nothing about how many servers
run. Why the mod builds against Ornithe and ships a Babric artifact — the 202
vs 32 split is the short answer — is on
[Loader Popularity For Servers](Loader-Popularity-For-Servers#babric-the-live-path-is-ornithe).

## Coverage percentages across loaders are not comparable

| Loader | Booted | Declared | Ratio |
|---|---|---|---|
| Fabric / Quilt | 27 | 46 | 59% |
| Forge | 30 | 45 | 67% |
| NeoForge | 6 | 21 | 29% |
| Babric | 1 | 1 | 100% |

Babric's 100% is the clearest illustration of why the column does not compare.
It is not the best-covered loader; it is the one whose declared range contains a
single version, so there is nothing a sample could omit. Exhaustive coverage of
one version is a smaller claim than 59% of forty-six, not a larger one.

Fabric and Quilt still share a row because `1.14`, the one version they do not
share, is deep-only — on the pull-request sample the two are still identical.
On `workflow_dispatch` they are not: 39 versions to Quilt's 38.

Reading those three numbers against each other is a mistake. The legs are
chosen on different arguments, and `tools/gen_matrix.go` states each one:

- **Forge `legacy`, `mc116` and `eventbus7` boot every measured version, not
  just the band edges**, because cross-major stability *is* the claim being
  proven — SRG member-id stability across Forge majors 37–49 for `legacy`,
  across 28/31/32/33/34/36 for `mc116`, and EventBus-7 registration across
  majors 56–65 for `eventbus7`. A floor-and-ceiling pair would not exercise it.
  Forge `modern` boots its two edges (`1.20.6`, `1.21.5`) plus `1.21.1` on
  every event, and the deep sweep boots the band's interior as well. As a
  mapping-regime probe the edges alone would do, because the mapping regime and
  EventBus generation are uniform inside the band — `1.21.1` is there for a
  different reason, that it is the line real servers run.
- **NeoForge boots the band edges plus the three Java floors NeoForge itself
  changes at** (17 to line 20.4, 21 through 21.11, 25 on 26.x), plus `1.21.1` as
  the modpack-dominant interior line, which it also boots one JVM up as its
  single forward-JVM row. `gen_matrix.go` states explicitly that
  these legs are *not* a cross-major stability proof, "because there is no
  second jar whose overlap could drift". There is only ever one jar; nothing can
  disagree with anything.
- **Fabric/Quilt** sample each band and then widen the JVM axis, which is where
  the entire Tier 2 population comes from.

A low NeoForge ratio therefore reflects that the thing needing proof is smaller,
not that less of it was proved.

`26.1.1` and `26.1.2` are a visible consequence: Tier 1 on Forge, Tier 3 on
Fabric and Quilt. [The Makefile's default version list](#the-makefiles-default-version-list)
records why the Fabric default list stops at `26.1` and `26.2`. On NeoForge the two
split *since the deep sweep*: `26.1.2` is booted, `26.1.1` stays excluded
because its newest NeoForge build is `26.1.1.15-beta`.

## Not supported

Two distinct states, which this page keeps apart.

### Refused, by assertion

A real e2e leg boots the version and asserts that the loader **rejects** the
mod. This is proven behaviour, not an absence. The two Fabric/Quilt legs hand
the server the jar an operator would actually install; the Forge leg cannot,
because no bootable Minecraft version sits in a Forge hole, so it puts the
mismatch on the other axis and hands `1.21.6` the `modern` jar instead — see
[below](#uncovered-and-unbootable-by-construction).

| Loader | Minecraft | Job (in run 32489871115 unless noted) | Verdict |
|---|---|---|---|
| Fabric | `1.19` | `e2e out-of-range refusal (fabric) / 1.19` | `E2E 1.19 PASS fabric-out-of-range-refused-as-expected` |
| Quilt | `1.19` | `e2e out-of-range refusal (quilt) / 1.19` | `E2E 1.19 PASS fabric-out-of-range-refused-as-expected` |
| Forge | `1.21.6`, handed the `modern` jar | `e2e out-of-range refusal (forge)` — *added by #56, after that run* | asserts the `modern` jar's `<1.21.6` ceiling: *Mod commandsspy requires minecraft 1.20.6 or above, and below 1.21.6* |

`1.19.0` falls in the crack between `minecraft_range_114` (`>=1.14 <1.19`) and
`minecraft_range_1192` (`>=1.19.1 <1.20.3`) in `gradle.properties`.
`scripts/e2e-run-one.sh --print-routing 1.19` exits 2 with the reason;
`--print-fabric-routing 1.19` prints `1192 1`, the `1` being the
expect-refused flag. Why the boundary sits there:
[Loader Coverage Gaps](Loader-Coverage-Gaps).

### Uncovered, and unbootable by construction

Forge declares no support at `1.17` or `1.20.5` — both sit outside all four
`minecraft_range_*` keys in `forge/gradle.properties`, between the `mc116`
ceiling and the `legacy` floor, and between the `legacy` ceiling and the
`modern` floor. The refusal guard for them is implemented:

```
scripts/e2e-run-one.sh --print-forge-routing 1.17     # -> legacy 1
scripts/e2e-run-one.sh --print-forge-routing 1.20.5   # -> modern 1
```

The trailing `1` is `FORGE_EXPECT_REFUSED`, and `scripts/e2e-entrypoint.sh`
honours it. **Neither version can carry a boot leg**, and that is not a gap in
the grid: Forge published no server build for either, which is *why* the holes
are there, so a leg would die at `no-forge-build-for-version` before a container
started rather than pass. By construction no bootable Minecraft version lies in
any Forge hole.

Issue [#56](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/56),
which found the guard dead, closed by asserting the same proposition on the
other axis: hand a version Forge *does* publish for to
the wrong band's jar. Only one pairing isolates the Minecraft range, because
every band's `loader_range` mirrors its `minecraft_range` and FML otherwise
rejects on the language provider without ever reading the Minecraft dependency;
`modern`'s `loader_range` is `[50,)`, unbounded above, so on `1.21.6` its
`<1.21.6` ceiling is the only thing left to refuse. That is the
`e2e out-of-range refusal (forge)` leg in the table above. The offline half —
both holes and all four declared ranges, read straight out of
`forge/gradle.properties` — is in `scripts/test-jar-routing.sh` and fails in
`contracts` before anything is built.

Two further Forge versions trip the expect-refused flag and are **not** refusal
candidates, which is a distinction worth keeping because the flag's name invites
the opposite reading. #56 declined to give either a leg for that reason, and
they stay in [Tier 3](#tier-3--declared-but-never-booted) with the reasons the
coverage table now records:

- `1.14` — `--print-forge-routing 1.14` returns `mc116 1`, because
  `FORGE_KNOWN_GOOD_MC116` lists `1.14.4` but not plain `1.14`. The real reason
  it cannot run is that Forge published no build for it at all.
- `1.19` — does not reach the Forge routing table at all. The shared era gate in
  `scripts/e2e-run-one.sh` rejects it first, and the escape hatch is
  `FABRIC_EXPECT_REFUSED=1` — a `FABRIC_`-prefixed variable — even under
  `LOADER=forge`. With it set, `--print-forge-routing 1.19` resolves to
  `legacy 1`. Forge itself publishes `41.1.0` for `1.19` and would load the mod.

### Below a loader's floor

- **NeoForge below `1.20.2`** — `net.neoforged:neoforge` starts at
  `20.2.12-beta`. `--print-neo-routing 1.17` prints `unsupported 0`.
- **Forge below `1.14`** — `1.13.2` is below the harness's own floor, so no
  sub-floor refusal guard exists on that side.
- **Babric anywhere but `b1.7.3`** — not a floor and not a ceiling but a point.
  Babric exists for Beta 1.7.3 and no other version, so there is no interval to
  be inside or outside of. `scripts/e2e-run-one.sh` exits non-zero for
  `LOADER=babric` with any other version, and for `b1.7.3` under any other
  loader; `scripts/test-jar-routing.sh` asserts both directions offline. See
  [Loader Coverage Gaps](Loader-Coverage-Gaps#why-each-boundary-exists).

## Tier 3 — declared but never booted

Versions inside a loader's declared metadata range that **no CI event boots**.

At `858714e` this was 68 pairs, and it was not "proven only by a full run":
running the full grid moved none of them, because the `workflow_dispatch` grid
added Java versions to Minecraft versions already booted and its Minecraft axis
was identical to the pull-request grid's, 36 versions either way. That was the
finding of issue
[#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59).

*Since the deep sweep* the two axes differ, and 17 pairs remain — 15 of them
written down before any sweep ran, and two found by the first sweep that did.
Run 32516478415 failed a single leg, `E2E 1.21.2 java21 FAIL
no-forge-build-for-version`: Forge has published nothing for `1.21.2`, the
promotions feed going `52.1.16` (1.21.1) straight to `53.1.12` (1.21.3).
`--print-forge-routing 1.21.2` answers `modern 0`, because routing says which
jar *would* serve a version, not whether a server exists to install it — only
the network knows the second, and only booting the range makes the call. The
invariant held throughout; it simply had `1.21.2` on the wrong side of it, which
is the sampling rule doing its job rather than failing at it. Third instance of
the same class, after Forge `1.17`/`1.20.5` and `1.14`/`1.16`.

The same run found the second: Quilt `1.14`, which Quilt Loader publishes no
build for. Both are the same shape — a version the repository names, inside a
declared range, that no loader build exists to install — and neither is
discoverable offline, because only the loader's version feed knows. The sweep
also hit two legs that were merely *slow*: `1.18` and `1.18.1` ran past the
harness's 180s boot budget, because Caves & Cliffs Part II replaced the world
generator and first boot generates more. They get 420s in
[#70](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/70) and stay in the grid. Too slow to boot has never been an
exclusion reason on this page and now never needs to be.

Run the check yourself:

```
cd tools
for ev in pull_request workflow_dispatch; do
  REPO_ROOT=.. EVENT_NAME=$ev go run . gen-matrix \
    | grep -oE '\["[^]]*\]' | tr -d '[]"' | tr ',' '\n' | sort -u > /tmp/$ev.txt
done
wc -l < /tmp/pull_request.txt      # 36
wc -l < /tmp/workflow_dispatch.txt # 41
diff /tmp/pull_request.txt /tmp/workflow_dispatch.txt
```

That flat comparison understates the change, because it is loader-blind: a
version already booted on Fabric does not appear as new when the deep sweep adds
it on Forge. Per loader, the deep sweep takes Fabric and Quilt from 27 booted
in-range versions to 39 (38 on Quilt, which cannot boot `1.14`), Forge from 30
to 36, and NeoForge from 6 to 13.

Support for a remaining Tier 3 version rests on the jar's declared range plus
the band-interior uniformity argument, not on a measurement — but it now also
rests on a written reason, and on a check that fails if the reason goes stale.

### The denominator, settled

"Declared range" has two defensible readings, and until #59 closed, nothing in
the repository settled which one a coverage count should use.

| Reading | What it counts |
|---|---|
| **A — every Mojang release in the interval** | The loader's own resolver will offer a jar declaring `>=1.14 <1.19` to a `1.14.2` server whether or not any file in this repository names `1.14.2`. |
| **B — every release this repository names** | A finite, diffable set: the band lists in `tools/gen_matrix.go`, the `EXPECTED` table and `BOUNDARY_EXTRAS` in `scripts/test-jar-routing.sh`, the Makefile's default `VERSIONS`, and the literal legs in `.github/workflows/ci.yml`. |

**The repository has chosen B as the denominator, with A as an admission
rule**, and this section is where it is written down — it took the definition
over from the repo's `docs/version-matrix.md`, which PR #71 deleted.
The reasoning: a denominator that grows when Mojang publishes a jar, with no
commit in the repository, cannot be asserted offline — the `contracts` job takes
no network — cannot be reviewed in a diff, and decays on its own. Reading A does
not disappear; it decides which versions *earn a name*. A version is admitted
when it is an era boundary (mappings, the RCON source name, the `/list` form, a
Java floor, an EventBus generation) or when a new Mojang release lands inside an
open-ended interval and becomes a band's new ceiling. That is a review habit,
not a check.

The standing invariant is a check: **every version this repository names must be
booted by some CI leg on some event, or carry a written waiver.**
`scripts/test-jar-routing.sh` asserts it, and two versions are waived — `1.19`
and `1.19.0`, which no declared range covers. When that assertion was first
written it failed on `1.16` and `1.19.1`: both are era-boundary probes in the
`EXPECTED` table, both were booted by nothing. `1.16` is now in the `mc114`
band's declared range and deep list, and `1.19.1` in `mc1192`'s.

Under both readings, the counts *since the deep sweep*:

| Reading | Fabric | Quilt | Forge | NeoForge | Babric | Total uncovered |
|---|---|---|---|---|---|---|
| **A — every Mojang release in the interval** | 46 → **7** | 46 → **8** | 45 → **9** | 21 → **8** | 1 → **0** | **32** |
| **B — every release this repository names** (normative) | 41 → **2** | 41 → **3** | 40 → **4** | 21 → **8** | 1 → **0** | **17** |

Babric is the one loader where the two readings cannot diverge: the interval
holds one release and the repository names it, so A and B are the same set of
one and the column is 0 under both. It moves neither total.

The two differ by five versions, the same five for Fabric, Quilt and Forge:
`1.14.1` `1.14.2` `1.14.3` `1.15` `1.15.1`. They are real Mojang releases inside
`>=1.14 <1.19` and `[1.14,1.17)` that the repository names nowhere. (`1.16` was
the sixth until the deep sweep booted it on Fabric and Quilt; Forge excludes it
by name, because `FORGE_KNOWN_GOOD_MC116` does not list it and
`--print-forge-routing 1.16` reports a refusal.) NeoForge is 8 under both
readings — its range starts at `1.20.2`, above the disputed span.

### The versions

| Loader | Count | Versions | Why not booted |
|---|---|---|---|
| Fabric / Quilt | 2 each | `26.1.1` `26.1.2` | 26.x mapping breaks land on the minor boundaries, not the patch releases, and each extra version costs a full server download. Forge boots both, so a patch-level break would still surface there. |
| Quilt | 1 | `1.14` | **Quilt Loader never published a build.** `meta.quiltmc.org/v3/versions/game` lists `1.14.4` and not plain `1.14`, so the installer emits no `quilt-server-launch.jar` and the leg dies at `Unable to access jarfile` before a server exists. Same class as the three Forge rows below — the loader project shipped nothing — but it is the only one that splits two loaders sharing a jar, so it lives in a fabric-only grid row (`mc114_java8_fabric`) rather than a band exclusion. Fabric boots `1.14` in the same run. |
| Forge | 3 | `1.14` `1.16` `1.21.2` | **Forge never published a build.** The promotions feed goes 1.13.2 → 1.14.2, 1.15 → 1.16.1, and 52.1.16 (1.21.1) → 53.1.12 (1.21.3) with nothing for 1.21.2 — so there is nothing to install: unbootable permanently, not merely unproven. The Fabric bands boot `1.16` and `1.21.2` themselves, so the `1.15.2`\|`1.16` RCON-name edge and the 1.21.2 release are still proven, on the loader whose jar declares them. |
| Forge | 1 | `1.19` | **Bootable, gated by this harness.** Forge publishes `41.1.0` on both channels and would load the mod. What stops it is the shared era-routing gate in `scripts/e2e-run-one.sh`, which rejects `1.19` before any loader routing runs because the *Fabric* `mc1192` jar's floor is `1.19.1`. The only way past is `FABRIC_EXPECT_REFUSED=1` — the wrong flag to set on a leg whose point is Forge coverage. |
| NeoForge | 8 | `1.20.3` `1.20.5` `1.21.2` `1.21.6` `1.21.7` `1.21.9` `26.1` `26.1.1` | The newest NeoForge build for each of these lines is a `*-beta`. Booting them would make a green CI run depend on prerelease loader code. |
| *(Reading A only)* Fabric / Quilt / Forge | 5 each | `1.14.1` `1.14.2` `1.14.3` `1.15` `1.15.1` | Named nowhere in the repository, so outside the normative denominator. Admissible under the rule above if one turns out to be an era boundary. |

Three different situations reach `excluded`, and the reason has to say which,
because they age differently. A version the loader **refuses**, or this harness
**gates**, can be re-probed offline. A version the loader project **never
published a build for** cannot: `scripts/e2e-run-one.sh` learns that from the
Forge promotions feed at run time, and the `contracts` job makes no network
calls — pinning a copy in the repository would be a network fact in an offline
costume. A **judgement call** like the `26.x` mappings skip has no executable
form at all.

Worth knowing when reading the harness: `FORGE_EXPECT_REFUSED` is raised by
absence from the hand-maintained `FORGE_KNOWN_GOOD_*` lists, so it witnesses
*"CI has not measured this"*, not *"the loader will refuse this"*. It is a fine
signal with a misleading name, and the coverage table's reason — not the flag —
is where the actual cause is recorded.

Every row above is an `excluded` entry in the coverage table in
`tools/gen_matrix.go`, and none of them is prose any more:

- `tools/gen_matrix_test.go` asserts `deep + excluded == declared` for every
  band, so a declared version cannot be silently dropped — it can only leave the
  grid by acquiring a reason.
- `scripts/test-jar-routing.sh` reads the table back with
  `go run . gen-matrix --coverage` and **re-probes every claim it can**: each
  excluded NeoForge line must still resolve to a beta build, and each excluded
  Forge version that is not marked *no build published* must still be
  unbootable. The day NeoForge promotes `21.9.16-beta`, the `contracts` job
  fails instead of the exclusion quietly outliving its reason.

The exclusions with no executable probe are the Fabric-side `26.1.1`/`26.1.2`
skip and the three never-published Forge versions. The test asserts the reason
is present; nothing offline can assert it is still true, and for the Forge three
only the promotions feed could — which is how `1.21.2` got in: the first deep
sweep made the network call for us.

The declared ranges the enumeration runs over:

| Loader | Property file | Keys |
|---|---|---|
| Fabric / Quilt | `gradle.properties` | `minecraft_range_114` `>=1.14 <1.19`, `minecraft_range_1192` `>=1.19.1 <1.20.3`, `minecraft_range_121` `>=1.20.3 <1.22`, `minecraft_range_26` `>=26.1 <26.3` |
| Forge | `forge/gradle.properties` | `minecraft_range_mc116` `[1.14,1.17)`, `minecraft_range_legacy` `[1.17.1,1.20.5)`, `minecraft_range_modern` `[1.20.6,1.21.6)`, `minecraft_range_eventbus7` `[1.21.6,26.3)` |
| NeoForge | `neoforge/gradle.properties` | `minecraft_range_neo_all` `[1.20.2,26.3)` |
| Babric | `babric/gradle.properties` | `minecraft_range_babric` `1.0.0-beta.7.3` — an exact version, not an interval, so there is nothing to enumerate. `java_range_babric` is `21`, `loader_version_babric` is `0.19.3` |

To regenerate: `cd tools && REPO_ROOT=.. go run . gen-matrix --coverage` prints
the table as `band<TAB>state<TAB>version<TAB>reason`, with one `declared`,
`sampled`, `deep` or `excluded` line per version.

### Some Tier 3 versions are demonstrably installable

This rules out "that version probably cannot run a server" as an explanation for
the remaining 17:

| Version(s) | Booted by | Not booted by |
|---|---|---|
| `26.1.1`, `26.1.2` | Forge (`forge_eventbus7_java25`), and NeoForge boots `26.1.2` since the deep sweep | Fabric, Quilt |
| `1.16.1` – `1.16.4` | Forge (`forge_mc116_java8`), and Fabric/Quilt since the deep sweep | — |

Any Tier 3 version can still be run by hand:

```
make e2e VERSIONS="26.1.1 26.1.2" LOADER=fabric
make e2e VERSIONS="1.21.9" LOADER=neoforge
```

## Java floors

A Minecraft version has a Java **floor**, not a pin: compatibility with newer
JVMs is asserted by the grid above, not assumed. One band is the exception,
and it is a *ceiling*, not a floor: Forge `modern` (`[1.20.6,1.21.6)`) boots
on Java 21 and nothing above it — see
[Forge `modern` is Java 21 only](#forge-modern-is-java-21-only). The e2e
harness refuses a higher JVM there outright, with the verdict
`above-java-ceiling-21`, rather than letting it fail as a boot timeout;
`scripts/test-jar-routing.sh` asserts that refusal by running the harness.
The floor table's single
executable home is the `case` statement in `scripts/e2e-run-one.sh` (query it
with `--print-java <version>`); `tools/floors_test.go` pins it against drift.

| MC range | e2e floor JVM | Note |
|---|---|---|
| `b1.7.3` (Babric only) | 21 | Not a continuation of the table below — a separate axis. The game is fifteen years older than every other row and would run on Java 6; the floor is 21 because the *jar* is Java 21 bytecode and the loader is upstream Fabric Loader `0.19.3`. `--print-java b1.7.3` returns `21`. Declared `java_range` is exactly `21`, with no forward-JVM row: Java 25 was never measured on this platform, so nothing here claims it |
| 1.14–1.16.x | 8 | |
| 1.17.x | 17 | historical floor is 16, but no Temurin 16 JRE image exists; the jar's own `java >=8` guard still admits Java 16 operators |
| 1.18–1.20.2 | 17 | |
| 1.20.3–1.21.x | 21 | 1.20.3/1.20.4's vanilla floor is 17, but they run the mc121 jar, which is Java 21 bytecode |
| 26.x | 25 | |

Java 11 is supported for manual override runs only
(`make e2e VERSIONS=... JAVA=11`) and never appears in a default matrix.

The `mixin_compat_*` values in `gradle.properties` are templated into
`commandsspy.mixins.json` and must not exceed the era's runtime JRE: a
`JAVA_21` compatibility level on a Java 17 JVM fails mixin bootstrap.

Which floors get the alpine base image vs. jammy, and why:
[docs/ci.md](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/blob/main/docs/ci.md) → e2e server images. The Forge jars route on their
own bytecode floors instead, which is why the Forge table above has a separate
column for it.

## Loader floors

The loader's own minimum version, per era jar — a different axis from the Java
floor and from the Minecraft range:

- mc121 / mc1192: Fabric Loader >=0.16.5.
- mc26: >=0.19.3, the verified line for unobfuscated 26.x.
- mc114: deliberately a high floor (>=0.19.3), the line verified to serve
  working server launchers all the way down to 1.14.4. Do not lower it.
- babric: Fabric Loader `0.19.3`, and this one is **pinned, not a floor**. Two
  different loader lineages can load the same artifact — upstream
  `net.fabricmc:fabric-loader` and the frozen `0.15.6-babric.2` babric fork — so
  the e2e leg asserts the banner
  `Loading Minecraft Beta 1.7.3 with Fabric Loader 0.19.3` and fails as
  `babric-loader-version-drift` otherwise. Upstream `0.19.3` is what both
  `meta.babric.glass-launcher.net/v2/versions/loader` and an Ornithe install
  actually serve. Without the pin, toolchain drift onto the frozen fork would
  turn a green leg into a passing test of something other than what was
  intended.
- All four Fabric/Quilt eras declare the same Quilt Loader floor, `>=0.30.0`, and the same
  Java floor as their Fabric counterpart — Quilt Loader imposes no additional
  JVM floor at any era.

Quilt Loader's Fabric-compatibility layer will load a jar carrying only a
`fabric.mod.json` — which is why this mod ran on Quilt before it shipped any
Quilt metadata. But once a `quilt.mod.json` is present in the jar, that file
takes precedence and Quilt ignores the jar's `fabric.mod.json`; Fabric Loader
ignores `quilt.mod.json` entirely. This project ships both in the same jar, so
on Quilt the metadata actually in force — declared ranges and entrypoint alike —
is `quilt.mod.json`'s, and an accurate Quilt platform badge is a consequence of
that rather than the reason for it.

NeoForge is another value of the same `LOADER` axis, and since the band jar
covers 1.20.2–26.2 it is orthogonal to the version list from 1.20.2 up — but no
further: NeoForge publishes nothing below 1.20.2, so every earlier version under
`LOADER=neoforge` is an explicit `neoforge-unsupported-version` failure rather
than a jar that cannot load. Which loader build each Minecraft version installs
comes from the routing table in `scripts/e2e-run-one.sh`, not from
`neoforge/gradle.properties`, which pins only the band's compile anchor and
metadata ranges. See also
[docs/e2e-harness.md](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/blob/main/docs/e2e-harness.md) → "Quilt server install".

## The Makefile's default version list

`make e2e` with no `VERSIONS` runs a smaller sample again than CI's — the one a
developer pays for locally. It is the fourth of the four places a version
[earns a name](#the-denominator-settled):

- **T0 band** (1.20.3–1.20.6) and every 1.21.x release: exhaustive — the band
  is its boundaries.
- **26.x**: `26.1` and `26.2` only. `26.1.1`/`26.1.2` are excluded: mapping
  breaks land on minor boundaries and each extra version costs a full server
  download. Suspect a 26.x patch? `make e2e VERSIONS="26.1 26.1.1 26.1.2 26.2"`.
- **mc1192 band**: `1.19.2`, `1.19.4`, `1.20.1`, `1.20.2` — both ends of the
  1.19 line, the most-run legacy version, and the 1.20.2/1.20.3 boundary. The
  rest: `make e2e VERSIONS="1.19.1 1.19.3 1.20"`.
- **mc114 band**: `1.16.5`, `1.17.1`, `1.18.2`. `1.14.4`/`1.15.2` ride the
  identical jar; their one distinguishing property is the older `Recon` RCON
  spelling. Suspect the bottom of the range?
  `make e2e VERSIONS="1.14.4 1.15.2"`.

This list is not the CI sample and does not have to match it — CI's is in the
coverage table in `tools/gen_matrix.go`, and is what every count on this page is
measured against.

## Known limits of this evidence

Each of these is a real hole in what the tables above prove, not a caveat about
the mod. Rows marked *closed by* were holes when the previous revision of this
page was written and are not any more; they stay listed so a reader who saw them
open can see what happened. **No limit on this list has an open issue any
more.** The first row is a standing upstream constraint rather than pending
work: it is permanent until MinecraftForge changes something, and nothing in
this repository can close it.

| Limit | Effect | Tracked |
|---|---|---|
| **Forge `modern` (1.20.6–1.21.5) is Java 21 only** | Zero forward-JVM headroom: `net.minecraftforge.bootstrap` 2.1.7 cannot resolve modules on Java 24+, measured boot-failed on both 25 and 26. Run that band on Java 21. The `eventbus7` band (26.x) boots Java 26 fine | [#66](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/66) — closed as documented; the constraint itself is permanent |
| **The Babric row depends on one community mirror** | `files.betacraft.uk` is the only host of a b1.7.3 server jar; Mojang publishes none. The harness pins size and sha256 and fails loudly on any other bytes, but if that mirror goes away the leg cannot run at all and this row drops tier. Every other row on this page boots a Mojang-published server. Stated in advance, not discovered later | — permanent unless someone publishes a second source |
| **Babric has no config-behaviours leg** | Its standard leg proves the stock config — created at boot, matching the documented initial schema, `logArguments=false` logging the bare name. A seeded, non-stock config has never been booted on this loader. The other four loaders each have that leg | — |
| **Babric's command surface is bounded by the game** | The player seam sees `/me`, `/tell`, `/kill` and the op set on a vanilla server, plus any mod that dispatches after `handleCommand`. A mod registering by another route is invisible, and no configuration changes that. Not a defect and not fixable — b1.7.3 has no command registry to enumerate | — |
| Tier 2 is not re-proven per PR | 94 pairs *(since the deep sweep)* can regress silently until the next manual dispatch run — and the 36 the deep sweep added have not been proven by a green one yet | — |
| Forge `1.21.1` had only a config-behaviours leg | It now has a standard `modern` band leg on every event as well | closed by [#57](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/57) |
| The Forge out-of-range refusal guard was never exercised | It runs on every non-`push` event, on the one bootable pairing that isolates a Minecraft range — `1.21.6` handed the `modern` jar. `1.17` and `1.20.5` remain unbootable, because Forge published nothing there | closed by [#56](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/56) |
| Forge and NeoForge had no forward-JVM coverage rows | Each has one now, `forge_java26` and `neo_fwd_java25`; NeoForge `1.21.1` on Java 25 has been booted and passed | closed by [#58](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/58) |
| Tier 3 is 17 (loader, version) pairs booted by no CI event | Down from 68 at `858714e`. Support there is argued from declared ranges, not measured — but each of the 17 carries a written reason, and every part of that reason an offline job can check, `contracts` checks: the beta NeoForge builds and the unbootable Forge versions are re-probed, and Quilt `1.14`'s grid consequence is asserted. What no offline job can check is the upstream fact itself — whether a loader has published a build is a network call, and `contracts` makes none | closed by [#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59) |
| The coverage denominator is now decided | Every release the repository names, with Mojang's release list as an admission rule; recorded in [The denominator, settled](#the-denominator-settled) above | closed by [#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59) |
| This wiki is a separate git repo with no CI | Nothing can fail when a number here drifts from the code — this page has drifted before and did again between `858714e` and `8dd09ec` | raised in [#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59), not fixed |

### The config-behaviours leg

Four legs in `ci.yml`, one per loader, all pinned at or above `1.18`:
Fabric/Quilt on `1.21.11`, Forge and NeoForge on `1.21.1`. Each seeds
`config/commands-spy.json` before boot and swaps in its own four-assertion set,
because the default assertions all assume the stock config and would be wrong
against a seeded one. `E2E_CONFIG_VARIANT=1` in `scripts/e2e-entrypoint.sh` is
the switch. Babric has **no** config-behaviours leg; what is proven there is
narrower, and worth saying rather than leaving to be inferred. Its standard leg
asserts the stock-config behaviours directly, including that
`config/commands-spy.json` exists at boot and matches the documented initial
schema — but a **seeded, non-stock** config has never been exercised on Babric.
On all four loaders that have the leg, it is now *additional* to a standard leg
at the same version; on Forge it was the only leg until
[#57](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/57).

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

Full analysis: [Version Boundaries and Root Causes → Quilt: the pre-1.18 entrypoint gap](Version-Boundaries-And-Root-Causes#quilt-the-pre-118-entrypoint-gap).
The unfiled upstream bug report: [docs/quilt-entrypoint-gap-upstream.md](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/blob/main/docs/quilt-entrypoint-gap-upstream.md).

## Regenerating this page

| To reproduce | Run |
|---|---|
| Which jar and Java floor a version routes to (Fabric/Quilt) | `scripts/e2e-run-one.sh --print-routing <version>` |
| The Java floor alone | `scripts/e2e-run-one.sh --print-java <version>` |
| The Fabric/Quilt refusal flag | `scripts/e2e-run-one.sh --print-fabric-routing <version>` |
| The Forge band and refusal flag | `scripts/e2e-run-one.sh --print-forge-routing <version>` |
| The NeoForge build and its Java floor | `scripts/e2e-run-one.sh --print-neo-routing <version>` |
| The whole grid for either event | `cd tools && REPO_ROOT=.. EVENT_NAME=<pull_request\|workflow_dispatch> go run . gen-matrix` |
| The Babric band's coverage table | `cd tools && REPO_ROOT=.. go run . gen-matrix --coverage \| grep babric` |
| One leg locally | `make e2e VERSIONS="<version>" LOADER=<fabric\|quilt\|forge\|neoforge>`, or `make e2e VERSIONS=b1.7.3 LOADER=babric` |
| A fresh full measurement | dispatch the `CI` workflow manually; `gh run view <id> --json jobs` yields the job names cited here |

Every jar, floor and band in the tables above was cross-checked against these
commands at `858714e` before publication, with zero mismatches against
`proven.csv`. The Babric row and every count it moved were recomputed the same
way against run 32564565629's tree: `gen-matrix` was run for both events and the
`GATED_PAIRS` / `TOTAL_JOBS` figures read off its output, not projected from the
change, and `--print-routing b1.7.3` was run for the jar and floor.

### Why this page lists commands rather than asking to be trusted

This wiki is a **separate git repository with no CI attached**. Nothing here is
built, tested or linted; no check can fail when a number on this page drifts
away from the code it describes. That is not hypothetical — the predecessor of
this page stated the Quilt pre-1.18 gap as three versions when the gate in
`scripts/e2e-entrypoint.sh` has always matched four, and nothing caught it.

So every number above carries the command that regenerates it. Check rather than
trust. Generating the coverage tables from `gen-matrix` output, so they cannot drift at
all, was proposed in issue
[#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59) and
is not done: the tables here are still hand-maintained, laid out per band and per
loader to match that output. What #59 did land is the half that can be enforced
from inside the repository — `go run . gen-matrix --coverage` now prints the
whole sampling rule, exclusions and reasons included, so every count on this page
has a command behind it even though nothing stops this page from drifting.

## See also

- [Loader Coverage Gaps](Loader-Coverage-Gaps) — *why* the boundaries sit where
  they do, and why NeoForge takes one jar where Forge takes four
- [Fabric Version Predicates](Fabric-Version-Predicates) — `fabric.mod.json` and
  `quilt.mod.json` version-range syntax
- [Version Boundaries and Root Causes](Version-Boundaries-And-Root-Causes) — per-version boot tables, crash
  signatures, `javap` evidence, the routing tables' rationale
- `docs/e2e-harness.md`, `docs/ci.md` — how the legs and the grid are built
