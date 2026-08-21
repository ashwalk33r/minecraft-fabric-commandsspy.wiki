# Fabric Version Predicates: Arrays vs Inline Operators

## Overview

Fabric Loader uses **semantic version predicates** in `fabric.mod.json` to declare which Minecraft versions a mod supports. This page explains the correct syntax and why certain patterns fail.

## Quick Reference

**✅ Correct (array of predicates):**
```json
"minecraft": [
  ">=1.21 <1.22",
  ">=26 <26.3"
]
```

**❌ Incorrect (inline `||` operator):**
```json
"minecraft": ">=1.21 <1.22 || >=26 <26.3"
```

---

## Why Arrays Work, Inline `||` Doesn't

### The Problem

Fabric Loader's dependency resolver **does not support the `||` (OR) operator inside a single version predicate string**. The `||` syntax is **not defined** in Fabric's version predicate grammar.

When you use `||` in a single string:
```json
"minecraft": ">=1.21 <1.22 || >=26 <26.3"
```

Fabric Loader tries to parse the entire string as a single predicate. It encounters `||`, which it doesn't recognize, and the parse fails silently or produces incorrect matching logic. This breaks mod resolution even though the intent is clear to humans.

**Result (Issue #12):** A mod declared as supporting both `1.21.x` and `26.x` fails to load on Minecraft 26.2, because the version constraint isn't parsed correctly.

### The Solution: Arrays

Fabric Loader's supported syntax for "OR" logic is a **JSON array of independent predicates**:

```json
"minecraft": [
  ">=1.21 <1.22",
  ">=26 <26.3"
]
```

**How it works:** Fabric Loader treats the array as a set of independent constraints. A dependency is satisfied if **any one** of the predicates matches. This provides the "OR" semantics without requiring an operator.

**Example resolution:**
- Minecraft 1.21.1: matches first predicate `>=1.21 <1.22` ✅
- Minecraft 26.2: matches second predicate `>=26 <26.3` ✅
- Minecraft 1.20: matches neither ❌

---

## Reference: Fabric Version Predicate Syntax

### Single Predicate (string)

A single predicate is a string matching one semantic version range:

```json
"minecraft": ">=1.21 <1.22"
```

**Supported operators:**
- `*` — any version (wildcard)
- `>=X.Y.Z` — greater than or equal
- `<X.Y.Z` — strictly less than
- `~X.Y.Z` — compatible release (Fabric semver: `>=X.Y.Z <X.Y+1.0`)
- `^X.Y.Z` — caret range (Fabric semver: `>=X.Y.Z <X+1.0.0`)

**Examples:**
```json
"minecraft": "*"                    // any version
"minecraft": "1.21.1"               // exact version only
"minecraft": ">=1.21 <1.22"         // range: 1.21.x
"minecraft": "~1.21.1"              // 1.21.1 to <1.22
```

### Multiple Predicates (array)

An array of predicates provides OR semantics:

```json
"minecraft": [
  ">=1.21 <1.22",
  ">=26 <26.3"
]
```

The dependency is satisfied if the game version matches **any** predicate in the array.

**Best practice:** Use when supporting multiple major version families or non-contiguous ranges.

---

## When to Use Arrays

Use an array when:

1. **Supporting multiple major versions:** e.g., `1.21.x` AND `26.x`
   ```json
   "minecraft": [">=1.21 <1.22", ">=26 <26.3"]
   ```

2. **Supporting non-contiguous versions:** e.g., `1.20.1` AND `1.21+`, but not `1.20` or `1.20.2-1.21.0`
   ```json
   "minecraft": ["1.20.1", ">=1.21"]
   ```

3. **Clarifying mod availability across major releases:** Developers reading the metadata immediately see all supported families.

Use a single predicate when:

1. **Supporting a single contiguous range:** e.g., all `1.21.x` versions
   ```json
   "minecraft": ">=1.21 <1.22"
   ```

2. **Supporting everything from a minimum version onward:** e.g., 1.21+
   ```json
   "minecraft": ">=1.21"
   ```

---

## What this repository actually ships

The inline-`||` failure above is history. The shipped metadata no longer needs
OR semantics on the Fabric side at all, because the mod is split into era jars
and **each jar declares one contiguous range**.

### `fabric.mod.json` — one templated range, a string

`src/main/resources/fabric.mod.json` declares:

```json
"minecraft": "${minecraft_range}",
```

`processResources` in `build.gradle` substitutes
`minecraft_range_${propSuffix}` from `gradle.properties`, so which range lands
in the jar is decided by which era jar is being built:

| Era jar | `gradle.properties` key | Value |
|---|---|---|
| `mc114` | `minecraft_range_114` | `>=1.14 <1.19` |
| `mc1192` | `minecraft_range_1192` | `>=1.19.1 <1.20.3` |
| `mc121` | `minecraft_range_121` | `>=1.20.3 <1.22` |
| `mc26` | `minecraft_range_26` | `>=26.1 <26.3` |

The `1.21.x || 26.x` case that produced issue #12 no longer arises: `1.21.x` is
the `mc121` jar's business and `26.x` is the `mc26` jar's, and neither jar's
declared range is discontiguous.

### `quilt.mod.json` — the array form, and it is an AND

The array shape survives only on the Quilt side, and it does **not** mean what
the Fabric array means. `src/main/resources/quilt.mod.json` declares:

```json
{ "id": "minecraft", "versions": { "all": ${minecraft_versions} } },
```

`build.gradle` builds `minecraft_versions` by splitting the *same* single
Fabric range string on whitespace:

```groovy
def minecraftVersionsJson = groovy.json.JsonOutput.toJson(minecraftRange.trim().split(/\s+/) as List)
```

So `>=1.20.3 <1.22` becomes `[">=1.20.3", "<1.22"]`, and Quilt's `all` key
requires **every** element to match — a conjunction expressing one range, not
a disjunction expressing several. A Fabric array of the same two strings would
mean the opposite. Do not copy one into the other.

Which jar is in force on Quilt is also not obvious: once a `quilt.mod.json` is
present in a jar it takes precedence and Quilt ignores that jar's
`fabric.mod.json` entirely, while Fabric Loader ignores `quilt.mod.json`
entirely. Both files ship in the same jar, templated from the same values.

### The ranges are asserted, not merely declared

A Minecraft version falling in none of the four ranges must be **refused** by
the loader, not merely skipped by CI. `1.19.0` is the live example, and a
dedicated e2e leg boots it and asserts the refusal on both loaders. See
[Supported Versions → Refused, by assertion](Supported-Versions#refused-by-assertion).

### History: issue #12

Version 1.2.0 shipped a single jar declaring both families with an inline `||`:

```json
"minecraft": ">=1.21 <1.22 || >=26 <26.3"
```

which Fabric Loader rejected on Minecraft 26.2:

```
[main/WARN]: Mod resolution failed
[main/INFO]: Immediate reason: [HARD_DEP_INCOMPATIBLE_PRESELECTED commandsspy 1.2.0
  {depends minecraft @ [>=1.21 <1.22 || >=26 <26.3]}, ROOT_FORCELOAD_SINGLE commandsspy 1.2.0]
```

PR #16 replaced it with the Fabric array form. The era-jar split that came
later removed the need for an array on the Fabric side altogether; the syntax
reference above remains correct for anyone who does need one.

---

## References

- **Fabric Documentation:** [fabric.mod.json](https://docs.fabricmc.net/develop/loader/fabric-mod-json)
- **Issue #12:** Version detection failure on Minecraft 26.2
- **PR #16:** Fix Minecraft 26.2 compatibility predicate
- **[Supported Versions](Supported-Versions)** — which ranges are proven, and how
