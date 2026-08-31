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
| Durable artefact | `proven.csv` — 182 rows, columns `run,commit,version,loader,java,floor,jar,leg,job,verdict`. A green sweep on the grid as it stands with BTA merged produces **247** rows on the same columns; it was 240 before BTA, and 182 in the run this line cites |
| Babric run | GitHub Actions run **32564565629**, workflow `CI`, event `pull_request`, [PR #83](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/83), commit `0cf278833352bb2c8c48ff76f3f57cfadfd90036`, branch `feat/babric-loader-support`, 2026-08-22. 146 jobs: 145 success, 1 skipped, **0 failures**. The skip is `e2e 1.14-1.16 java 8 (fabric, no quilt build)`, the fabric-only `1.14` row, which is deep-only and does not run on a pull request. The Babric leg is job `e2e b1.7.3 java 21 (babric) / b1.7.3`, job id `97011719849` — quoted in full under [Babric](#babric). That branch head is not on `main` yet, which is why the sha is cited here and not in the Applies-to row below: the wiki-links check pins the shas in that row to `main`'s history, deliberately. |
| BTA run | Two green runs, because the band declares more than a pull request boots. The sample: GitHub Actions run **32739496456**, workflow `CI`, event `pull_request`, [PR #91](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/91), branch `feat/bta-loader-support`, 2026-08-24 — the three submatrix jobs of `e2e bta7.3-8.0.1 java 17 (bta)`, of which `bta7.3` is job `97471855212`. The whole declared list: run **32741435489**, event `workflow_dispatch` on `main` at [`e825067`](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/commit/e825067e63a54c9bfe5e7053ea8a8406796610c1), the squashed merge of that PR — all **seven** BTA legs green, jobs `97486804272` (`bta7.3`), `97486803985`, `97486804679`, `97486804878`, `97486805386`, `97486804948` and `97486805491` (`bta8.0.1`). Every BTA figure on this page is read off those two runs. |
| #84 sweep | GitHub Actions run **32585754251**, workflow `CI`, event `workflow_dispatch`, commit `9cb6ba1`, branch `main`, 2026-08-22. **256 jobs, 256 success, 0 failures; 240 e2e legs.** The first grid in which every version any jar's declared range covers is booted or carries a written reason — and the first green sweep this page cites off `main` rather than a branch. It is the run behind every count below. (Its branch predecessor, run 32578214596 on [PR #85](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/85), was identical in shape and is superseded by this one.) |
| Applies to | The grid **as it stands at `9cb6ba1`**, the 1.7.1 release commit on `main`, with [#85](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/85) and [#87](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/87) merged. Every figure on this page is read off that tree and, where it is a boot result, off run 32585754251 above. Earlier revisions of this row described the grid at `858714e` and projected the legs added since; nothing here is projected any more — the sweep that proves them has run, green, on `main`. The Babric figures, once cited off the `feat/babric-loader-support` branch at `fbbda69`, are now part of that same tree and that same run. **The BTA figures are the one exception**, and they are marked where they appear: they are read off the `feat/bta-loader-support` tree, whose grid arithmetic anyone can reproduce offline with `gen-matrix`, and whose boot results are cited to the BTA run above. |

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

*Since the #84 sweep, and BTA*, the diff touches **eighteen** of the grid's 26
band rows. Ten are floor rows — `mc1192_java17`, `mc114_java8`, `mc114_java17`,
`mc26_java25`, `mc26_java26`, `forge_java21`, `forge_legacy_java17`,
`forge_mc116_java8`, `neo_java21`, `bta_java17` — and every version they add is
one no pull request boots; `mc114_java8_fabric` is another, the fabric-only row
[#70](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/70) added
for `1.14` and #85 widened to `1.14`-`1.14.3`, empty on `pull_request` and four
versions on `workflow_dispatch`. The rest are forward-JVM coverage rows that
widen from the band's ends to its whole sample. (Earlier revisions of this page
said thirteen, then fourteen, then seventeen; each was true when written, and the
count moves whenever a band's deep list grows past its sample. `bta_java17` is
the most recent to move it: three of BTA's seven declared releases on a pull
request, all seven on the deep sweep.) **Eight** rows are identical
between the events — `mc121_java21`, `t0_java21`, `forge_eventbus7_java21`,
`forge_eventbus7_java25`, `neo_java17`, the two forward-JVM rows `forge_java26`
and `neo_fwd_java25` which run on every event by design, and `babric_java21` —
because those bands already boot their whole declared range bar the written
exclusions on every event. `babric_java21` is identical for a
stronger reason than the rest: its band declares one version, so `declared`,
`sampled` and `deep` are the same one-element list and the two events cannot
differ. See [Babric](#babric). `bta_java17` is the near miss that shows why that
reason is about the band and not about the platform — BTA is the same era of the
same game, but it keeps releasing, so its band declares seven versions and
samples three, and it lands on the differing side. See [BTA](#bta).

The totals move from `GATED_PAIRS=78 / TOTAL_JOBS=142` to
`GATED_PAIRS=153 / TOTAL_JOBS=267` on `workflow_dispatch` *(133 / 238 before the
#84 sweep widened the declared lists, 144 / 255 before BTA, and 151 / 263 before
the mc114 sample took in `1.18` and `1.18.1`)*, and from `78 / 142` to
`84 / 152` on `pull_request` *(82 / 148 before that same widening)*. Babric contributes exactly one gated pair and
two jobs on each event: one `build-babric` job and one e2e caller. Adding a
loader therefore moves `TOTAL_JOBS` twice, in two different places — once in the
band arithmetic and once in the fixed-job count, which went 25 to 26 when
`build-babric` joined the nine build jobs. `tools/gen_matrix_test.go` spells the
split out.

BTA moves the same two terms, and it is the first loader to move the band term by
more than one: **three gated pairs on `pull_request` and seven on
`workflow_dispatch`**, one caller job each, since like Babric it has no Quilt
twin — plus one fixed job, `build-bta`, which took the fixed count 26 to 27 and
the ten build jobs to eleven. That is 79 → 82 and 144 → 148 on a pull request,
144 → 151 and 255 → 263 on a dispatch.

Closing the Quilt entrypoint gap moved them once more, and in the band term
only: `1.18` and `1.18.1` joined the mc114 sample, so `mc114_java17` went 2 → 4
versions on a pull request and the band's forward-JVM row `mc114_java21` went
5 → 7 on a dispatch. Two gated pairs and four jobs on each event —
82 → 84 and 148 → 152 on a pull request, 151 → 153 and 263 → 267 on a dispatch.
Those two versions were the last of the band where quilt-loader never invoked
the `main` entrypoint, and while that was true nothing on a pull request booted
them. Re-derive either with
`cd tools && REPO_ROOT=.. EVENT_NAME=<event> go run . gen-matrix`; the pinned
constants are in `tools/gen_matrix_test.go`.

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
| **Tier 1** | 119 → 122 → 125 → **129** *(since #57, #58, #82, BTA, then `1.18`/`1.18.1` on Fabric and Quilt)* | Booted and asserted on every pull request. A regression cannot merge. Two of the first three added are Forge `26.2` on Java 26 and NeoForge `1.21.1` on Java 25 — the two forward-JVM rows; Forge `1.21.1`/21 was already Tier 1 through the config-behaviours leg and simply gained a standard leg. The third is Babric `b1.7.3` on Java 21, the whole of the Babric band. The three most recent are BTA's sample — `bta7.3`, `bta7.3_04` and `bta8.0.1`, each on Java 17. |
| **Tier 2** | 58 → 111 → **115** *(since the #84 sweep, then BTA; unchanged by the mc114 widening, which moved four pairs up to Tier 1 and gained four forward-JVM pairs in their place)* | Booted only by a manual `workflow_dispatch` run. At `858714e` this was 58 pairs, all Fabric/Quilt, all forward-JVM, **zero Forge, zero NeoForge**. The deep sweep added floor legs on Minecraft versions no pull request boots, Forge and NeoForge included, and #84 added the rest of every declared range on top. Unlike every earlier revision of this row, these have been executed: run 32578214596 is a green `workflow_dispatch` over 111 of them. The four added since are the rest of the BTA line — `bta7.3_01`, `bta7.3_02`, `bta7.3_03` and `bta8.0`, at 17 — booted by the deep sweep only. |
| **Tier 3** | 68 → **15** *(since the #84 sweep; BTA adds none)* | Inside a declared metadata range, booted by **no CI event**. Fabric, Babric and BTA add nothing here: every release in their declared ranges is booted. Quilt `1.14`-`1.14.3`, Forge `1.16`/`1.19`/`1.21.2`, and the eight beta-only NeoForge lines. The four Quilt entries are the only ones that are not `gen_matrix.go` exclusions, because they are a *loader* gap inside a booted band rather than a band-level one. See [The denominator](#the-denominator-settled) for what the count is measured against. |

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

*Since the #84 sweep* the dispatch grid is measured rather than projected. Run
32578214596 ran **256 jobs, 256 green**, of which **240 are e2e legs** and 16
are not (the quality gate, wiki links, checkstyle/PMD, contracts, unit tests and
the ten build jobs plus the Build aggregator). Four triples carry a second leg —
Forge `1.21.1`/21 has a standard leg alongside its config-behaviours one — and
three legs are refusal guards: 240 − 3 − 4 = **233 in-range triples**, 122 Tier
1 and 111 Tier 2. A green dispatch run on that grid therefore produced a `proven.csv`
of 240 rows. On `pull_request`, `TOTAL_JOBS=144` and the same subtraction gave
144 − 15 − 3 − 4 = **122**, which was Tier 1 exactly.

Babric's single row moves both halves of that by one and nothing else: one e2e
leg on both events, one non-e2e build job. It carries no gate canary, no
config-behaviours leg and no refusal guard, so the eleven-e2e-legs figure inside
the fixed count is unchanged.

BTA moves them the same way and by more, and the subtraction is worth writing out
because it is what makes the tier counts above checkable. `build-bta` takes the
non-e2e fixed jobs 15 → 16; BTA adds no gate canary, no config-behaviours leg and
no refusal guard, so the three- and four-term corrections are untouched. On
`pull_request`, `TOTAL_JOBS=152` gives 152 − 16 − 3 − 4 = **129** in-range
triples, which is Tier 1 exactly. On `workflow_dispatch`, `TOTAL_JOBS=267` gives
267 − 16 − 3 − 4 = **244**, which is 129 Tier 1 plus 115 Tier 2, and a green
dispatch run therefore produces a `proven.csv` of 251 rows — those 244, plus the
three refusal rows and the four triples carrying a second leg. Both `TOTAL_JOBS`
figures come out of `gen-matrix` offline, and both are now measured. Run
33400750687 (PR [#95](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/95),
commit `a586fa5`) emitted `GATED_PAIRS=84 / TOTAL_JOBS=152` on `pull_request`
and went green over all 154 of its checks. Run 33410735343 emitted
`GATED_PAIRS=153 / TOTAL_JOBS=267` on `workflow_dispatch` and finished **268
jobs, 268 green, zero red** — the 268th being the `Build` aggregator, which
`TOTAL_JOBS` does not count. That sweep is what makes the Tier 2 column below
measured rather than projected, and it is the first deep sweep to boot the
whole `1.14.4`-`1.18.1` band on quilt-loader 0.30.1. The runs behind the
earlier 148 / 263 pair are 32739496456 (`pull_request`) and 32741435489
(`workflow_dispatch`).

### CI enumerates each declared range; a pull request still samples it

**Read this before the tables.** Every table below lists the versions that were
booted, and nothing else. A version's *absence* from a table is meaningful: it
means no leg ran it, not that the row was omitted for space.

The declared ranges are contiguous, and *since issue
[#84](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/84) so is
the proof.* The history is worth keeping, because the gap closed in two steps:

- At `858714e`, **68 (loader, version) pairs sat inside a declared range and were
  booted by no CI event of any kind** — 19 on Fabric, 19 on Quilt, 15 on Forge,
  15 on NeoForge — and running the full grid did not shrink that by one, because
  `workflow_dispatch` added JVMs to versions already booted and added no new
  Minecraft versions. Issue #59 made `workflow_dispatch` a deep sweep and took
  that to 17.
- Those 17 were measured against the versions the repository *named*. #84
  measured them against the versions the project *publishes* — the Modrinth
  `game_versions` lists — and found the two were not the same set: 40 of 113
  published loader-and-version claims were backed by no CI leg, five real Mojang
  releases inside declared ranges (`1.14.1` `1.14.2` `1.14.3` `1.15` `1.15.1`)
  were named nowhere in the repository at all, and one published claim — Quilt
  `1.14` — could not be installed by anybody.

Each band's `declared` list is now generated, not written: `releasesIn()` over
`mojangAxis` in `tools/gen_matrix.go`, re-derived in `gen_matrix_test.go` from
the `minecraft_range_*` lines in the real `gradle.properties` files. The deep
sweep boots that list bar its written exclusions, and
`docs/modrinth-versions.tsv` — the published lists, generated from the same
table — is asserted against it. **15 pairs remain unbooted**, every one of them
with a reason: Quilt `1.14`-`1.14.3` (Quilt Loader publishes no build), Forge
`1.16`/`1.19`/`1.21.2`, and eight beta-only NeoForge lines. Fabric, Babric and
BTA have none.

Of those 15, the ones nobody can install are no longer advertised either: the
published lists drop them by construction, which is why the `mc1.14.x` jar now
ships as two Modrinth versions — `+mc1.14.x` (`fabric,quilt`, 15 releases) and
`+mc1.14.x-fabric` (`fabric`, all 19) — from one file.

**1.7.1 is the first release published this way.** All eleven listings were
created from `docs/modrinth-versions.tsv`, and the live `game_versions` lists
were read back and compared against that file — identical, row for row. The
1.7.0 listings were corrected in place for the two Forge files whose claims
nothing could install; the Quilt `1.14`-`1.14.3` claim on 1.7.0's `mc1.14.x`
predates the split and is superseded by 1.7.1 rather than edited, because
removing it from a published version would have dropped the Fabric users it is
correct for.

A pull request still boots only the sample, so the distinction this section
draws is unchanged: **a declared range is what the loader accepts; a booted leg
is what CI proved.** What changed is that the first can no longer exceed the
second silently, on this page or on the store page.

So "supported" in the jar metadata sense and "proven" in the CI sense are two
different claims, and this page keeps them apart. Tier 1 and Tier 2 are proven.
Tier 3 is declared.

## Fabric and Quilt

The two loaders share one set of four era jars, and every row in the table
below is booted on both, with an identical assertion set — asserted, not
inferred. In run 32489871115's `proven.csv` the Fabric and Quilt row sets are
identical under `(version, java, jar, floor)`.

**They are no longer identical everywhere**, and the 1.14 line is where they
part. Minecraft `1.14`, `1.14.1`, `1.14.2` and `1.14.3` are booted on Fabric and
on nothing else: Quilt Loader has never published a build for any of them —
`meta.quiltmc.org/v3/versions/game` starts the line at `1.14.4` — so the
installer produces no `quilt-server-launch.jar` and the leg dies at `Unable to
access jarfile`, before a server exists. That is a Quilt fact, not a jar fact:
the `mc114` jar declares all four and Fabric serves them. All four are
deep-only, so no pull request is affected, and
[#70](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/70) gives
`1.14` a fabric-only row rather than dropping the version or keeping a
permanently red Quilt leg; `1.14.1`-`1.14.3` joined that row in
[#85](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/pull/85), when
the declared range was enumerated for the first time. They appear below as
Fabric-only Tier 2 versions and as Quilt's four
[Tier 3](#tier-3--declared-but-never-booted) entries.

Since #85 the split is also visible on Modrinth: the `mc1.14.x` jar is uploaded
twice, once tagged `fabric` with all 19 releases in `>=1.14 <1.19` and once
tagged `fabric,quilt` with the 15 Quilt can install. A store page cannot say
"this version, but not on that loader" inside one version, so it says it in
two.

Regenerate any row's jar family and Java floor with
`scripts/e2e-run-one.sh --print-routing <version>` (prints `<jar-suffix>
<floor>`, e.g. `121 21`) or `--print-java <version>`.

29 of the 46 Minecraft releases inside the four declared ranges appear below.
The other 17 were [Tier 3](#tier-3--declared-but-never-booted) at `858714e` —
declared by the jar, booted by nothing. *Since the #84 sweep there are none
left on Fabric*: `workflow_dispatch` boots all 46 at their floor, the seventeen
absent from this table included (`1.14` `1.14.1` `1.14.2` `1.14.3` `1.15`
`1.15.1` `1.16` `1.16.1` `1.16.2` `1.16.3` `1.16.4` `1.17` `1.19.1` `1.19.3`
`1.20` `26.1.1` `26.1.2`). Quilt boots 42 of the 46: the four
below `1.14.4`, which it has no build for, are the whole of its Tier 3.

| Minecraft | Era jar | Java floor | Tier 1 JVMs | Tier 2 JVMs |
|---|---|---|---|---|
| `1.14.4` | `mc114` | 8 | 8, 21 | — |
| `1.15.2` | `mc114` | 8 | 8 | 21 |
| `1.16.5` | `mc114` | 8 | 8 | 21 |
| `1.17.1` | `mc114` | 17 | 17 | 21 |
| `1.18` | `mc114` | 17 | 17 | 21 |
| `1.18.1` | `mc114` | 17 | 17 | 21 |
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

29 versions; 86 Tier 1 pairs (43 Fabric + 43 Quilt), and the Tier 2 JVMs column
above is all 62 of the forward-JVM Tier 2 pairs (31 + 31). *Since the #84 sweep*
Fabric has 48 Tier 2 pairs and Quilt 44, not 31 each: the extra are the seventeen
versions named above, each booted at its floor only and none with a row in this
table — thirteen of them on Quilt, which has no build below `1.14.4`. The mc114
widening left both totals alone — `1.18` and `1.18.1` moved out of Tier 2 on
Java 17 and back into it on Java 21, one row each way.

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

### The standard assertion set

Each Fabric/Quilt leg above asserts eleven behaviours plus a boot check, in
`scripts/e2e-entrypoint.sh`: mod loaded, mixin applied, console command logged, non-existent command logged, RCON command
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

BTA makes the same two replacements, so its legs carry the same number of
measured behaviours as every other loader's. Its version of the second one pins
the game version and the loader fork in a single line, because BTA's loader
prints BTA's own release number rather than `b1.7.3`. One assertion is *narrowed*
rather than replaced: the missing-mixin-target grep is qualified with this mod's
id there, because BTA is the only platform whose server package ships another
mod — HalpLibe, in the release zip's own `mods/` — whose client-only mixins warn
`@Mixin target net.minecraft.client.Minecraft was not found` on every dedicated
server boot. The unqualified pattern read those as ours and failed a leg whose
console command demonstrably logged. See [BTA](#bta) and `docs/e2e-harness.md` →
"BTA assertion differences".

## Forge

Four jars. Forge legs are floor rows plus **one** forward-JVM row *(since
issue [#58](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/58),
closed)*: `forge_java26` boots `26.2`, the `eventbus7` band's ceiling, on Java
26. One row rather than one per band, because what it probes is the JVM — and
because the `modern` band cannot have one at any JVM, which is
[its own section below](#forge-modern-is-java-21-only). Every version in the
table below is booted on both events, so every pair there is Tier 1 and none is
Tier 2; the eight Forge versions the deep sweep adds are Tier 2 and have no row
here.

The **Jar bytecode floor** column is the Forge jar's own floor, which is what
`tools/gen_matrix.go` routes on for this loader — not the Minecraft-era Java
floor that `--print-java` reports. That is why the `eventbus7` rows show floor
21 while the `26.x` legs boot on Java 25.

Regenerate the band with `scripts/e2e-run-one.sh --print-forge-routing
<version>`, which prints `<band> <expect-refused>`.

30 of the **41** Minecraft releases inside the four declared ranges appear
below. The denominator was 45 until the #84 sweep, and shrank for a reason worth
stating: `minecraft_range_mc116` said `[1.14,1.17)` while the same jar's
`forge_range_mc116` said `[28,37)`, and Forge 28 is the `1.14.4` line. The two
ranges disagreed, and the Minecraft one was advertising four versions this jar
cannot load — `1.14` and `1.14.1`, which Forge never built, and `1.14.2` and
`1.14.3`, where FML itself refuses the jar with `fml.language.missingversion
[null, VALIDATE, null, javafml, [28,37), mod.jar]` before the mod loads. The
floor is now `[1.14.4,1.17)` on both axes, and the four leave the published
Modrinth list with it.

Of the eleven releases below with no row, eight are booted at their floor by
`workflow_dispatch` (`1.15` `1.15.1` `1.19.3` `1.19.4` `1.20` `1.21` `1.21.3`
`1.21.4`), leaving three in [Tier 3](#tier-3--declared-but-never-booted):
`1.16` and `1.21.2`, for which Forge has never published a build at all, and
`1.19`, which Forge *does* publish and which this harness gates for a
Fabric-side reason. `1.21.2` is on that list because the first deep sweep booted
it and it could not install; `1.14.2`/`1.14.3` left the range entirely for the
same reason, one sweep later.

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
other bytes. **Every row on this page except the BTA ones boots a
Mojang-published server**, and BTA's are BTA's own release packages rather than a
third party's — see [BTA](#bta).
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

## BTA

One jar, `commandsspy-<ver>+bta7.3-8.0.1-bta.jar`, for **"Better than
Adventure!"** — a fork of the Minecraft Beta 1.7.3 *game*, not another loader
for it. BTA ships its own binary, unobfuscated, with its own class layout and
its own `fabric-loader` fork bundled inside each release package, so the
[Babric](#babric) jar cannot load on a BTA server and this one cannot load on
vanilla b1.7.3. Both directions are asserted: `scripts/e2e-run-one.sh` exits
non-zero for `LOADER=bta` with a non-`bta*` version and for any `bta*` version
under any other loader, and `scripts/test-jar-routing.sh` runs all four pairings
offline in `contracts`.

The version axis is BTA's own release line rather than Mojang's, so every token
carries a `bta` prefix. That is not decoration: a bare `7.3` on an axis whose
other members are `1.21.11` and `26.2` is unreadable, and one renumbering away
from a real collision.

**Two spellings of the same seven releases**, and they are not
interchangeable. The e2e tokens keep BTA's own release names, because they name
the release asset the harness downloads. `depends.minecraft` cannot: fabric-loader
**normalizes** a game version before it compares it against a predicate, so
`7.3_02` is matched as `7.3.2`, and declaring the underscore spelling refused the
mod outright on four of the seven —

```
requires version 7.3, version 7.3_02, version 7.3_04, version 7.3_03, version 8.0,
version 7.3_01 or version 8.0.1 of 'Minecraft' (minecraft),
but only the wrong version is present: 7.3.4!
```

`tools/gen_matrix_test.go` derives one spelling from the other
(`TestBtaDeclaredTokensNormalizeToTheJarPredicate`, against the real
`bta/gradle.properties`), so the two cannot drift apart.

| e2e token | BTA calls it | `depends.minecraft` sees | Bundled loader fork | Java | Tier |
|---|---|---|---|---|---|
| `bta7.3` | `7.3` | `7.3` | `0.15.6-bta.7` | 17 | 1 |
| `bta7.3_01` | `7.3_01` | `7.3.1` | `0.15.6-bta.7` | 17 | 2 |
| `bta7.3_02` | `7.3_02` | `7.3.2` | `0.15.6-bta.7` | 17 | 2 |
| `bta7.3_03` | `7.3_03` | `7.3.3` | `0.15.6-bta.7` | 17 | 2 |
| `bta7.3_04` | `7.3_04` | `7.3.4` | `0.18.4-bta.10` | 17 | 1 |
| `bta8.0` | `8.0` | `8.0` | `0.18.4-bta.11` | 17 | 2 |
| `bta8.0.1` | `8.0.1` | `8.0.1` | `0.18.4-bta.11` | 17 | 1 |

7 versions, 3 Tier 1 pairs, 4 Tier 2 pairs, 0 Tier 3. One JVM, so the tier a row
sits in is decided entirely by whether it is in the sample. Regenerate the jar
and floor with `scripts/e2e-run-one.sh --print-routing bta8.0.1`, which prints
`BTA 17`, and the band with
`cd tools && REPO_ROOT=.. go run . gen-matrix --coverage | grep bta`, which
prints seven `declared`, three `sampled`, seven `deep` and no `excluded` line.

The sample buys three distinct facts for three package downloads: `bta7.3` is the
seam floor, `bta7.3_04` is both the first `bta_fabric_server_` asset name and the
only underscore build in the sample, so the normalized `7.3.N` predicate is
exercised on every pull request rather than only on the sweep, and `bta8.0.1` is
the head, which proves the seam survived a BTA major. Everything else is a patch
inside an already-proven line, which is what the deep sweep is for.

The list is **enumerated, never an interval.** BTA's version strings are not
semver — a `>=7.3` predicate is parsed as a `StringVersion` and refuses most of
the list — and an open range would claim releases no CI leg has booted. Adopting
a new BTA release is therefore a deliberate edit in four places:
`bta/gradle.properties`, the `bta` coverage entry in `tools/gen_matrix.go`, the
pinned package table in `scripts/e2e-run-one.sh`, and this page. Prereleases are
never declared, booted or published, for the same reason the NeoForge band skips
beta builds.

### The floor is BTA 7.3, and it is a seam fact

`net/minecraft/core/net/command/CommandManager.class` — the Brigadier dispatcher
this jar's single mixin targets — is absent from the BTA 7.1 and 7.2 server jars,
which carry the pre-Brigadier `Command`/`CommandHandler` pair instead. There is
nothing to inject into below 7.3, so the floor is the seam's, not a sampling
decision. Regenerate it against any BTA server jar:

```bash
unzip -l bta-<ver>-server.jar | grep -c 'core/net/command/CommandManager\.class'
```

`0` on 7.1 and 7.2, `1` from 7.3 on.

### One mixin, because BTA has Brigadier

Babric needs two hooks because vanilla Beta 1.7.3 has no command registry at all.
BTA added one, and **both dispatch paths converge on a single method**:

```
net.minecraft.core.net.command.CommandManager#execute(String, CommandSource) -> int
```

- player-typed — `PacketHandlerServer#handleMessage` tests the leading slash and
  calls `handleSlashCommand`, which calls
  `execute(message.substring(1), new ServerCommandSource(server, player))`. The
  slash is stripped by the game, before the mod sees the line.
- console — `MinecraftServer`'s command queue drains into the same `execute` with
  a `ConsoleCommandSource`.

Both were read out of the shipped server jars with `javap -c` on 7.3 and on
8.0.1. The packet handler's own method name moved across the line —
`handleChat(PacketChat)` on 7.3, `handleMessage(PacketMessage)` on 8.0.1 — which
is exactly why the mixin targets `CommandManager` and not the packet handler, and
why one jar covers the whole declared range.

The mixin sets `remap = false`: BTA is distributed unobfuscated, there is no
intermediary namespace, and the loader prints `Mappings not present!` at boot.
Nothing else in this repository builds that way — the `bta/` Gradle build
declares no `mappings` at all, because this Loom line fails with *"Cannot
configure layered mappings in a non-obfuscated environment"* if it does.

### The measured legs

All seven declared releases are booted in CI, not merely locally: run
**32741435489**, a `workflow_dispatch` sweep on `main`, ran the seven submatrix
jobs of `e2e bta7.3-8.0.1 java 17 (bta)` and every one of them succeeded. A pull
request boots three of them (run 32739496456). The verdict block below is the
local `make e2e` sweep that preceded both, quoted because it prints all seven
verdicts in one place; the CI jobs above are the citation.

```
E2E bta7.3 java17 PASS
E2E bta7.3_01 java17 PASS
E2E bta7.3_02 java17 PASS
E2E bta7.3_03 java17 PASS
E2E bta7.3_04 java17 PASS
E2E bta8.0 java17 PASS
E2E bta8.0.1 java17 PASS
```

The assertion block, from the `bta7.3` leg of that sweep — the oldest package,
the oldest loader fork, and the one furthest from what the jar was compiled
against:

```
[e2e] Assertion results:
  [PASS] mod loaded (Loading CommandsSpy)
  [PASS] mixin applied (no missing-target report)
  [PASS] console command logged
  [PASS] non-existing command logged
  [PASS] bta7.3 has no RCON, as expected (asserted absent, not skipped)
  [PASS] game+loader pinned: BTA 7.3 on Fabric Loader 0.15.6-bta.7
  [PASS] config/commands-spy.json existed at boot, before any command ran
  [PASS] config/commands-spy.json auto-created with the documented initial schema
  [PASS] logArguments=false (default): 'say e2e-args-probe' logged as bare 'say'
  [PASS] player command logged as [Player: e2e_player1] me
  [PASS] cross-check: 0 'Player: e2e_player2' lines (silent player never attributed)
E2E bta7.3 PASS
```

Same shape as [Babric's](#the-measurement): ten rows, with RCON inverted to a
proven absence and the `preLaunch` row replaced by a platform pin. BTA's pin is
worth one line more than Babric's, because it proves two things in one grep. The
loader prints **BTA's** game version, not `b1.7.3`:

```
[14:24:09] [main/INFO]: Loading Minecraft 7.3 with Fabric Loader 0.15.6-bta.7
```

so a single line establishes that the leg booted the release it claims *and* the
loader fork that release's package is pinned to. Both come out of the same zip,
and a re-cut release could move either, which is why the pin is per version and
lives in the package table beside the sha256 rather than as one constant. It
fails as `bta-loader-version-drift`.

### Java 17 is the JVM the band boots, and on four releases it is a ceiling

The game's own classes are Java 8 bytecode. 17 is what the loader stack imposes:
BTA's fork sets the Mixin compatibility level to `JAVA_17` itself
(`Compatibility level set to JAVA_17` in the boot log above), the jar is compiled
at 17, and BTA's own documentation points operators at OpenJDK 17.

On the four releases that bundle `0.15.6-bta.7` it is also a **ceiling**, and the
crash has nothing to do with this mod. Those packages carry
`sponge-mixin 0.12.4+mixin.0.8.5`, and Mixin 0.8.5 predates Java 21 class files,
so HalpLibe — which BTA's own release package ships in `mods/` — fails to apply
before the server starts:

```
Error loading class: java/lang/invoke/LambdaMetafactory
    (java.lang.IllegalArgumentException: Unsupported class file major version 65)
MixinPreProcessorException: Attach error for halplibe.mixins.json:MinecraftServerMixin
```

Measured on both sides: BTA 7.3 crashes on Java 21, and the toolchain spike
booted `bta8.0.1` — whose package carries Mixin 0.8.7 — on 21, where it logged a
console command and a player-typed one. The
harness encodes the ceiling in `scripts/e2e-run-one.sh` as
`CEILING_JAVA=17` for `bta7.3` and `bta7.3_0[1-3]`, so a higher JVM is refused
outright rather than failing as a boot timeout. The band has **no forward-JVM
row**: it could only ever cover three of the seven releases, and a row that
boots half a band is a weaker claim than the ceiling it would sit above.

### What the BTA rows do not cover

Five limits. None is a caveat about the mod; each is a property of BTA or of how
its bytes are distributed.

**1. No RCON.** BTA forked the pre-RCON Beta codebase and never added it back:
neither the `server.properties` its package ships nor the one the server rewrites
at boot carries an `rcon.*` key. As on Babric the assertion is inverted rather
than skipped — the leg asserts RCON's absence *and* that nothing answers on the
RCON port, and fails as `bta-rcon-appeared-update-docs` if either changes. The
name says *update docs* because if RCON ever appears, this page is what is wrong.

**2. The server packages are GitHub release assets, not a first-party
distribution with a manifest CI can verify.** Each of the seven is pinned by URL
and sha256 in `scripts/e2e-run-one.sh`, the hash is re-checked on cache hits, and
a mismatch fails the leg as `bta-package-hash-mismatch`. The asset name changes
mid-history — `bta_babric_server_<v>.zip` through `7.3_03`,
`bta_fabric_server_<v>.zip` from `7.3_04` — which is why the table carries whole
filenames rather than composing them from the version, and why "latest" is never
resolved. This is a lighter version of Babric's single-mirror problem rather than
the same one: the packages are BTA's own, published by the project, but they are
still not bytes anyone else hosts.

**3. No config-behaviours leg.** The standard leg proves the stock config —
created at boot, matching the documented initial schema, `logArguments=false`
logging the bare name. A **seeded, non-stock** config has never been booted on
BTA. Four of the six loaders have that leg; BTA and Babric do not.

**4. The console source name is `Server`,** like every modern loader and unlike
Babric's `CONSOLE`. Two neighbouring Beta-1.7.3-era platforms disagreeing on that
token is exactly the sort of thing that rots silently, so
`scripts/test-jar-routing.sh` pins both. The practical consequence is the
cheerful one: a log-grepping consumer written against `[Server]` works here
unchanged, and only Babric needs a second pattern.

**5. Player attribution is a name, not a UUID.** BTA carries UUIDs internally —
its login packet has one — but the mod logs `CommandSource#getName()`, reaching
the log through the untouched shared core. `[Player: e2e_player1]` is a name, and
names are reusable.

One more thing worth stating because it bounds what the player-typed leg proves:
**a vanilla BTA server never logs a command line itself**, only chat. The
assertion therefore reads CommandsSpy's own output, which is the point of the
leg. Getting a player onto the server needed a second bot — BTA keeps Beta's
framing (bare id byte, big-endian, no length prefix, no compression) and changes
almost everything else, including a wire protocol number that moves every
release (`29472`, `29441`, `29442`, `29443`, `29444`, `32768`, `32769`, read out
of `PacketHandlerLogin`'s own equality check with `javap`). `tools/bta.go` speaks
it, and the number is per version in the same pinned package table as the sha256:
hardcoding the head's `32769` would have quietly reduced the player leg to a boot
test on the other six.

## Coverage percentages across loaders are not comparable

Two columns, because the two events prove different things. **PR** is the
sample every pull request re-proves; **sweep** is what a green
`workflow_dispatch` boots — run 32578214596 for the current figures.

| Loader | Booted (PR) | Booted (sweep) | Declared | Ratio (sweep) |
|---|---|---|---|---|
| Fabric | 27 | 46 | 46 | 100% |
| Quilt | 27 | 42 | 46 | 91% |
| Forge | 30 | 38 | 41 | 93% |
| NeoForge | 6 | 13 | 21 | 62% |
| Babric | 1 | 1 | 1 | 100% |
| BTA | 3 | 7 | 7 | 100% |

Babric's 100% is the clearest illustration of why the column does not compare.
It is not the best-covered loader; it is the one whose declared range contains a
single version, so there is nothing a sample could omit. Exhaustive coverage of
one version is a smaller claim than Fabric's exhaustive coverage of forty-six,
not a larger one — and Fabric's 100% is not a claim that every release was
*sampled*, only that every release inside a declared range is booted somewhere.

Fabric and Quilt share the PR column because the four versions they do not share
(`1.14`-`1.14.3`) are deep-only. On `workflow_dispatch` they part: 46 versions
to Quilt's 42.

BTA's 100% is a third kind again, and it is the weakest of the three even though
the figure is the largest. Its denominator is not a Mojang interval and not a
single point: it is seven release names typed into `bta/gradle.properties` by
hand, because BTA's version strings are not semver and a predicate cannot
enumerate them. So the ratio says the deep sweep boots every release the jar
*claims*, which is the invariant this project holds everywhere — it does not say
the jar claims every release BTA has published. What keeps those two honest is
that adding a release is a four-place edit, not a range bump; see [BTA](#bta).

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

`26.1.1` and `26.1.2` used to be a visible consequence: Tier 1 on Forge, Tier 3
on Fabric and Quilt, for a reason that was a budget call rather than a technical
one — while both were advertised on Modrinth all the same. *Since the #84 sweep*
they are Tier 2 on Fabric and Quilt: the exclusion is gone and the deep sweep
boots them. [The Makefile's default version list](#the-makefiles-default-version-list)
still stops at `26.1` and `26.2`, which is a local-run convenience and not a
coverage claim. On NeoForge the two split: `26.1.2` is booted, `26.1.1` stays
excluded because its newest NeoForge build is `26.1.1.15-beta`.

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
- **BTA below `7.3`** — a real floor, and the only one on this page set by the
  absence of a *class* rather than by a loader's release history.
  `net/minecraft/core/net/command/CommandManager.class` is not in the BTA 7.1 or
  7.2 server jars, so the mixin has no target there. `unzip -l
  bta-<ver>-server.jar | grep -c 'core/net/command/CommandManager\.class'`
  regenerates it. Neither version is declared, so no leg and no refusal guard
  exists for them; what is asserted is the enumerated list itself, which fails as
  `bta-undeclared-version` for anything outside it.
- **BTA and non-BTA versions are inseparable in both directions**, like Babric's
  point but for a different reason: BTA is a fork of the game, so a BTA server
  cannot load the Babric jar and a vanilla b1.7.3 server cannot load the BTA one.
  `scripts/e2e-run-one.sh` refuses `LOADER=bta` with a non-`bta*` version and any
  `bta*` version under any other loader; `scripts/test-jar-routing.sh` runs all
  four pairings offline.

## Tier 3 — declared but never booted

Versions inside a loader's declared metadata range that **no CI event boots**.

At `858714e` this was 68 pairs, and it was not "proven only by a full run":
running the full grid moved none of them, because the `workflow_dispatch` grid
added Java versions to Minecraft versions already booted and its Minecraft axis
was identical to the pull-request grid's, 36 versions either way. That was the
finding of issue
[#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59),
which cut it to 17. Issue
[#84](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/84) cut
it to **15**, and — more to the point — changed what the number is measured
against: every release inside a declared range, which is also every release the
project advertises on Modrinth.

The 15, in full:

| Loader | Count | Versions | Why not booted |
|---|---|---|---|
| Quilt | 4 | `1.14` `1.14.1` `1.14.2` `1.14.3` | **Quilt Loader never published a build.** `meta.quiltmc.org/v3/versions/game` starts the line at `1.14.4`, so the installer emits no `quilt-server-launch.jar` and the leg dies at `Unable to access jarfile` before a server exists. The only entry that splits two loaders sharing a jar, so it lives in a fabric-only grid row (`mc114_java8_fabric`) rather than a band exclusion. Fabric boots all four in the same run, and the published `fabric,quilt` upload does not list them. |
| Forge | 2 | `1.16` `1.21.2` | **Forge never published a build.** The promotions feed jumps 1.15 → 1.16.1, and 52.1.16 (1.21.1) → 53.1.12 (1.21.3) — so there is nothing to install: unbootable permanently, not merely unproven. The Fabric bands boot both themselves, so the `1.15.2`\|`1.16` RCON-name edge and the 1.21.2 release are still proven, on the loader whose jar declares them. Neither is published on Modrinth. |
| Forge | 1 | `1.19` | **Bootable, gated by this harness.** Forge publishes `41.1.0` on both channels and would load the mod. What stops it is the shared era-routing gate in `scripts/e2e-run-one.sh`, which rejects `1.19` before any loader routing runs because the *Fabric* `mc1192` jar's floor is `1.19.1`. The only way past is `FABRIC_EXPECT_REFUSED=1` — the wrong flag to set on a leg whose point is Forge coverage. It stays on the published list: a user can install it. |
| NeoForge | 8 | `1.20.3` `1.20.5` `1.21.2` `1.21.6` `1.21.7` `1.21.9` `26.1` `26.1.1` | The newest NeoForge build for each of these lines is a `*-beta`. Booting them would make a green CI run depend on prerelease loader code. They stay on the published list: the beta build exists and installs. |
| Fabric | 0 | — | Every release in the four declared ranges is booted. |
| Babric | 0 | — | One declared version, booted on every pull request. |
| BTA | 0 | — | All seven declared releases are booted: three on every pull request, the other four by the deep sweep. `deep == declared` and `excluded` is empty. |

Two classes of version left Tier 3 by leaving the *declared ranges* instead, in
the #84 sweep, and both were claims that could never have worked:

- Forge `1.14`, `1.14.1`, `1.14.2`, `1.14.3` — `minecraft_range_mc116` was wider
  than the same jar's `forge_range_mc116=[28,37)`. See [Forge](#forge).
- Nothing on Fabric: the five releases the repository had never named
  (`1.14.1` `1.14.2` `1.14.3` `1.15` `1.15.1`) were admitted to the axis and
  booted rather than argued about.

Support for a remaining Tier 3 version rests on the jar's declared range plus
the band-interior uniformity argument, not on a measurement — but it now also
rests on a written reason, and on a check that fails if the reason goes stale.

### The denominator, settled

"Declared range" has two defensible readings, and #59 chose one of them:

| Reading | What it counts |
|---|---|
| **A — every Mojang release in the interval** | The loader's own resolver will offer a jar declaring `>=1.14 <1.19` to a `1.14.2` server whether or not any file in this repository names `1.14.2`. |
| **B — every release this repository names** | A finite, diffable set: the band lists in `tools/gen_matrix.go`, the `EXPECTED` table and `BOUNDARY_EXTRAS` in `scripts/test-jar-routing.sh`, the Makefile's default `VERSIONS`, and the literal legs in `.github/workflows/ci.yml`. |

**#59 chose B. #84 reversed that and chose A**, and this section is where the
reversal is written down. B was chosen because a denominator that grows when
Mojang publishes a jar, with no commit in the repository, cannot be asserted
offline, cannot be reviewed in a diff, and decays on its own. That reasoning was
sound and its conclusion was still wrong, for a reason B could not see: **the
project was already publishing reading A.** Modrinth's `game_versions` lists are
the declared ranges enumerated, so B measured coverage against one set while the
store advertised another, and the difference — five releases on Fabric and
Forge, and four Forge versions that could not load at all — was invisible to
every check here.

What made A available offline is that the enumeration is now *in the
repository*: `mojangAxis` in `tools/gen_matrix.go` is the release list,
`releasesIn()` cuts it to a declared range, and every band's `declared` is that
cut. `gen_matrix_test.go` re-derives all nine from the real `gradle.properties`
files, so a widened range cannot keep a stale list, and a new Mojang release is
one line in the axis rather than a decision about whether it "earns a name".
The `contracts` job still makes no network call.

The standing invariant is unchanged in shape and stronger in reach: **every
version inside a declared range must be booted by some CI leg on some event, or
carry a written reason.** `gen_matrix_test.go` asserts `deep + excluded ==
declared` per band; `scripts/test-jar-routing.sh` asserts that every version
named anywhere in the repository is booted or waived (`1.19` and `1.19.0`, which
no declared range covers), and re-probes the exclusions it can. A third check
joined them in #84: `docs/modrinth-versions.tsv`, the published lists generated
from the same coverage table, is asserted against it — so the store page and the
grid cannot drift apart without a build going red.

Under reading A, the counts *since the #84 sweep*:

| Loader | Releases in the declared ranges | Booted | Tier 3 |
|---|---|---|---|
| Fabric | 46 | 46 | **0** |
| Quilt | 46 | 42 | **4** |
| Forge | 41 | 38 | **3** |
| NeoForge | 21 | 13 | **8** |
| Babric | 1 | 1 | **0** |
| BTA | 7 | 7 | **0** |
| **Total** | **162** | **147** | **15** |

BTA's row is the one that does not come from reading A, and saying so is the
point of the column. Its seven are not Mojang releases and `releasesIn()` cannot
produce them — BTA's version strings are not semver, so the declared set is
enumerated by hand in `bta/gradle.properties`. The invariant is the same
(`deep + excluded == declared`, and every declared version booted or given a
reason) and it is enforced the same way; what differs is that widening the set is
a typed edit rather than a consequence of Mojang publishing a jar. See
[BTA](#bta).

Three different situations reach `excluded`, and the reason has to say which,
because they age differently. A version the loader **refuses**, or this harness
**gates**, can be re-probed offline. A version the loader project **never
published a build for** cannot: `scripts/e2e-run-one.sh` learns that from the
Forge promotions feed at run time, and the `contracts` job makes no network
calls — pinning a copy in the repository would be a network fact in an offline
costume. The third is a **judgement call**, and #84 retired the last one that
existed: the `26.x` mappings skip that kept Fabric `26.1.1`/`26.1.2` unbooted
while both were advertised. Nothing is excluded for budget any more.

Worth knowing when reading the harness: `FORGE_EXPECT_REFUSED` is raised by
absence from the hand-maintained `FORGE_KNOWN_GOOD_*` lists, so it witnesses
*"CI has not measured this"*, not *"the loader will refuse this"*. It is a fine
signal with a misleading name, and the coverage table's reason — not the flag —
is where the actual cause is recorded.

Every row above is an `excluded` entry in the coverage table in
`tools/gen_matrix.go` (or, for Quilt, a name in `quiltUnavailable`), and none of
them is prose any more:

- `tools/gen_matrix_test.go` asserts `deep + excluded == declared` for every
  band, so a declared version cannot be silently dropped — it can only leave the
  grid by acquiring a reason.
- The same file asserts that every `quiltUnavailable` version leaves the shared
  row for a `_fabric` one and is still booted somewhere, and that no published
  list carries a version nothing can install.
- `scripts/test-jar-routing.sh` reads the table back with
  `go run . gen-matrix --coverage` and **re-probes every claim it can**: each
  excluded NeoForge line must still resolve to a beta build, and each excluded
  Forge version that is not marked *no build published* must still be
  unbootable. The day NeoForge promotes `21.9.16-beta`, the `contracts` job
  fails instead of the exclusion quietly outliving its reason.

The exclusions with no executable probe are the two never-published Forge
versions. The test asserts the reason is present; nothing offline can assert it
is still true, and only the promotions feed could — which is how `1.21.2` got
in, and how `1.14.2`/`1.14.3` left the range: the sweeps made the network call
for us.

The declared ranges the enumeration runs over:

| Loader | Property file | Keys |
|---|---|---|
| Fabric / Quilt | `gradle.properties` | `minecraft_range_114` `>=1.14 <1.19`, `minecraft_range_1192` `>=1.19.1 <1.20.3`, `minecraft_range_121` `>=1.20.3 <1.22`, `minecraft_range_26` `>=26.1 <26.3` |
| Forge | `forge/gradle.properties` | `minecraft_range_mc116` `[1.14.4,1.17)`, `minecraft_range_legacy` `[1.17.1,1.20.5)`, `minecraft_range_modern` `[1.20.6,1.21.6)`, `minecraft_range_eventbus7` `[1.21.6,26.3)` |
| NeoForge | `neoforge/gradle.properties` | `minecraft_range_neo_all` `[1.20.2,26.3)` |
| Babric | `babric/gradle.properties` | `minecraft_range_babric` `1.0.0-beta.7.3` — an exact version, not an interval, so there is nothing to enumerate. `java_range_babric` is `21`, `loader_version_babric` is `0.19.3` |
| BTA | `bta/gradle.properties` | `minecraft_range_bta` `["7.3","7.3.1","7.3.2","7.3.3","7.3.4","8.0","8.0.1"]` — an enumerated JSON array, never an interval, and written in the spelling fabric-loader **normalizes** BTA's release names to (`7.3_02` is compared as `7.3.2`). `TestBtaDeclaredTokensNormalizeToTheJarPredicate` in `tools/gen_matrix_test.go` derives it from the `bta7.3_0N` e2e tokens and fails if the two spellings drift. `java_range_bta` is `>=17`; `loader_range_bta` is `>=0.15.6-bta.7`, floored at the **oldest** fork any declared release bundles, while `loader_version_bta` — what the build compiles against — is `0.18.4-bta.11` |

To regenerate: `cd tools && REPO_ROOT=.. go run . gen-matrix --coverage` prints
the table as `band<TAB>state<TAB>version<TAB>reason`, with one `declared`,
`sampled`, `deep` or `excluded` line per version; `--publish` prints the
`jar<TAB>loaders<TAB>game_versions` rows the Modrinth listings are copied from.

### Some Tier 3 versions are demonstrably installable

This rules out "that version probably cannot run a server" as an explanation for
the remaining 15:

| Version(s) | Booted by | Not booted by |
|---|---|---|
| `1.14` – `1.14.3` | Fabric (`mc114_java8_fabric`) | Quilt, which has no build for them |
| `26.1.1`, `26.1.2` | Forge (`forge_eventbus7_java25`), NeoForge (`26.1.2`), and Fabric/Quilt since the #84 sweep | NeoForge on `26.1.1`, whose newest build is a beta |
| `1.16.1` – `1.16.4` | Forge (`forge_mc116_java8`), and Fabric/Quilt since the deep sweep | — |

Any Tier 3 version can still be run by hand:

```
make e2e VERSIONS="1.21.9" LOADER=neoforge
make e2e VERSIONS="1.19" LOADER=forge FABRIC_EXPECT_REFUSED=1
```

## Java floors

A Minecraft version has a Java **floor**, not a pin: compatibility with newer
JVMs is asserted by the grid above, not assumed. Two places are the exception,
and in both the extra constraint is a *ceiling*, not a floor. Forge `modern`
(`[1.20.6,1.21.6)`) boots on Java 21 and nothing above it — see
[Forge `modern` is Java 21 only](#forge-modern-is-java-21-only). The e2e
harness refuses a higher JVM there outright, with the verdict
`above-java-ceiling-21`, rather than letting it fail as a boot timeout;
`scripts/test-jar-routing.sh` asserts that refusal by running the harness. The
second is BTA's four oldest releases, whose bundled Mixin 0.8.5 cannot read Java
21 class files: `CEILING_JAVA=17` there, floor and ceiling at the same number,
and the crash that establishes it is HalpLibe's rather than this mod's — see
[BTA](#bta).
The floor table's single
executable home is the `case` statement in `scripts/e2e-run-one.sh` (query it
with `--print-java <version>`); `tools/floors_test.go` pins it against drift.

| MC range | e2e floor JVM | Note |
|---|---|---|
| `b1.7.3` (Babric only) | 21 | Not a continuation of the table below — a separate axis. The game is fifteen years older than every other row and would run on Java 6; the floor is 21 because the *jar* is Java 21 bytecode and the loader is upstream Fabric Loader `0.19.3`. `--print-java b1.7.3` returns `21`. Declared `java_range` is exactly `21`, with no forward-JVM row: Java 25 was never measured on this platform, so nothing here claims it |
| `bta7.3` – `bta8.0.1` (BTA only) | 17 | Another separate axis, not a continuation of it either — BTA's own release line, not Mojang's, which is why the tokens are prefixed. The game's classes are Java 8 bytecode; 17 is what the loader stack imposes, because BTA's `fabric-loader` fork sets the Mixin compatibility level to `JAVA_17` itself and the jar is compiled at 17. `--print-java bta7.3` returns `17`. Declared `java_range` is `>=17` and 17 is the only JVM this band boots; on the four releases bundling `0.15.6-bta.7` it is a ceiling as well, so no forward-JVM row is possible for the band as a whole |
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
- bta: `>=0.15.6-bta.7`, and this is the one loader range floored at something
  older than the build compiles against. Each BTA release **bundles its own
  `fabric-loader` fork** inside its server package — `0.15.6-bta.7` on `7.3`
  through `7.3_03`, `0.18.4-bta.10` on `7.3_04`, `0.18.4-bta.11` on `8.0` and
  `8.0.1` — so the declared floor has to be the oldest of them or the jar is
  refused outright on four of the seven, measured: *"requires version
  0.18.4-bta.11 or later of mod 'Fabric Loader', but only the wrong version is
  present: 0.15.6-bta.7!"* The ordering that floor relies on is the core version,
  `0.18.4 > 0.15.6`; the `bta.N` tail only ever decides `bta.10` vs `bta.11`. A
  predicate cannot express *whichever fork this package happens to ship*, so the
  e2e leg pins the exact fork per version instead and drift is caught there —
  `bta-loader-version-drift`.
- All four Fabric/Quilt eras declare the same Quilt Loader floor, `>=0.30.1`, and the same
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
developer pays for locally. Since #84 it is not part of any denominator: what
CI must cover comes from the declared ranges, not from the places a version is
named. This list is a convenience, and the only claim it carries is about local
cost:

- **T0 band** (1.20.3–1.20.6) and every 1.21.x release: exhaustive — the band
  is its boundaries.
- **26.x**: `26.1` and `26.2` only. `26.1.1`/`26.1.2` are skipped locally
  because mapping breaks land on minor boundaries and each extra version costs a
  full server download — CI boots both on the deep sweep since #84. Suspect a
  26.x patch? `make e2e VERSIONS="26.1 26.1.1 26.1.2 26.2"`.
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
| **The Babric row depends on one community mirror** | `files.betacraft.uk` is the only host of a b1.7.3 server jar; Mojang publishes none. The harness pins size and sha256 and fails loudly on any other bytes, but if that mirror goes away the leg cannot run at all and this row drops tier. No other row on this page depends on a third party's bytes; the BTA rows depend on BTA's own. Stated in advance, not discovered later | — permanent unless someone publishes a second source |
| **Babric has no config-behaviours leg** | Its standard leg proves the stock config — created at boot, matching the documented initial schema, `logArguments=false` logging the bare name. A seeded, non-stock config has never been booted on this loader. Four of the six loaders — Fabric, Quilt, Forge and NeoForge — have that leg; BTA is the other that does not | — |
| **Babric's command surface is bounded by the game** | The player seam sees `/me`, `/tell`, `/kill` and the op set on a vanilla server, plus any mod that dispatches after `handleCommand`. A mod registering by another route is invisible, and no configuration changes that. Not a defect and not fixable — b1.7.3 has no command registry to enumerate | — |
| **BTA's server packages have one publisher** | Every leg installs a `bta_*_server_<v>.zip` from `Turnip-Labs/bta-fabric-instance-repo` releases. They are BTA's own bytes, not a third-party mirror's, which makes this weaker than the Babric row above — but there is still no second source, and no first-party manifest CI can verify them against. Each of the seven is pinned by URL and sha256, re-checked on cache hits, failing as `bta-package-hash-mismatch` | — |
| **BTA has no config-behaviours leg** | Same hole as Babric's, for the same reason. Its standard leg proves the stock config; a seeded, non-stock config has never been booted on BTA. Four of the six loaders have that leg | — |
| **BTA's four oldest releases cannot run above Java 17** | `7.3` through `7.3_03` bundle Mixin 0.8.5, which cannot read Java 21 class files, so HalpLibe — shipped inside BTA's own package, nothing to do with this mod — fails to apply before the server starts. Measured on both sides: 7.3 crashes on 21, and the toolchain spike booted `bta8.0.1` there. The band therefore gets no forward-JVM row at all, because one could only ever cover three of seven | — upstream, and permanent for those packages |
| **BTA's command surface is bounded by the game** | Inherited from the Beta codebase: `/me`, `/tell`, `/kill` and the op set on a vanilla server, plus whatever mods dispatch through `CommandManager.execute`. Unlike Babric this is a Brigadier registry, so a mod that registers commands properly is seen; a mod that dispatches by another route is not | — |
| Tier 2 is not re-proven per PR | 115 pairs *(since the #84 sweep, then BTA)* can regress silently until the next manual dispatch run. The first 111 have been proven by a green dispatch — run 32578214596; the four BTA additions by run 32741435489 | — |
| Forge `1.21.1` had only a config-behaviours leg | It now has a standard `modern` band leg on every event as well | closed by [#57](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/57) |
| The Forge out-of-range refusal guard was never exercised | It runs on every non-`push` event, on the one bootable pairing that isolates a Minecraft range — `1.21.6` handed the `modern` jar. `1.17` and `1.20.5` remain unbootable, because Forge published nothing there | closed by [#56](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/56) |
| Forge and NeoForge had no forward-JVM coverage rows | Each has one now, `forge_java26` and `neo_fwd_java25`; NeoForge `1.21.1` on Java 25 has been booted and passed | closed by [#58](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/58) |
| Tier 3 is 15 (loader, version) pairs booted by no CI event | Down from 68 at `858714e` and 17 after #59. Support there is argued from declared ranges, not measured — but each of the 15 carries a written reason, and every part of that reason an offline job can check, `contracts` checks: the beta NeoForge builds and the unbootable Forge versions are re-probed, and the Quilt gap's grid consequence is asserted. What no offline job can check is the upstream fact itself — whether a loader has published a build is a network call, and `contracts` makes none | narrowed by [#84](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/84) |
| The coverage denominator is now decided | Every Mojang release inside a declared range — the same set the project publishes on Modrinth. #59 chose the narrower "every release the repository names"; #84 reversed that once the enumeration could be done offline. Recorded in [The denominator, settled](#the-denominator-settled) above | reopened and closed by [#84](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/84) |
| This wiki is a separate git repo with no CI | Nothing can fail when a number here drifts from the code — this page has drifted before and did again between `858714e` and `8dd09ec` | raised in [#59](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/59), not fixed |

### The config-behaviours leg

Four legs in `ci.yml`, one per loader, all pinned at or above `1.18`:
Fabric/Quilt on `1.21.11`, Forge and NeoForge on `1.21.1`. Each seeds
`config/commands-spy.json` before boot and swaps in its own four-assertion set,
because the default assertions all assume the stock config and would be wrong
against a seeded one. `E2E_CONFIG_VARIANT=1` in `scripts/e2e-entrypoint.sh` is
the switch. Babric and BTA have **no** config-behaviours leg; what is proven on
those two is narrower, and worth saying rather than leaving to be inferred. Its standard leg
asserts the stock-config behaviours directly, including that
`config/commands-spy.json` exists at boot and matches the documented initial
schema — but a **seeded, non-stock** config has never been exercised on Babric.
The same is true of BTA, which asserts the stock-config behaviours in its
standard leg and has never been booted against a seeded one. On all four loaders
that have the leg, it is now *additional* to a standard leg
at the same version; on Forge it was the only leg until
[#57](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/issues/57).

### Quilt below 1.18.2

**Closed upstream.** Quilt Loader below `0.30.1` never invoked the
`ModInitializer` `main` entrypoint on dedicated servers below Minecraft 1.18.2 —
silently, no crash, no exception. The gap was cosmetic: it cost the startup
banner and nothing else, because mixins are applied by SpongePowered Mixin
independently of entrypoint invocation, and every behavioural assertion passed on
every affected version — console, RCON, config-at-boot, player command included.

The affected set was every release Quilt publishes a build for from `1.14.4` to
`1.18.1` inclusive. **The boundary was `1.18.1`|`1.18.2`, not `1.17.1`|`1.18.2`.**
It was recorded as the latter until the #84 sweep booted `1.18` and `1.18.1` for
the first time (run 32578214596 and its predecessor 32576161823): both sat on the
failing side. They had been inside the declared range and booted by nothing, which
is the whole shape of Tier 3 — a claim nobody had measured turning out to be wrong
once someone did. An earlier version of this page listed only `1.14.4`, `1.16.5`
and `1.17.1`, then four versions; both were undercounts of the same kind.

Filed as [QuiltMC/quilt-loader#500](https://github.com/QuiltMC/quilt-loader/issues/500)
and fixed in quilt-loader **0.30.1** — *"[#500] Fixed server entrypoints not being
invoked for `<1.18`"*. The banner assertion was inverted to expected-absent rather
than skipped, so bumping the harness pin turned CI red on all four corners of the
band at once:

```
E2E 1.14.4 java8  FAIL quilt-entrypoint-gap-closed-update-docs
E2E 1.16.5 java8  FAIL quilt-entrypoint-gap-closed-update-docs
E2E 1.17.1 java17 FAIL quilt-entrypoint-gap-closed-update-docs
E2E 1.18.1 java17 FAIL quilt-entrypoint-gap-closed-update-docs
```

The mod now declares `quilt_loader >=0.30.1` on all four eras, the harness pins
0.30.1, and the inverted assertion and its `preLaunch` probe are both deleted.

Full analysis: [Version Boundaries and Root Causes → Quilt: the pre-1.18.2 entrypoint gap](Version-Boundaries-And-Root-Causes#quilt-the-pre-1182-entrypoint-gap).
The closed-out upstream report: [docs/quilt-entrypoint-gap-upstream.md](https://github.com/ashwalk33r/minecraft-fabric-commandsspy/blob/main/docs/quilt-entrypoint-gap-upstream.md).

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
| The BTA band's coverage table, both spellings | `cd tools && REPO_ROOT=.. go run . gen-matrix --coverage \| grep bta` for the e2e tokens; `grep minecraft_range_bta bta/gradle.properties` for what `depends.minecraft` declares |
| One leg locally | `make e2e VERSIONS="<version>" LOADER=<fabric\|quilt\|forge\|neoforge>`, `make e2e VERSIONS=b1.7.3 LOADER=babric`, or `make e2e VERSIONS=bta8.0.1 LOADER=bta` |
| A fresh full measurement | dispatch the `CI` workflow manually; `gh run view <id> --json jobs` yields the job names cited here |

Every jar, floor and band in the tables above was cross-checked against these
commands at `858714e` before publication, with zero mismatches against
`proven.csv`. The Babric row and every count it moved were recomputed the same
way against run 32564565629's tree: `gen-matrix` was run for both events and the
`GATED_PAIRS` / `TOTAL_JOBS` figures read off its output, not projected from the
change, and `--print-routing b1.7.3` was run for the jar and floor. The BTA
section and every count it moved were recomputed the same way again, on the
`feat/bta-loader-support` tree: `gen-matrix` for both events, `--print-routing
bta8.0.1` and `--print-java bta7.3` for the jar and floor, and
`gen-matrix --coverage | grep bta` for the band. The boot results are the BTA run
in the provenance table; the seven-version block quoted in that section is a
local `make e2e` sweep and says so.

### Why this page lists commands rather than asking to be trusted

This wiki is a **separate git repository with no CI attached**. Nothing here is
built, tested or linted; no check can fail when a number on this page drifts
away from the code it describes. That is not hypothetical — the predecessor of
this page stated the Quilt pre-1.18.2 gap as three versions when the gate in
`scripts/e2e-entrypoint.sh` matched four, and nothing caught it — and both
numbers were later wrong again, because the gate itself stopped at 1.17.x while
1.18 and 1.18.1 sat in the declared range unbooted.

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
