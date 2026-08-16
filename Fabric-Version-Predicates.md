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

## Implementation: Commands Spy v1.2.0

**Issue:** Mod declared support for both `1.21.x` and `26.x` using inline `||`:
```json
"minecraft": ">=1.21 <1.22 || >=26 <26.3"
```

**Error on Minecraft 26.2:**
```
[main/WARN]: Mod resolution failed
[main/INFO]: Immediate reason: [HARD_DEP_INCOMPATIBLE_PRESELECTED commandsspy 1.2.0 
  {depends minecraft @ [>=1.21 <1.22 || >=26 <26.3]}, ROOT_FORCELOAD_SINGLE commandsspy 1.2.0]
```

Fabric Loader couldn't parse the predicate correctly and rejected the mod as incompatible, even though Minecraft 26.2 should satisfy the second range.

**Fix (PR #16):**
```json
"minecraft": [
  ">=1.21 <1.22",
  ">=26 <26.3"
]
```

Now Fabric Loader correctly recognizes both ranges as valid, and resolves the mod on Minecraft 1.21.x and 26.x servers.

---

## References

- **Fabric Documentation:** [fabric.mod.json](https://docs.fabricmc.net/develop/loader/fabric-mod-json)
- **Issue #12:** Version detection failure on Minecraft 26.2
- **PR #16:** Fix Minecraft 26.2 compatibility predicate

---

## See Also

- [[Minecraft-Compatibility]]: Supported Minecraft versions for this mod
- [[Dependencies]]: Managing Fabric API and other mod dependencies
