# Loader Adding Playbook

## Overview

This page records why Quilt Loader support was added to
`minecraft-fabric-commandsspy`, and generalizes the process into a
repeatable playbook for adding the *next* loader.

Since it was written the playbook has been run four more times:
**Forge** (four jars), **NeoForge** (one band jar), **Babric** (one
jar, one Minecraft version) and **BTA** (one jar, seven releases of a
forked game) all shipped, so the mod now supports six loaders. Which
Minecraft and Java versions each of them covers is
recorded in [Supported Versions](Supported-Versions), not here. The
Quilt walkthrough below is still the worked example, and Part 1 still
applies to whatever comes next (Ornithe/Legacy Fabric, a Java agent).

Babric is the run that stressed Part 1 hardest, and the five entries
added to the end of Part 3 are its doing. It was the first target with
no first-party server distribution at all, the first where the *game*
predated half the things the harness asserts, and the first where two
loader lineages could load the same artifact.

**BTA is the fourth run, and the first where the target is a fork of the
game rather than a loader for it.** Three things it stressed had no
analogue in the three runs before it, and the three entries at the very
end of Part 3 are its doing: every release bundles its own loader fork
*and* its own wire protocol, so several things the harness had always
treated as per-loader constants turned out to be per-release; the loader
normalizes the declared game version, so the name a release is published
under and the string a predicate is compared against are two different
spellings of it; and the upstream server package ships another mod
inside its own `mods/`, which broke an assertion by making it pass
judgement on somebody else's code.

- **Part 1** is loader-agnostic — read it first for any new loader,
  before touching code.
- **Part 2** is this repo's concrete implementation pattern — the
  actual files, knobs, and naming conventions a new loader's support
  should mirror.
- **Part 3** is empirical pitfalls found only by actually running
  things in real CI, not by reading docs.

## Part 1 — the generic decision framework

Before writing any code, answer these in order. Each answer changes the
scope of everything downstream.

### 1. Does the mod already work on the new loader, unmodified?

Many loaders are forks or compatibility-layer-based: they can load a
jar built for a *different* loader's metadata format without any
change on the mod's side. Check:

- Does the new loader ship a compatibility shim for the loader this mod
  already targets? (Quilt Loader ships a Fabric-compat layer that reads
  `fabric.mod.json` directly.)
- Does the mod depend on that OTHER loader's higher-level API (not just
  its raw loader), and does the new loader's compat layer cover that
  API too, or only the raw loader?
- Search the new loader's own "known incompatible mods" list (most
  loaders with a compat story publish one) for mods with a similar
  dependency profile (same API surface, same entrypoint style) to this
  one — that's a strong signal, not a guarantee.

If the mod already works unmodified, the "support" question is no
longer "does it run" — it's "should we make an explicit, testable claim
that it does." That's a much smaller project than a native integration,
and the next question decides whether to even do that much.

### 2. What does "supporting" the loader actually buy?

Enumerate concretely, don't assume:

- **Store badge accuracy** — can the distribution platform (Modrinth,
  CurseForge, etc.) show a "supports X" tag truthfully without native
  metadata, or does it require loader-specific metadata to auto-detect
  compatibility?
- **A verified claim vs. an assumed one** — "probably works because the
  compat layer usually works" is not the same as "e2e-tested against a
  real server boot of that loader." If the project's existing loader
  support is e2e-verified (not just asserted in prose), matching that
  rigor for the new loader is the honest bar to clear, per this
  project's own precedent.
- **Loader-exclusive APIs** — does the mod want anything the new loader
  offers that its current loader doesn't? If not, this reason doesn't
  apply and shouldn't be invented to justify extra work.
- **Ecosystem health / maintenance status** — is the new loader's own
  standard-library/API ecosystem still active, or has it been
  deprecated (check loader's own "past projects"/changelog pages, not
  just its marketing homepage)? A discontinued companion library
  changes the cost-benefit a lot.

Write the answer down before proposing any code. If the honest answer
is "nothing beyond a badge," that bounds the whole project to metadata
+ verification, not a native rewrite.

### 3. What's the technical shape of "native" support, if warranted?

- **Metadata schema**: does the new loader require its own manifest
  file (separate from the current one), or does it read the existing
  one? If a new file is required, get the EXACT schema from the
  loader's own spec/RFC — not a blog post — including which fields are
  actually required vs. commonly-copied-but-optional. Verify by
  building and inspecting the rendered file, not by trusting the
  written schema alone (see Part 3 for why).
