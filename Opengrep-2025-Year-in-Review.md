

## Summary

2025 was the foundational year for Opengrep as an independent project. With **1,116 commits** across **39 releases** (v1.0.0 → v1.14.0), the project established itself as a powerful, community-driven static analysis tool. Major achievements include **4 new programming languages**, groundbreaking **intrafile taint analysis with Higher-Order Function (HOF) support**, **full Windows native support**, and significant performance optimizations.

---

## New Programming Languages

### 1. Apex (Salesforce)
**Released: v1.7.0**

Comprehensive support for Salesforce's Apex language, built from the ground up.

---

### 2. Visual Basic .NET
**Released: v1.12.0**

Complete VB.NET support with a custom-built parser.

---

### 3. Elixir
**Released: v1.1.0+**

Full resurrection and enhancement of Elixir support.


---

### 4. Clojure
**Released: v1.14.0** 

Complete Clojure support including macro expanssion


---

## Intrafile Taint Analysis & HOF Support

**Released: v1.11.0**

The `--taint-intrafile` flag enables sophisticated cross-function taint tracking within a single file, with special support for Higher-Order Functions.

---

## Windows Native Support

**Continuous improvement throughout 2025**

- Build System: Nuitka Migration
- Windows-Specific improvements: Path handling, runtime, CI/CD etc

---

## Language-Specific Improvements

- [C# / .NET](https://github.com/opengrep/opengrep/wiki/Support-for-C%23) Extensive modernization effort including new syntax support, improved tainting support and bug fixes,
- Kotlin Taint Tracking Enhancements and bug fixes
- Dart Parser fixes and taint analysis enhancements
- Ruby Bug Fixes
- PHP Parser Enhancements, new syntax support 
- Scala Metavariable Support 
- Rust Parser enhancements
- JavaScript/TypeScript Template String Fixes and autofix support
- Java Bug Fixes 
- Dockerfile Improvements and bugfixes

## Performance Optimizations

- deduplication improvements
- matching optimizations
- taint matching optimization
- eliminated fixedpoint timeouts
- used tries instead of hashtables
- precompiled regexp
- improved thread safety
- improved memoization



### Benchmarking Infrastructure
- Revive perf benchmarks
- improved perf script
## CLI & Rule Options

### New CLI Parameters

```bash
--dynamic-timeout-base-time SECONDS
--dynamic-timeout-time-per-byte MICROSECONDS
--max-match-per-file NUMBER
--taint-intrafile
--inline-metavariables  # Include metavar values in output
--incremental-output    # Stream results as found
--force-exclude         # Apply exclude patterns to explicit files
--opengrep-ignore-pattern # Custom prefix for nosem comments
```

**Development/Debug:**
```bash
opengrep show dump-il FILE  # Dump IL representation
opengrep show dump-ast-html FILE  # HTML AST visualization
```

### New Rule Options

**Timeouts:**
```yaml
options:
  timeout: 30  # Per-rule timeout in seconds
  max_match_per_file: 100
```


---

## Output Format Improvements

- improved SARIF reporting to include intrafile results
- improved text reporting with better dataflow trace.


---

## Pattern Matching Enhancements

### Deep Matching
```
descend into LetPattern for deep expr matching
do not require (do ...) in patterns of expressions
```

### Ellipsis Improvements
```
clojure: fix deep ..., make (-> x ... e) match
elixir: allow ellipsis where a pair is expected
improve container patterns and AST_to_IL
```

## Infrastructure & DevOps

### Binary Distribution
- Install Script 
- Cross-platform: macOS and Linux
- Cosign signature validation
- POSIX-compliant sed calls
- Musl detection for Alpine Linux
- Version checking

**Static Linking:**
- macOS: Static linking for portability
- Linux: Musl binary for maximum compatibility

**Rolling Releases:**
- Cosign-signed assets
- Automatic signature validation

**PCRE Migration:**
```
pcre => pcre2

```


## Statistics

| Metric | Value |
|--------|-------|
| Total Commits | 1,116 |
| Releases | 39 |
| New Languages | 4 |
| Languages with HOF Support | 13 |
| PRs Merged | 400+ |
---

## Performance benchmarks.

We ran performance benchmark of the latest version of Opengrep against the semgrep and agaisnt the 13.1 version of opengrep. We chose [semgrep-rules](https://github.com/semgrep/semgrep-rules/tree/f0a382de1184139c5a356eb64ccd9bdfcc8ce526) for comparison. We considered also only the taint rules. We considered a number of common repos


### All semgrep rules

### Only taint rules

## Looking Ahead to 2026

The foundation laid in 2025 positions Opengrep for:

- **Expanded language support**: More languages, deeper analysis
- **Inter-file analysis**: Cross-file taint tracking
- **IDE integrations**: VS Code, JetBrains plugins
- **Performance**: Continued algorithmic improvements
- **Enterprise features**: Team workflows, CI/CD integrations
- **Community growth**: More contributors, more rules