- **Does the new manifest coexist with the old one in the same
  artifact**, or does its presence change how the OLD loader treats the
  jar? Verify from the OLD loader's own discovery source (does it even
  notice a file it doesn't recognize?) and the NEW loader's discovery
  source (does it prefer its own manifest and ignore the other, or try
  to merge them?). Don't assume either direction.
- **Build-time dependency vs. runtime-only claim**: does supporting the
  new loader require compiling against a new loader-specific library
  (a new Gradle/build dependency), or is it purely a declarative
  metadata addition with zero new compile-time dependency? The latter
  is far cheaper and should be preferred whenever the mod doesn't
  actually consume the new loader's exclusive APIs.
- **Version/floor semantics**: does the new loader publish its own
  compatibility matrix (which of ITS versions work with which game
  versions), independent of the current loader's matrix? Never assume
  the new loader's floor per game-version-era is identical to the old
  loader's — verify empirically per era, the same way the existing
  loader's floors were originally pinned.

### 4. What does verifying it in CI actually require?

- Can the existing test/e2e harness boot a real server under the new
  loader, or does the new loader need its own install/launch mechanism
  (its own installer tool, its own launch-jar format, its own
  fetch/mirror API)? Get this from the loader's own installer source or
  docs, and prototype the exact CLI invocation manually before wiring
  it into any script.
- Does the new loader's install tooling have its OWN runtime
  requirement (e.g. needs a newer JVM to run the installer) that
  differs from the JVM the mod itself needs to run under for some
  version bands? If so, the install step may need to run somewhere
  OTHER than inside the same container that boots the game server —
  see Part 2's "host-side install" pattern, which exists specifically
  to solve this class of problem generically, not just for one loader.
- Is the new loader's launch artifact a **fat jar** (self-contained) or
  a **thin jar** (a manifest `Class-Path` pointing at sibling files)? Do
  not assume — inspect the actual installer output's `MANIFEST.MF`.
  Getting this wrong silently breaks the boot with a
  `Could not find or load main class` error that looks like a metadata
  problem but isn't.
- What's the actual added CI cost (job count, wall-clock) of testing
  every currently-supported version on the new loader too? If the
  project already has a version × Java-floor matrix, the honest way to
  add a loader is as an **orthogonal axis** crossed into the existing
  matrix — not a hand-maintained parallel matrix that WILL drift from
  the original one. See Part 2 for exactly how this repo does that
  without touching its matrix-generation source of truth.

### 5. Decide the scope, and say so explicitly

Three viable scopes, roughly in order of cost:

1. **Documentation only** — one paragraph noting the compat-layer claim
   with citations, no code change, no CI change. Appropriate when the
   answer to §2 is "nothing beyond a mention" and the mod has no
   loader-specific risk profile.
2. **Metadata + one-off manual verification** — add the native manifest
   if the platform badge genuinely needs it, smoke-test once manually,
   document the result. No permanent CI addition.
3. **Metadata + full CI verification, matching the existing loader's
   coverage** — the rigorous option: every currently-supported version
   gets a real boot under the new loader in CI, same as the existing
   loader. This is the right choice when the project's own culture
   already treats "supported" as "CI-proven" for its existing loader
   (check: does the existing loader's support come from real e2e
   assertions, or from an unverified claim in a table? Match that bar,
   don't invent a lower one for the new loader).

Whichever is chosen, write it down as a short design note before
touching code, and get it reviewed (by a human, or — if operating
autonomously — by an independent research/decision pass) before
committing to the CI-cost implications of option 3.

### 6. Expect and handle a genuine upstream gap

Real loaders have real, sometimes silent, version-specific bugs or
limitations that no amount of reading fixes — only running the actual
thing surfaces them. When one is found:

- **Characterize it precisely**: which versions, which symptom, does it
  crash or fail silently, what's the actual user-visible impact (not
  just the log-line difference)?
- **Rule out a fix first**: check the loader's own issue tracker and
  changelog across several of its versions for the specific code path
  involved (not just the feature name) before concluding it's
  unfixable. Diff the relevant source across loader versions if
  possible — a byte-identical code path across many releases is strong
  evidence the defect isn't loader-version-selectable.
- **Don't hide it, and don't silently exclude the affected versions
  from testing either** — both are dishonest in opposite directions. If
  the user-visible function is unaffected (verify this specifically,
  don't assume), keep the affected versions in the verification matrix
  and assert the SPECIFIC gap as an expected condition, not a masked
  pass. That way CI stays a real, verifiable signal in both directions:
  it fails loudly if the gap ever appears where it shouldn't, and it
  fails loudly again the day upstream fixes it and the assertion
  becomes stale.
- Document the gap where the version/compatibility matrix already
  lives, with the evidence trail (what was tested, what was ruled out,
  links to any upstream issue if one exists or was filed).

## Part 2 — this repo's concrete pattern (mirror this for the next loader)

Quilt Loader was added as a case study; here is exactly what touched
what, so the next loader's support can follow the same shape.

**Metadata** (`src/main/resources/<loader>.mod.json` or equivalent):
- One shared template file, rendered per era via Gradle `processResources`
  `filesMatching(...) { expand ... }`, exactly like the existing
  `fabric.mod.json` handling in `build.gradle`. Reuses the SAME
  `minecraft_range_<suffix>`/`java_range_<suffix>` properties already
  computed for the existing loader; only a `<loader>_loader_range_<suffix>`
  property was newly needed per era in `gradle.properties`.
- No new Gradle *dependency* was added — the mod doesn't compile against
  the new loader's libraries, only declares runtime compatibility in the
  metadata file. Keep it that way unless the mod actually consumes the
  new loader's exclusive APIs (see Part 1 §3).
- Verify the rendered output by building all targets and unzipping the
  jar to inspect the actual `<loader>.mod.json` — never trust the
  template alone (a schema detail was wrong on paper and only caught
  this way; see Part 3).

**Loader as an axis, not a fork of the harness**:
- `Makefile`: one `LOADER ?= fabric`-style variable, validated, threaded
  through the existing version/Java-override knobs (mirrored into the
  result/log-file key construction so runs never collide across
  loaders), defaulting to the ALREADY-existing loader so nothing about
  current behavior changes when the variable is left unset.
- `scripts/e2e-run-one.sh` / `scripts/e2e-entrypoint.sh`: a single
  `LOADER` env var branches the jar-fetch/install/launch logic; every
  other assertion (console/RCON/player command logging, era-specific
  literals) is loader-agnostic and untouched.
- `tools/gen_matrix.go` (the version/band matrix generator) was
  deliberately left untouched — the loader axis does not belong in
  band/version generation. It's crossed in purely at the CI-workflow
  level (see next point). One caveat since the single-workflow
  restructure: `tools/gen_matrix_test.go` pins TOTAL_JOBS with
  loader-aware arithmetic (2 caller jobs per fabric-band pair — one
  `-fabric`, one `-quilt` — 1 per single-loader forge pair, plus the
  fixed jobs), so adding a loader or a fixed job means bumping those
  pinned constants, even though band generation itself stays
  loader-free. **This held for Quilt but did not survive Forge and
  NeoForge:** both need version lists the Fabric bands cannot express
  (Forge's four mapping/EventBus eras, NeoForge's 1.20.2 floor), so
  `gen_matrix.go` now emits loader-specific bands of its own
  (`forge_*`, `neo_*`). The rule that generalizes: a loader
  that rides the existing jars stays out of band generation; a loader
  with its own jars and its own version boundaries has to enter it.
  **Babric confirmed the rule at the other extreme**: its own jar, its
  own Java floor and exactly one version, so it gets a band
  (`babric_java21`) even though that band can never have more than one
  entry. **BTA is the same shape with the sample switched back on**: its
  own jar, its own Java floor, and a version axis that is neither one
  point nor a Mojang interval but a typed list of seven release names,
  so `bta_java17` boots three on `pull_request` and all seven on
  `workflow_dispatch`. Watch the arithmetic when you add one — a new
  loader moves `TOTAL_JOBS` **twice**, once through its band's pairs and
  once through the fixed-job count, because its build job joins the
  fixed set. Babric took fixed jobs 25 → 26 and added one caller pair,
  for +2 jobs per event; BTA took them 26 → 27 and added three caller
  pairs on a pull request and seven on a dispatch, for +4 and +8. Read
  both off `gen-matrix` for each event rather than deriving them — the
  band term and the fixed term move independently.
- **CI job-group visibility**: give each loader its own workflow-level
  input to the reusable stage workflow (`loader:` as a
  `workflow_call` input, not a `strategy.matrix` dimension inside it),
  and call that reusable workflow TWICE per band (`<band>-fabric`,
  `<band>-quilt`) from the top-level workflow (now the single
  `.github/workflows/ci.yml`, which absorbed the old build workflow).
  This makes each loader
  render as its own separate, collapsible job group in the Actions UI
  instead of interleaving both loaders' rows inside one shared group —
  worth the mechanical duplication of `needs:` chains for the
  legibility win. Each band's `needs:` list must include BOTH loader
  variants of every prior band, so stage ordering still holds across
  loaders; the two loader variants of the *same* band have no
  dependency on each other and run fully in parallel. Since the
  single-workflow restructure, that same `needs:` list also carries
  `contracts` (band outputs are read from
  `needs.contracts.outputs.*`) and every single-jar build job
  directly — a new loader's stage jobs must copy the full list, and a
  new *build* job must additionally be added to the "Build" aggregator
  job's `needs:` (main's required status check) and export
  `artifact-url` as a job output for its grouped log.
- **Host-side install, not in-container**: when the new loader's own
  install tooling needs a JVM newer than what some server-under-test
  containers ship, run that install step from the *host* orchestration
  script (a disposable one-off container pinned to whatever JVM the
  installer needs), populate the SAME host-side cache directory the
  existing loader's fetch path already uses (one cache-key segment
  added), and bind-mount the result read-only into the actual
  server-under-test container. The server container itself then only
  ever *copies* pre-installed files — it never runs the installer and
  never needs a second JVM bundled into its image. This generalizes
  directly to any future loader with the same JVM-mismatch problem.

**Docs**: the version/compatibility matrix doc gained one section per
loader (floors, any known gap, citation trail); the e2e-harness doc
gained one section describing that loader's specific fetch/install
mechanism as a sibling to the existing one; the CI doc's staged-matrix
description got the loader-axis note; the top-level compatibility table
gained one column.

## Part 3 — pitfalls only real execution surfaces (check these for the next loader too)

- **A schema field described as required online may have a silent
  fallback if omitted — that fallback can be a hard load failure, not a
  warning.** Always confirm required fields against the loader's own
  parser source or an accepted spec document, not secondary sources,
  and always build-and-inspect the rendered artifact.
- **"Fat jar" is not a safe default assumption for an installer's launch
  artifact.** A thin jar with a manifest `Class-Path` pointing at a
  sibling `libraries/` directory looks identical to a fat jar until you
  actually try to launch it standalone (copying only the launch jar,
  without its sibling directory, fails with a *"Could not find or load
  main class"* error that reads like a metadata/entrypoint bug, not a
  missing-files bug). Always carry the WHOLE installer output tree, not
  just the top-level jar(s), unless you've confirmed by inspecting the
  manifest that it's genuinely self-contained.
- **A container run without explicit host-user mapping can silently
  work in a local Docker Desktop environment and silently break on a
  real Linux CI runner**, because Desktop's bind-mount layer often
  papers over root-vs-host-user ownership in ways a native Linux daemon
  does not. If a script later tries to clean up (`rm -rf`) files a
  container wrote into a bind mount, and that container ran without a
  `--user <uid>:<gid>` mapping, expect a `Permission denied` under
  `set -e` that kills the whole script — and expect it to pass every
  local test and only appear once real CI runs it. Map the user
  explicitly on every one-off container that writes into a host bind
  mount, as a default habit, not just when something breaks.
- **A loader's entrypoint-invocation mechanism can have a genuine,
  version-range-specific, completely silent gap** (no crash, no
  exception, just a callback that never fires) that is orthogonal to
  whether the mod's other injection mechanisms (e.g. bytecode-level
  hooks) work fine on the same versions. Don't assume "it boots and the
  main feature works" implies "every declared entrypoint fired" — check
  each category of loader-mediated behavior independently across the
  full version range before declaring support complete.
- **When main-branch state moves during a long-running task** (someone
  else merges related work while you're mid-implementation), rebase
  onto the moved target rather than pushing a stale base — check
  `git log <local-branch>..origin/main` before opening a PR, not after.

### Five more, from the Babric run

The four above were found by Quilt, Forge and NeoForge — three modern
loaders on modern Minecraft. Babric is a Fabric fork for a fifteen-year-old
game, and it broke assumptions none of those three could reach.

- **A target platform may have no first-party server distribution at
  all.** Before scoping a CI leg, check that the game version's own
  manifest actually carries a server download — do not assume one exists
  because every version you have worked with had one. Mojang's
  `version_manifest_v2` entry for Beta 1.7.3 carries a `client` key and
  nothing else. If there is no first-party jar, the leg must fetch a
  hash-pinned artifact from whatever community mirror hosts one, and the
  wiki must say **whose bytes they are** and that the row drops tier if
  that mirror disappears. Do not let a single-source dependency ride in
  as an implementation detail.
- **Assertions keyed on modern server behaviour silently do not apply on
  old ones.** An `eula.txt`, an RCON listener, a seconds-formatted ready
  line and a modern `server.properties` key set are all *assumptions*
  that four modern loaders never falsified. Beta 1.7.3 has none of them:
  no EULA file, no RCON at all, `Done (13105814836ns)!` where the matcher
  expects `Done (12.345s)!`, and fifteen properties keys none of which are
  the modern ones. Re-derive each against **real output from the actual
  version**, not by adapting the existing branch by eye. The failure mode
  is a matcher that never fires, which looks like a broken server rather
  than a broken assertion.
- **When a platform lacks a capability another loader's assertion tests,
  assert the absence rather than skipping the assertion.** A skip is
  invisible in the normative record — it reads on the wiki as a row that
  simply is not there. A proven absence is a row, and it fails loudly the
  day the capability appears. Babric's RCON check asserts no `rcon.*` key
  in the properties file the server rewrites at boot and nothing answering
  on the RCON port, and fails as `babric-rcon-appeared-update-docs`.
- **Pin the loader version in the leg when two lineages can load the same
  artifact.** Babric's own loader fork is frozen at `0.15.6-babric.2`
  while the live path serves upstream `0.19.3`, and both will load the
  jar. Without a pin, drifting onto the frozen fork produces a green leg
  that proves something other than what was intended. The leg asserts the
  banner and fails as `babric-loader-version-drift`.
- **A hardcoded literal that changes across eras is worse than a missing
  one, because it fails as silence.** The console source name is `CONSOLE`
  on Beta 1.7.3 and `Server` on 1.14+; both come from the game's own
  `CommandOutput.getName()`. Ten hardcoded `[Server]` literals in
  `scripts/e2e-entrypoint.sh` had to be parameterised — and several of the
  greps were **single-quoted**, so the substitution would not have
  expanded and the assertion would have matched nothing while reporting
  nothing wrong. Grep for era-varying literals as a step of its own, and
  check the quoting of every one you parameterise. The same trap applies
  downstream: anyone grepping this mod's output across loaders with a
  pattern written for `[Server]` gets zero Babric matches and no error.

### Three more, from the BTA run

Babric's five came from a platform that was old. BTA's come from a
platform that is *plural*: seven releases of a forked game, each cut as
its own self-contained server package, which is a shape none of the four
earlier runs had.

- **A platform whose every release bundles its own loader fork turns
  loader facts into per-release facts.** Check what the install artifact
  actually contains before deciding which knobs are constants. BTA's
  packages ship `fabric-loader` `0.15.6-bta.7` on three releases,
  `0.18.4-bta.10` on one and `0.18.4-bta.11` on two, and each fork drags
  its own Mixin with it. Two consequences follow and neither is
  optional. First, the jar's declared loader range must floor at the
  **oldest** fork in the declared set, not at the one the build compiles
  against — declaring the newest refused the mod outright on four of
  seven, measured, and a predicate cannot express *whichever fork this
  package happens to ship*, so the e2e leg pins the exact fork per
  version instead and drift is caught there. Second, the *JVM* can be
  per-release too: the older Mixin cannot read Java 21 class files, so
  those releases have a ceiling equal to their floor, and a forward-JVM
  row for the band is not merely unmeasured but impossible. Assume
  nothing is uniform across a version line until the packages say so.
- **A loader that normalizes the declared game version makes the release
  name and the predicate two different strings.** Verify what the loader
  *compares*, not what the boot banner *prints* — they can differ, and
  the failure is a flat refusal with a message that names both. BTA
  publishes `7.3_02`; fabric-loader normalizes that and matches
  `depends.minecraft` against `7.3.2`. The e2e tokens must keep the
  release name, because that is what names the asset to download; the
  jar metadata must carry the normalized form. Keep both spellings, put
  a test between them that derives one from the other, and write both
  into the wiki side by side — a reader who sees only one will type the
  wrong one.
- **An upstream that ships another mod inside its own server package
  will break assertions that were exact until then.** BTA's release zip
  carries HalpLibe in `mods/`, and its client-only mixins warn
  `@Mixin target net.minecraft.client.Minecraft was not found` on every
  dedicated-server boot. The harness's missing-mixin-target grep was
  unqualified — correct on every platform whose `mods/` contains only
  our jar — so it read a foreign mod's warning as ours and failed a leg
  whose console command demonstrably logged. The fix is to qualify the
  pattern with this mod's own id, and to narrow that qualification to
  the one platform that needs it rather than weakening an assertion that
  is exact everywhere else. Before writing any assertion over a log,
  list what else is in `mods/`.
