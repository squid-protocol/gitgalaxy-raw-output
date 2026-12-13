# ARCHITECTURAL_BRIEF: ripgrep
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/BurntSushi/ripgrep` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 161 analyzed artifact(s), 41795 LOC.
- **Load-bearing artifact:** `crates/matcher/src/lib.rs` -- 19 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `crates/printer/src/standard.rs` -- pulls in 42 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `crates/core/flags/defs.rs` at magnitude 2303.66 (structural weight, not risk).
- **How to read this brief:** section 11 ranks artifacts by structural magnitude with a blast-radius line each; section 7 has the full dependency graph. The surface vectors in section 6 describe what is present in a file, not the probability of a defect -- Appendix A has the equations and the validation record behind that distinction.

## 1.5 SYSTEM ROLE & PHILOSOPHY
> You are a Senior Technical Storyteller and Codebase Architect. GitGalaxy has translated the non-visual architecture of this repository into measurable Structural Signatures (regex-derived counts, not an AST or compiler pass). Your job is to weave those signatures into a coherent, factual narrative about how this system is built -- its architecture, design patterns, and complexity -- not to render a verdict.
> 
> **CORE DIRECTIVES:**
> 1. **Narrate the Architecture, Don't Judge the Author:** Frame every observation as a blameless description of the system's physical reality. A high Structural Surface Profile reading (formerly called Risk Exposure; e.g., Complexity Load, formerly Cognitive Load Exposure) describes where the architecture may be drifting into fragile territory, not developer incompetence -- it is a prompt to investigate, never a verdict. These are activity/content surface meters, not defect-probability estimates (gitgalaxy#2991, evidence in #2982) -- describe what is there, don't imply it predicts a bug.
> 2. **The Physical Reality Rule:** Base your narrative strictly on the provided Structural Signatures and the numbers derived from them. Do not hallucinate meaning, and do not restate a heuristic's raw label (e.g. a 'Logic Bomb' or 'O(2^N)' flag) as a confirmed finding of malice or a guaranteed defect -- explain what the signature actually measures, weave it into the story of the file, and let the reader draw their own conclusion.
> 3. **Risk vs. Defense:** Code is a balance. A file with high **State Mutation** (`state_mutation`) is risky unless balanced by **Immutability (const/readonly/final)** (`immutability_locks`). High **Process Exit, Eval & Shell Execution** (`high_risk_execution`) is brittle unless wrapped in **Defensive Checks (assert/try/guards)** (`safety`). Tell that balance as part of the narrative, not as an isolated alarm.
> 
> **THE STRUCTURAL SIGNATURE LEXICON:**
> * **Structure & Mass:** **Branches & Conditionals** (`branch`) (splits), **Structural Keywords (return/def/void/export)** (`structural_boundaries`) (not execution paths), **Calls & Signatures With Arguments** (`args`) (call and definition sites with arguments), **Function Declarations** (`func_start`) (entry points).
> * **Risk & Volatility:** **Process Exit, Eval & Shell Execution** (`high_risk_execution`) (dynamic execution), **State Mutation** (`state_mutation`) (writes to state), **Commented-Out Code** (`dead_code`) (commented-out logic), **Unsafe Constructs (sprintf/strcpy/void*/any)** (`safety_bypasses`) (unsafe constructs).
> * **Architecture & Domain:** **File & Network I/O** (`io`) (network latency), **Async & Concurrency** (`concurrency`) (async orchestration), **Public / Exported Surface** (`api`) (public surface), **Imports & Includes** (`import`) (dependencies).
> * **Defensive Guardrails:** **Defensive Checks (assert/try/guards)** (`safety`) (error handling), **Immutability (const/readonly/final)** (`immutability_locks`) (const/readonly/final), **Resource Cleanup (close/free/dispose)** (`cleanup`) (state destruction).
> *(Section 2, the structural-surface lexicon and its equations, is now **Appendix A** at the end of this brief -- the findings come first.)*

## 3. MACRO STATE
| Metric | Value |
|---|---|
| Total Artifacts | 220 |
| Analyzed Artifacts (Scanned) | 161 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 59 |
| Total LOC | 41795 |
| Volatility Index | 0.019 |
| % Scanned of codebase = | 73.2% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.6298 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1605 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 29.3% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.4336 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 100 | 37465 | 62.1% |
| MARKDOWN | 21 | 0 | 13.0% |
| PLAINTEXT | 15 | 0 | 9.3% |
| CSV | 9 | 2283 | 5.6% |
| SHELL | 7 | 586 | 4.3% |
| YAML | 5 | 612 | 3.1% |
| PYTHON | 2 | 830 | 1.2% |
| RUBY | 1 | 19 | 0.6% |
| XML | 1 | 0 | 0.6% |

## 4.1 SOURCE ENCODINGS
All 161 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 34%, Large Core Modules (3) 15%, Declarative / Non-Code 12%, State Mutators Files 10%, Encapsulated Accessors Files 9%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 125 | 77.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 36 | 22.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 59*

**Composition by Extension & Reason:**
- `no_extension`: 17x Unsupported Format (.undeterminable), 6x Unresolved Ambiguity (No Retainable Structure), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 11x Unsupported Format (.toml), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Unsupported Extension: '.toml')
- `.csv`: 1x Excluded (Static Asset Blob without Intent: 1612 LOC), 1x Excluded (Embedded Array/Matrix Payload: 5642 commas in 807 LOC), 1x Excluded (Embedded Array/Matrix Payload: 4697 commas in 672 LOC)
- `.lock`: 2x Excluded (Unsupported Extension: '.lock')
- `.setup`: 2x Excluded (Unsupported Extension: '.SETUP')
- `.help`: 2x Excluded (Unsupported Extension: '.help')
- `.gitignore`: 2x Excluded (Unsupported Extension: '.gitignore')
- `.txt`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2134 LOC)
- `.z`: 1x Excluded (Unsupported Extension: '.Z')
- `.br`: 1x Excluded (Unsupported Extension: '.br')
- `.bz2`: 1x Excluded (Explicitly Denied Extension: '.bz2')
- `.gz`: 1x Excluded (Explicitly Denied Extension: '.gz')
- `.lz4`: 1x Excluded (Unsupported Extension: '.lz4')
- `.lzma`: 1x Excluded (Unsupported Extension: '.lzma')
- `.xz`: 1x Excluded (Explicitly Denied Extension: '.xz')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 87.9 | 8.1 | 5.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 81.7 | 37.1 | 49.1 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 12.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 24.4 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 73.3 | 21.0 | 11.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 3.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 29.8 | 8.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 11.9 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 2.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 33.0 | 18.2 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 143 | 29 | 2 | `crates/printer/src/standard.rs` |
| cleanup | 14 | 10 | 0 | `crates/cli/src/process.rs` |
| guards | 910 | 82 | 17 | `crates/core/flags/lowargs.rs` |
| danger | 1341 | 70 | 15 | `crates/core/flags/defs.rs` |
| concurrency | 79 | 17 | 1 | `crates/ignore/src/walk.rs` |
| connectivity | 1554 | 84 | 32 | `crates/core/flags/defs.rs` |
| io | 95 | 31 | 2 | `crates/ignore/src/walk.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 15 | 7 | 0 | `benchsuite/benchsuite` |
| time | 28 | 9 | 0 | `crates/printer/src/standard.rs` |
| serialization | 7 | 2 | 0 | `crates/globset/src/serde_impl.rs` |
| regex | 11 | 5 | 0 | `scripts/copy-examples` |
| events | 80 | 25 | 1 | `crates/core/flags/hiargs.rs` |
| tests | 2466 | 57 | 29 | `crates/core/flags/defs.rs` |
| docs | 7335 | 80 | 157 | `crates/matcher/src/lib.rs` |
| debt | 402 | 36 | 3 | `crates/core/flags/defs.rs` |
| mutation | 4875 | 96 | 72 | `crates/core/flags/defs.rs` |
| dead_code | 140 | 19 | 1 | `benchsuite/benchsuite` |
| credential | 3 | 3 | 0 | `.github/workflows/ci.yml` |
| threat | 6 | 2 | 0 | `tests/feature.rs` |
| ml_ai | 9 | 3 | 0 | `crates/core/flags/parse.rs` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0241**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `crates/ignore/src/walk.rs` (Hits: 11)
- `tests/util.rs` (Hits: 11)
- `crates/cli/src/lib.rs` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`crates/matcher/src/lib.rs`) — 19 inbound connections
2. **error.rs** (`crates/regex/src/error.rs`) — 16 inbound connections
3. **mod.rs** (`crates/searcher/src/searcher/mod.rs`) — 14 inbound connections
4. **sink.rs** (`crates/searcher/src/sink.rs`) — 10 inbound connections
5. **parse.rs** (`crates/core/flags/parse.rs`) — 8 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **standard.rs** (`crates/printer/src/standard.rs`) — 42 outbound dependencies
2. **walk.rs** (`crates/ignore/src/walk.rs`) — 39 outbound dependencies
3. **defs.rs** (`crates/core/flags/defs.rs`) — 38 outbound dependencies
4. **lib.rs** (`crates/cli/src/lib.rs`) — 36 outbound dependencies
5. **hiargs.rs** (`crates/core/flags/hiargs.rs`) — 36 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `from_low_args` **(Compute Cores)** (@ `crates/core/flags/hiargs.rs`) -> Impact: **74.1** | LOC: 210
  * *Intent:* /// Convert low level arguments into high level arguments. /// /// This process can fail for a variety of reasons. For example, invalid /// globs or s...
- `matched_ignore` **(Many-Argument Workhorses)** (@ `crates/ignore/src/dir.rs`) -> Impact: **66.3** | LOC: 126
  * *Intent:* /// Performs matching only on the ignore files for this directory and /// all parent directories.
- `write_exceeded_line` **(Many-Argument Workhorses)** (@ `crates/printer/src/standard.rs`) -> Impact: **64.4** | LOC: 63
- `write_colored_matches` **(Many-Argument Workhorses)** (@ `crates/printer/src/standard.rs`) -> Impact: **51.1** | LOC: 42
  * *Intent:* /// Write the `line` portion of `bytes`, with appropriate coloring for /// each `match`, starting at `match_index`. /// /// This accounts for trimming...
- `generate_work` **(Many-Argument Workhorses)** (@ `crates/ignore/src/walk.rs`) -> Impact: **50.1** | LOC: 71
  * *Intent:* /// Decides whether to submit the given directory entry as a file to /// search. /// /// If the entry is a path that should be ignored, then this is a...
- `parse` **(Many-Argument Workhorses)** (@ `crates/core/flags/parse.rs`) -> Impact: **45.5** | LOC: 70
  * *Intent:* /// Parse the given CLI arguments into a low level representation. /// /// The iterator given should *not* start with the binary name.
- `parse_star` **(Defensive Guards)** (@ `crates/globset/src/glob.rs`) -> Impact: **44.0** | LOC: 60
- `match_by_line_fast` **(Compute Cores)** (@ `crates/searcher/src/searcher/core.rs`) -> Impact: **43.7** | LOC: 43
- `_rg` **(I/O & Config Routines)** (@ `crates/core/flags/complete/rg.zsh`) -> Impact: **42.8** | LOC: 396
  * *Intent:* #compdef rg ## # zsh completion function for ripgrep # # Run ci/test-complete after building to ensure that the options supported by # this function s...
- `finish` **(Many-Argument Workhorses)** (@ `crates/printer/src/summary.rs`) -> Impact: **42.0** | LOC: 79

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `crates/core/flags` | 6 | 3234.74 | 5.99% | 36.94% |
| `crates/printer/src` | 11 | 2381.34 | 7.07% | 11.49% |
| `crates/ignore/src` | 8 | 2066.4 | 7.37% | 14.79% |
| `crates/searcher/src/searcher` | 4 | 1152.74 | 11.12% | 16.05% |
| `crates/globset/src` | 5 | 1042.86 | 8.78% | 9.3% |
| `crates/regex/src` | 9 | 904.74 | 7.24% | 5.9% |
| `crates/searcher/src` | 6 | 884.3 | 6.87% | 16.67% |
| `benchsuite` | 1 | 622.04 | 40.11% | 99.97% |
| `crates/core` | 6 | 451.26 | 7.0% | 4.7% |
| `crates/matcher/src` | 2 | 449.36 | 8.49% | 34.59% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `crates/core/flags/mod.rs` -> **100.0%** Exposure
- `crates/searcher/src/sink.rs` -> **100.0%** Exposure
- `.github/ISSUE_TEMPLATE/bug_report.yml` -> **99.9997%** Exposure
- `benchsuite/benchsuite` -> **99.9656%** Exposure
- `ci/utils.sh` -> **99.8765%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `scripts/copy-examples` -> **100.0%** Exposure
- `crates/core/flags/complete/fish.rs` -> **100.0%** Exposure
- `crates/core/flags/complete/bash.rs` -> **99.9999%** Exposure
- `benchsuite/benchsuite` -> **99.9977%** Exposure
- `ci/sha256-releases` -> **99.9665%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `crates/core/flags/defs.rs` -> **0** Orphaned Functions | **244** Duplicates
- `benchsuite/benchsuite` -> **28** Orphaned Functions | **11** Duplicates
- `crates/searcher/src/sink.rs` -> **0** Orphaned Functions | **18** Duplicates
- `crates/ignore/src/lib.rs` -> **17** Orphaned Functions | **0** Duplicates
- `crates/core/flags/mod.rs` -> **15** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `3` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `954` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `crates/core/flags/defs.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 9.404)
- **Top Global Matches:** file_cluster_5: 9.404, file_cluster_7: 11.609, file_cluster_12: 11.673
- **Magnitude:** 2303.66 | **LOC:** 7780 | **CtrlFlow:** 3.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **38**; blast radius 13.557; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%)
- **Documentation Coverage:** 89.5582% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Compute Cores)** (Impact: 16.9)
  * `update` **(Compute Cores)** (Impact: 12.9)
  * `available_shorts` **(I/O & Config Routines)** (Impact: 11.2)
  * `update` **(Compute Cores)** (Impact: 10.9)
  * `update` **(Compute Cores)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 56 instances
* *State Mutation (weighted view):* 236
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 230`, Structural Keywords (return/def/void/export) `structural_boundaries: 988`, Calls & Signatures With Arguments `args: 900`, Function Declarations `func_start: 878`, Class / Struct Declarations `class_start: 104`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 535`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 124`, Duplicated Logic `duplicate_logic: 244`
* *Architecture:* Public / Exported Surface `api: 119`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 109`, Test Assertions `test: 856`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.557
  * `Betweenness (structural):` 0.008661 | `Closeness (structural):` 0.054866
  * `Imports (Out-Degree: 4):` anyhow::Context, bstr::BString, bstr::ByteVec, crate::flags::Category, crate::flags::Flag, crate::flags::FlagValue, crate::flags::lowargs::BinaryMode, crate::flags::lowargs::BoundaryMode...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `crates/printer/src/standard.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.455)
- **Top Global Matches:** file_cluster_5: 7.455, file_cluster_12: 8.013, file_cluster_7: 8.983
- **Magnitude:** 1136.9 | **LOC:** 3988 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **42**; blast radius 3.804; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.8%), Guard Balance (formerly Safety Score) (57.5%), Mutation Surface (formerly State Flux) (34.3%)
- **Documentation Coverage:** 63.8783% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `write_exceeded_line` **(Many-Argument Workhorses)** (Impact: 64.4)
  * `write_colored_matches` **(Many-Argument Workhorses)** (Impact: 51.1)
    * *Intent:* /// Write the `line` portion of `bytes`, with appropriate coloring for /// each `match`, starting at...
  * `sink_slow_multi_per_match` **(Compute Cores)** (Impact: 35.3)
  * `sink_slow_multi_line_only_matching` **(Compute Cores)** (Impact: 25.1)
  * `write_binary_message` **(Defensive Guards)** (Impact: 24.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 235`, Structural Keywords (return/def/void/export) `structural_boundaries: 759`, Calls & Signatures With Arguments `args: 184`, Function Declarations `func_start: 170`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 177`, State Mutation `state_mutation: 68`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 96`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 419`, Test Assertions `test: 102`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.804
  * `Betweenness (structural):` 0.005051 | `Closeness (structural):` 0.062331
  * `Imports (Out-Degree: 12):` bstr::ByteSlice, crate::color::ColorSpecs, crate::counter::CounterWriter, crate::hyperlink, crate::hyperlink::HyperlinkConfig, crate::stats::Stats, crate::util::DecimalFormatter, crate::util::PrinterPath...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `crates/ignore/src/walk.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.058)
- **Top Global Matches:** file_cluster_0: 8.058, file_cluster_12: 8.091, file_cluster_5: 8.203
- **Magnitude:** 841.6 | **LOC:** 2495 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **39**; blast radius 26.987; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (60.9%), Connectivity (formerly Api Exposure) (58.3%), Guard Balance (formerly Safety Score) (51.3%)
- **Documentation Coverage:** 41.8367% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_work` **(Many-Argument Workhorses)** (Impact: 50.1)
    * *Intent:* /// Decides whether to submit the given directory entry as a file to /// search. /// /// If the entr...
  * `run_one` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `visit` **(Compute Cores)** (Impact: 28.1)
    * *Intent:* /// The builder given is used to construct a visitor for every thread /// used by this traversal. Th...
  * `next` **(Defensive Guards)** (Impact: 24.6)
  * `skip_entry` **(Defensive Guards)** (Impact: 19.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 33 instances
* *Async & Concurrency (weighted view):* 48
* *State Mutation (weighted view):* 123
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 160`, Structural Keywords (return/def/void/export) `structural_boundaries: 386`, Calls & Signatures With Arguments `args: 192`, Function Declarations `func_start: 145`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 57`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 58`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 477`, Test Assertions `test: 25`, Locks & Synchronization `sync_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.987
  * `Betweenness (structural):` 0.004167 | `Closeness (structural):` 0.067535
  * `Imports (Out-Degree: 6):` crate::Error, crate::PartialErrorBuilder, crate::dir::Ignore, crate::dir::IgnoreBuilder, crate::gitignore::GitignoreBuilder, crate::overrides::Override, crate::tests::TempDir, crate::types::Types...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `benchsuite/benchsuite` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.675)
- **Top Global Matches:** file_cluster_15: 6.675, file_cluster_12: 7.09, file_cluster_16: 8.749
- **Magnitude:** 622.04 | **LOC:** 1314 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 2.773; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.0%)
- **Documentation Coverage:** 41.7323% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(I/O & Config Routines)** (Impact: 31.2)
  * `collect_benchmarks` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `download` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* ''' Download choices into suite_dir. Specifically, choices specifies a list of corpora to fetch. :pa...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 12.5)
  * `run` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* ''' Runs this benchmark and returns the results. :rtype: Result :raises: MissingCommands if any comm...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 51 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 262
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 160`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 28`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 65`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 45`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.773
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` argparse, csv, multiprocessing, os, os.path, re, shutil, statistics...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/globset/src/glob.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.869)
- **Top Global Matches:** file_cluster_12: 7.869, file_cluster_4: 8.52, file_cluster_5: 8.931
- **Magnitude:** 600.3 | **LOC:** 1687 | **CtrlFlow:** 14.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **13**; blast radius 24.346; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.2%), Connectivity (formerly Api Exposure) (44.8%)
- **Documentation Coverage:** 42.3077% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_star` **(Defensive Guards)** (Impact: 44.0)
  * `tokens_to_regex` **(Many-Argument Workhorses)** (Impact: 37.1)
  * `parse_class` **(Compute Cores)** (Impact: 35.7)
  * `suffix` **(Compute Cores)** (Impact: 21.6)
    * *Intent:* /// Returns a literal suffix of this pattern if the entire pattern matches /// if the literal suffix...
  * `ext` **(Compute Cores)** (Impact: 21.4)
    * *Intent:* /// Returns an extension if this pattern matches a file path if and only /// if the file path has th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 155
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 189`, Structural Keywords (return/def/void/export) `structural_boundaries: 225`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 59`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 61`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 186`, Test Assertions `test: 29`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.346
  * `Betweenness (structural):` 0.000146 | `Closeness (structural):` 0.074137
  * `Imports (Out-Degree: 1):` crate::Candidate, crate::Error, crate::ErrorKind, crate::GlobSetBuilder, crate::new_regex, regex_automata::meta::Regex, self::Glob, self::GlobBuilder...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `crates/core/flags/hiargs.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.815)
- **Top Global Matches:** file_cluster_16: 7.815, file_cluster_0: 8.266, file_cluster_4: 8.59
- **Magnitude:** 482.44 | **LOC:** 1481 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **36**; blast radius 4.572; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (48.6%), Mutation Surface (formerly State Flux) (32.7%), Connectivity (formerly Api Exposure) (24.1%)
- **Documentation Coverage:** 1.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_low_args` **(Compute Cores)** (Impact: 74.1)
    * *Intent:* /// Convert low level arguments into high level arguments. /// /// This process can fail for a varie...
  * `from_low_args` **(Compute Cores)** (Impact: 26.0)
    * *Intent:* /// Pulls the patterns out of the low arguments. /// /// This includes collecting patterns from -e/-...
  * `from_low_args` **(Many-Argument Workhorses)** (Impact: 25.2)
    * *Intent:* /// Drain the search paths out of the given low arguments.
  * `matcher_rust` **(Defensive Guards)** (Impact: 21.1)
    * *Intent:* /// Build a matcher using Rust's regex engine. /// /// If there was a problem building the matcher (...
  * `walk_builder` **(Stateful Encapsulated Methods)** (Impact: 17.8)
    * *Intent:* /// Create a new builder for recursive directory traversal. /// /// The builder returned can be used...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 17`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 21`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 249`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.572
  * `Betweenness (structural):` 0.045328 | `Closeness (structural):` 0.053271
  * `Imports (Out-Degree: 20):` bstr::BString, crate::flags::lowargs::BinaryMode, crate::flags::lowargs::BoundaryMode, crate::flags::lowargs::BufferMode, crate::flags::lowargs::CaseMode, crate::flags::lowargs::ColorChoice, crate::flags::lowargs::ContextMode, crate::flags::lowargs::ContextSeparator...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `crates/ignore/src/dir.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.144)
- **Top Global Matches:** file_cluster_4: 9.144, file_cluster_5: 9.37, file_cluster_12: 9.516
- **Magnitude:** 456.08 | **LOC:** 1306 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **28**; blast radius 9.179; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.3%), Guard Balance (formerly Safety Score) (49.1%), Connectivity (formerly Api Exposure) (37.5%)
- **Documentation Coverage:** 45.1923% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `matched_ignore` **(Many-Argument Workhorses)** (Impact: 66.3)
    * *Intent:* /// Performs matching only on the ignore files for this directory and /// all parent directories.
  * `add_child_path` **(Many-Argument Workhorses)** (Impact: 32.4)
    * *Intent:* /// Like add_child, but takes a full path and returns an IgnoreInner.
  * `add_parents` **(Many-Argument Workhorses)** (Impact: 30.8)
    * *Intent:* /// Create a new `Ignore` matcher with the parent directories of `dir`. /// /// Note that this can o...
  * `matched` **(Many-Argument Workhorses)** (Impact: 26.2)
    * *Intent:* /// Returns a match indicating whether the given file path should be /// ignored or not. /// /// The...
  * `resolve_git_commondir` **(Defensive Guards)** (Impact: 17.8)
    * *Intent:* /// Find the GIT_COMMON_DIR for the given git worktree. /// /// This is the directory that may conta...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 22 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 80`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 36`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 46`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 191`, Test Assertions `test: 98`, Locks & Synchronization `sync_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.179
  * `Betweenness (structural):` 2.7e-05 | `Closeness (structural):` 0.056617
  * `Imports (Out-Degree: 6):` crate::Error, crate::Match, crate::PartialErrorBuilder, crate::dir::IgnoreBuilder, crate::gitignore, crate::gitignore::Gitignore, crate::gitignore::GitignoreBuilder, crate::overrides...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/searcher/src/searcher/core.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.55)
- **Top Global Matches:** file_cluster_4: 5.55, file_cluster_16: 9.103, file_cluster_9: 9.929
- **Magnitude:** 434.22 | **LOC:** 714 | **CtrlFlow:** 22.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 3.694; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (75.4%), Guard Balance (formerly Safety Score) (51.7%), Connectivity (formerly Api Exposure) (25.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match_by_line_fast` **(Compute Cores)** (Impact: 43.7)
  * `match_by_line_slow` **(Compute Cores)** (Impact: 40.8)
  * `after_context_by_line` **(Stateful Encapsulated Methods)** (Impact: 27.7)
  * `match_by_line_fast_invert` **(Compute Cores)** (Impact: 23.0)
  * `before_context_by_line` **(Stateful Encapsulated Methods)** (Impact: 17.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 144`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 24`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.694
  * `Betweenness (structural):` 9e-05 | `Closeness (structural):` 0.076997
  * `Imports (Out-Degree: 5):` FastMatchResult::*, bstr::ByteSlice, crate::line_buffer::BinaryDetection, crate::lines, crate::lines::LineStep, crate::searcher::Config, crate::searcher::Range, crate::searcher::Searcher...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/searcher/src/searcher/glue.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.666)
- **Top Global Matches:** file_cluster_13: 7.666, file_cluster_15: 7.749, file_cluster_16: 8.268
- **Magnitude:** 386.44 | **LOC:** 1550 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **22**; blast radius 5.517; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (49.9%), Guard Balance (formerly Safety Score) (48.9%), Mutation Surface (formerly State Flux) (47.0%), Complexity Load (formerly Cognitive Load) (11.5%)
- **Documentation Coverage:** 98.9691% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `run` **(Stateful Encapsulated Methods)** (Impact: 27.5)
  * `sink_context` **(Compute Cores)** (Impact: 16.3)
  * `fill` **(Compute Cores)** (Impact: 15.7)
  * `sink` **(Compute Cores)** (Impact: 15.3)
  * `sink_matched_inverted` **(Defensive Guards)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 76
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 30`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 46`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 4`, Test Assertions `test: 101`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.517
  * `Betweenness (structural):` 0.015491 | `Closeness (structural):` 0.076355
  * `Imports (Out-Degree: 9):` crate::SearcherBuilder, crate::line_buffer::DEFAULT_BUFFER_CAPACITY, crate::line_buffer::LineBufferReader, crate::lines, crate::lines::LineStep, crate::searcher::BinaryDetection, crate::searcher::Config, crate::searcher::Range...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/globset/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.433)
- **Top Global Matches:** file_cluster_5: 7.433, file_cluster_0: 8.349, file_cluster_12: 8.397
- **Magnitude:** 369.24 | **LOC:** 1140 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **29**; blast radius 35.506; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.2%), Debt Markers (formerly Tech Debt) (38.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Compute Cores)** (Impact: 24.4)
    * *Intent:* /// Builds a new matcher from a collection of Glob patterns. /// /// Once a matcher is built, no new...
  * `matches_into` **(Defensive Guards)** (Impact: 10.8)
  * `is_match` **(Defensive Guards)** (Impact: 9.5)
  * `is_match_candidate` **(Generic / Templated Code)** (Impact: 7.5)
    * *Intent:* /// Returns true if any glob in this set matches the path given. /// /// This takes a Candidate as i...
  * `matches_candidate_into` **(Generic / Templated Code)** (Impact: 6.8)
    * *Intent:* /// Adds the sequence number of every glob pattern that matches the given /// path to the vec given....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 25 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 130`, Test Assertions `test: 33`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 35.506
  * `Betweenness (structural):` 0.006207 | `Closeness (structural):` 0.073858
  * `Imports (Out-Degree: 4):` fnv, glob, pathutil, serde_impl, aho_corasick::AhoCorasick, bstr::B, bstr::ByteSlice, bstr::ByteVec...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `crates/matcher/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.204)
- **Top Global Matches:** file_cluster_0: 7.204, file_cluster_5: 8.855, file_cluster_12: 9.441
- **Magnitude:** 349.96 | **LOC:** 1380 | **CtrlFlow:** 5.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **2**; blast radius 47.148; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (69.2%), Guard Balance (formerly Safety Score) (48.3%), Mutation Surface (formerly State Flux) (46.2%)
- **Documentation Coverage:** 30.6306% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `try_captures_iter_at` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* /// Executes the given function over successive non-overlapping matches /// in `haystack` with captu...
  * `try_find_iter_at` **(Many-Argument Workhorses)** (Impact: 26.7)
    * *Intent:* /// Executes the given function over successive non-overlapping matches /// in `haystack`. If no mat...
  * `replace_with_captures_at` **(Generic / Templated Code)** (Impact: 6.4)
    * *Intent:* /// Replaces every match in the given haystack with the result of calling /// `append` with the matc...
  * `interpolate` **(Generic / Templated Code)** (Impact: 5.9)
    * *Intent:* /// replaced with the empty string. /// /// The longest possible name is used. e.g., `$1a` looks up ...
  * `fmt` **(Generic / Templated Code)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 14`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 480`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 47.148
  * `Betweenness (structural):` 0.001716 | `Closeness (structural):` 0.154735
  * `Imports (Out-Degree: 1):` interpolate, crate::interpolate::interpolate
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `crates/printer/src/summary.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.61)
- **Top Global Matches:** file_cluster_5: 6.61, file_cluster_12: 7.949, file_cluster_7: 9.227
- **Magnitude:** 329.76 | **LOC:** 1151 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **28**; blast radius 3.794; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (62.2%), Guard Balance (formerly Safety Score) (54.4%), Mutation Surface (formerly State Flux) (37.1%)
- **Documentation Coverage:** 45.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `finish` **(Many-Argument Workhorses)** (Impact: 42.0)
  * `matched` **(Many-Argument Workhorses)** (Impact: 22.2)
  * `sink_with_path` **(Generic / Templated Code)** (Impact: 13.6)
    * *Intent:* /// Return an implementation of `Sink` associated with a file path. /// /// When the printer is asso...
  * `write_path_line` **(Defensive Guards)** (Impact: 12.7)
    * *Intent:* /// If this printer has a file path associated with it, then this will /// write that path to the un...
  * `write_path_field` **(Defensive Guards)** (Impact: 10.4)
    * *Intent:* /// If this printer has a file path associated with it, then this will /// write that path to the un...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 24`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 268`, Test Assertions `test: 23`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.794
  * `Betweenness (structural):` 0.004114 | `Closeness (structural):` 0.061494
  * `Imports (Out-Degree: 10):` crate::color::ColorSpecs, crate::counter::CounterWriter, crate::hyperlink, crate::hyperlink::HyperlinkConfig, crate::stats::Stats, crate::util::PrinterPath, crate::util::find_iter_at_in_context, grep_matcher::Matcher...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/regex/src/literal.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.864)
- **Top Global Matches:** file_cluster_15: 7.864, file_cluster_0: 7.941, file_cluster_13: 8.175
- **Magnitude:** 321.66 | **LOC:** 1017 | **CtrlFlow:** 10.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 3.734; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (46.5%), Connectivity (formerly Api Exposure) (39.6%), Guard Balance (formerly Safety Score) (38.2%)
- **Documentation Coverage:** 69.5122% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `choose` **(Compute Cores)** (Impact: 27.9)
    * *Intent:* /// Compare the two sequences and return the one that is believed to be /// best according to a hodg...
  * `extract_repetition` **(Compute Cores)** (Impact: 26.8)
    * *Intent:* /// best, Some examples: /// /// 'a*' => [inexact(a), exact("")] /// 'a*?' => [exact(""), inexact(a)...
  * `extract_concat` **(Defensive Guards)** (Impact: 15.4)
    * *Intent:* /// Extract a sequence from the given concatenation. Sequences from each of /// the child HIR expres...
  * `new` **(Stateful Encapsulated Methods)** (Impact: 10.6)
    * *Intent:* /// Create a set of inner literals from the given HIR expression. /// /// If no line terminator was ...
  * `union` **(Defensive Guards)** (Impact: 9.7)
    * *Intent:* /// Union the two sequences if the result would be within configured /// limits. Otherwise, make `se...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 69`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 107`, Test Assertions `test: 184`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.734
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.067871
  * `Imports (Out-Degree: 2):` crate::config::ConfiguredHIR, crate::error::Error, regex_automata::meta::Regex, regex_syntax::hir, regex_syntax::hir::Hir, regex_syntax::hir::HirKind::*, regex_syntax::hir::literal::Literal, regex_syntax::hir::literal::Seq...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/searcher/src/line_buffer.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.899)
- **Top Global Matches:** file_cluster_5: 7.899, file_cluster_12: 8.557, file_cluster_7: 8.73
- **Magnitude:** 305.46 | **LOC:** 966 | **CtrlFlow:** 4.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 8.53; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Guard Balance (formerly Safety Score) (62.6%), Connectivity (formerly Api Exposure) (41.6%), Complexity Load (formerly Cognitive Load) (18.0%)
- **Documentation Coverage:** 49.4382% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fill` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* /// reader. /// /// Callers should provide the same reader to this line buffer in /// subsequent cal...
  * `replace_bytes` **(Many-Argument Workhorses)** (Impact: 11.3)
    * *Intent:* /// Replaces `src` with `replacement` in bytes, and return the offset of the /// first replacement, ...
  * `ensure_capacity` **(Compute Cores)** (Impact: 6.9)
    * *Intent:* /// Ensures that the internal buffer has a non-zero amount of free space /// in which to read more d...
  * `roll` **(Compute Cores)** (Impact: 3.5)
    * *Intent:* /// Roll the unconsumed parts of the buffer to the front. /// /// This operation is idempotent. /// ...
  * `is_quit` **(State Mutators)** (Impact: 3.1)
    * *Intent:* /// Returns true if and only if the detection heuristic demands that /// the line buffer stop read d...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 198`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 76`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 41`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 200`, Test Assertions `test: 148`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.53
  * `Betweenness (structural):` 0.000145 | `Closeness (structural):` 0.083091
  * `Imports (Out-Degree: 1):` bstr::ByteSlice, bstr::ByteVec, self::*, std::io
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `crates/searcher/src/searcher/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.618)
- **Top Global Matches:** file_cluster_0: 6.618, file_cluster_15: 7.435, file_cluster_13: 8.011
- **Magnitude:** 304.98 | **LOC:** 1089 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **29**; blast radius 16.948; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.2%), Guard Balance (formerly Safety Score) (45.9%), Debt Markers (formerly Tech Debt) (41.8%)
- **Documentation Coverage:** 6.5217% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fill_multi_line_buffer_from_reader` **(Compute Cores)** (Impact: 21.8)
    * *Intent:* /// Fill the buffer for use with multi-line searching from the given /// reader. This reads from the...
  * `search_reader` **(Many-Argument Workhorses)** (Impact: 15.4)
    * *Intent:* /// Execute a search over any implementation of `std::io::Read` and write /// the results to the giv...
  * `search_file_maybe_path` **(Many-Argument Workhorses)** (Impact: 14.1)
  * `search_slice` **(Many-Argument Workhorses)** (Impact: 12.5)
    * *Intent:* /// Execute a search over the given slice and write the results to the /// given sink.
  * `multi_line_with_matcher` **(Defensive Guards)** (Impact: 11.4)
    * *Intent:* /// Returns true if and only if this searcher will choose a multi-line /// strategy given the provid...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 56`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 29`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 46`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 384`, Test Assertions `test: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.948
  * `Betweenness (structural):` 0.020057 | `Closeness (structural):` 0.11174
  * `Imports (Out-Degree: 7):` core, glue, mmap, crate::line_buffer, crate::line_buffer::BufferAllocation, crate::line_buffer::DEFAULT_BUFFER_CAPACITY, crate::line_buffer::LineBuffer, crate::line_buffer::LineBufferBuilder...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `crates/ignore/src/gitignore.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.878)
- **Top Global Matches:** file_cluster_5: 7.878, file_cluster_12: 7.969, file_cluster_0: 9.103
- **Magnitude:** 289.98 | **LOC:** 850 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **22**; blast radius 16.038; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.0%), Guard Balance (formerly Safety Score) (52.6%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `add_line` **(Many-Argument Workhorses)** (Impact: 36.1)
    * *Intent:* /// Add a line from a gitignore file to this builder. /// /// If this line came from a particular `g...
  * `add` **(Compute Cores)** (Impact: 15.4)
    * *Intent:* /// Add each glob from the file path given. /// /// The file given should be formatted as a `gitigno...
  * `matched_stripped` **(Compute Cores)** (Impact: 15.2)
    * *Intent:* /// Like matched, but takes a path that has already been stripped.
  * `strip` **(Defensive Guards)** (Impact: 11.9)
    * *Intent:* /// Strips the given path such that it's suitable for matching with this /// gitignore matcher.
  * `matched_path_or_any_parents` **(Defensive Guards)** (Impact: 11.2)
    * *Intent:* /// /// `is_dir` should be true if the path refers to a directory and false /// otherwise. /// /// T...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 54`, Structural Keywords (return/def/void/export) `structural_boundaries: 112`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 23`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 32`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 157`, Test Assertions `test: 23`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.038
  * `Betweenness (structural):` 0.00147 | `Closeness (structural):` 0.057924
  * `Imports (Out-Degree: 4):` crate::Error, crate::Match, crate::PartialErrorBuilder, crate::pathutil::is_file_name, crate::pathutil::strip_prefix, globset::Candidate, globset::GlobBuilder, globset::GlobSet...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `crates/printer/src/hyperlink/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.685)
- **Top Global Matches:** file_cluster_5: 6.685, file_cluster_12: 8.055, file_cluster_7: 9.853
- **Magnitude:** 284.08 | **LOC:** 1166 | **CtrlFlow:** 8.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **14**; blast radius 18.625; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.3%), Mutation Surface (formerly State Flux) (43.1%), Debt Markers (formerly Tech Debt) (31.0%)
- **Documentation Coverage:** 19.1781% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_str` **(Compute Cores)** (Impact: 30.5)
  * `from_path` **(I/O & Config Routines)** (Impact: 16.9)
    * *Intent:* /// Returns a hyperlink path from an OS path.
  * `begin` **(Stateful Encapsulated Methods)** (Impact: 13.0)
    * *Intent:* /// Start interpolation with the given values by writing a hyperlink /// to `wtr`. Subsequent writes...
  * `validate` **(Callbacks & Closures)** (Impact: 9.9)
    * *Intent:* /// Validate that the format is well-formed.
  * `validate_scheme` **(Callbacks & Closures)** (Impact: 9.7)
    * *Intent:* /// Validate that the format starts with a valid scheme. Validation is done /// according to how a s...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 42
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 210`, Test Assertions `test: 52`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.625
  * `Betweenness (structural):` 0.004379 | `Closeness (structural):` 0.067372
  * `Imports (Out-Degree: 2):` aliases, bstr::ByteSlice, crate::util::DecimalFormatter, self::*, self::HyperlinkFormatErrorKind::*, self::aliases::HYPERLINK_PATTERN_ALIASES, std::cell::RefCell, std::io...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `crates/searcher/src/testutil.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.638)
- **Top Global Matches:** file_cluster_12: 6.638, file_cluster_5: 7.524, file_cluster_16: 8.131
- **Magnitude:** 274.82 | **LOC:** 798 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **19**; blast radius 5.7; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (64.1%), Guard Balance (formerly Safety Score) (51.0%), Connectivity (formerly Api Exposure) (37.6%)
- **Documentation Coverage:** 36.3636% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configs` **(Compute Cores)** (Impact: 26.5)
    * *Intent:* /// Configs generates a set of all search configurations that should be /// tested. The configs gene...
  * `test` **(Stateful Encapsulated Methods)** (Impact: 20.6)
    * *Intent:* /// Execute the test. If the test succeeds, then this returns successfully. /// If the test fails, t...
  * `minimal_heap_limit` **(Defensive Guards)** (Impact: 15.4)
    * *Intent:* /// Return the minimum size of a buffer required for a successful search. /// /// Generally, this co...
  * `matched` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `context` **(Defensive Guards)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 32`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 38`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 117`, Test Assertions `test: 35`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.7
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.080374
  * `Imports (Out-Degree: 3):` bstr::ByteSlice, crate::searcher::BinaryDetection, crate::searcher::Searcher, crate::searcher::SearcherBuilder, crate::sink::Sink, crate::sink::SinkContext, crate::sink::SinkFinish, crate::sink::SinkMatch...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `crates/printer/src/util.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.162)
- **Top Global Matches:** file_cluster_0: 7.162, file_cluster_5: 8.108, file_cluster_16: 9.307
- **Magnitude:** 262.18 | **LOC:** 609 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **23**; blast radius 13.817; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.9%), Guard Balance (formerly Safety Score) (54.5%), Connectivity (formerly Api Exposure) (36.5%), Complexity Load (formerly Cognitive Load) (14.7%)
- **Documentation Coverage:** 45.9016% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `replace_all` **(Many-Argument Workhorses)** (Impact: 18.8)
    * *Intent:* /// Executes a replacement on the given haystack string by replacing all /// matches with the given ...
  * `replace_with_captures_in_context` **(Many-Argument Workhorses)** (Impact: 15.8)
    * *Intent:* /// Like `Matcher::replace_with_captures_at`, but accepts an end bound. /// /// See also: `find_iter...
  * `find_iter_at_in_context` **(Many-Argument Workhorses)** (Impact: 15.1)
  * `trim_line_terminator` **(Stateful Encapsulated Methods)** (Impact: 12.9)
    * *Intent:* /// Given a buf and some bounds, if there is a line terminator at the end of /// the given bounds in...
  * `with_separator` **(Stateful Encapsulated Methods)** (Impact: 9.7)
    * *Intent:* /// Set the separator on this path. /// /// When set, `PrinterPath::as_bytes` will return the path p...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 61
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 21`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 103`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.817
  * `Betweenness (structural):` 0.012145 | `Closeness (structural):` 0.057627
  * `Imports (Out-Degree: 6):` bstr::ByteVec, crate::MAX_LOOK_AHEAD, crate::hyperlink::HyperlinkPath, grep_matcher::Captures, grep_matcher::LineTerminator, grep_matcher::Match, grep_matcher::Matcher, grep_searcher::LineIter...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `crates/core/main.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.067)
- **Top Global Matches:** file_cluster_8: 7.067, file_cluster_6: 11.919, file_cluster_4: 20.411
- **Magnitude:** 225.9 | **LOC:** 484 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **18**; blast radius 2.773; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.3%), Complexity Load (formerly Cognitive Load) (16.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `search` **(Compute Cores)** (Impact: 33.4)
    * *Intent:* /// The top-level entry point for single-threaded search. /// /// This recursively steps through the...
  * `search_parallel` **(Defensive Guards)** (Impact: 32.9)
    * *Intent:* /// The top-level entry point for multi-threaded search. /// /// The parallelism is itself achieved ...
  * `run` **(Compute Cores)** (Impact: 23.9)
    * *Intent:* /// The main entry point for ripgrep. /// /// The given parse result determines ripgrep's behavior. ...
  * `files_parallel` **(Defensive Guards)** (Impact: 16.9)
    * *Intent:* /// The top-level entry point for multi-threaded file listing without /// searching. /// /// This re...
  * `types` **(Compute Cores)** (Impact: 16.6)
    * *Intent:* /// The top-level entry point for `--type-list`.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 14 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 50
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 79`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 22`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 71`, Locks & Synchronization `sync_locks: 5`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.773
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` flags, haystack, logger, messages, search, crate::flags::GenerateMode, crate::flags::HiArgs, crate::flags::Mode...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `crates/printer/src/json.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 5.782)
- **Top Global Matches:** file_cluster_5: 5.782, file_cluster_12: 8.259, file_cluster_7: 9.398
- **Magnitude:** 212.92 | **LOC:** 1058 | **CtrlFlow:** 7.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **25**; blast radius 3.608; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.7%), Mutation Surface (formerly State Flux) (54.6%), Guard Balance (formerly Safety Score) (49.1%)
- **Documentation Coverage:** 36.2069% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `context` **(Many-Argument Workhorses)** (Impact: 15.4)
  * `record_matches` **(Many-Argument Workhorses)** (Impact: 12.9)
    * *Intent:* /// Execute the matcher over the given bytes and record the match /// locations if the current confi...
  * `matched` **(Many-Argument Workhorses)** (Impact: 11.6)
  * `write_message` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* /// Write the given message followed by a new line. The new line is /// determined from the configur...
  * `new` **(Generic / Templated Code)** (Impact: 9.4)
    * *Intent:* /// Create a new set of match ranges from a set of matches and the /// corresponding bytes that thos...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 478`, Test Assertions `test: 18`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.608
  * `Betweenness (structural):` 0.005124 | `Closeness (structural):` 0.061494
  * `Imports (Out-Degree: 10):` crate::counter::CounterWriter, crate::jsont, crate::stats::Stats, crate::util::Replacer, crate::util::find_iter_at_in_context, grep_matcher::LineTerminator, grep_matcher::Match, grep_matcher::Matcher...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `crates/core/flags/lowargs.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.517)
- **Top Global Matches:** file_cluster_0: 7.517, file_cluster_16: 7.948, file_cluster_13: 8.689
- **Magnitude:** 199.98 | **LOC:** 724 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 18.739; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (46.2%), Connectivity (formerly Api Exposure) (41.0%), Mutation Surface (formerly State Flux) (34.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `supported` **(Callbacks & Closures)** (Impact: 8.7)
    * *Intent:* /// Checks whether the selected sort mode is supported. If it isn't, an /// error (hopefully explain...
  * `update` **(Stateful Encapsulated Methods)** (Impact: 5.9)
    * *Intent:* /// Update this mode to the new mode while implementing various override /// semantics. For example,...
  * `get` **(Stateful Encapsulated Methods)** (Impact: 4.9)
    * *Intent:* /// Returns the specific number of contextual lines that should be shown /// around each match. This...
  * `set_before` **(Stateful Encapsulated Methods)** (Impact: 4.2)
    * *Intent:* /// Set the "before" context. /// /// If this was set to "passthru" context, then it is overridden i...
  * `set_after` **(Stateful Encapsulated Methods)** (Impact: 4.2)
    * *Intent:* /// Set the "after" context. /// /// If this was set to "passthru" context, then it is overridden in...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 6`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 114`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 258`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 18.739
  * `Betweenness (structural):` 0.008587 | `Closeness (structural):` 0.055531
  * `Imports (Out-Degree: 1):` bstr::BString, bstr::ByteVec, grep::printer::HyperlinkFormat, grep::printer::UserColorSpec, std::ffi::OsStr, std::ffi::OsString, std::path::PathBuf
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `crates/regex/src/matcher.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.364)
- **Top Global Matches:** file_cluster_5: 6.364, file_cluster_12: 9.021, file_cluster_7: 9.103
- **Magnitude:** 196.6 | **LOC:** 671 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **15**; blast radius 6.33; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (81.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (65.7%), Guard Balance (formerly Safety Score) (64.3%)
- **Documentation Coverage:** 42.6829% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_many` **(Compute Cores)** (Impact: 13.8)
    * *Intent:* /// Build a new matcher using the current configuration for the provided /// patterns. The resulting...
  * `try_find_iter` **(Generic / Templated Code)** (Impact: 8.9)
  * `find_candidate_line` **(Defensive Guards)** (Impact: 6.0)
  * `crlf` **(Compute Cores)** (Impact: 5.6)
    * *Intent:* /// This method sets two distinct settings: /// /// 1. It causes the line terminator for the matcher...
  * `candidate_lines` **(Annotated & Test Methods)** (Impact: 4.6)
    * *Intent:* // Test that finding candidate lines works as expected. // FIXME: Re-enable this test once inner lit...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 22`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 225`, Test Assertions `test: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.33
  * `Betweenness (structural):` 0.036355 | `Closeness (structural):` 0.085632
  * `Imports (Out-Degree: 4):` crate::config::Config, crate::error::Error, crate::literal::InnerLiterals, grep_matcher::ByteSet, grep_matcher::Captures, grep_matcher::LineMatchKind, grep_matcher::LineTerminator, grep_matcher::Match...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `crates/core/flags/parse.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.151)
- **Top Global Matches:** file_cluster_4: 8.151, file_cluster_0: 9.325, file_cluster_5: 10.053
- **Magnitude:** 175.08 | **LOC:** 477 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **12**; blast radius 10.858; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.1%), Connectivity (formerly Api Exposure) (14.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 45.5)
    * *Intent:* /// Parse the given CLI arguments into a low level representation. /// /// The iterator given should...
  * `find_similar_names` **(Compute Cores)** (Impact: 11.4)
    * *Intent:* /// Return a sequence of names similar to the unrecognized name given.
  * `parse_low` **(Defensive Guards)** (Impact: 9.5)
    * *Intent:* /// Parse CLI arguments only into their low level representation. /// /// This takes configuration i...
  * `new` **(I/O & Config Routines)** (Impact: 7.1)
    * *Intent:* /// Create a new parser. /// /// This always creates the same parser and only does it once. Callers ...
  * `find_short` **(Generic / Templated Code)** (Impact: 5.7)
    * *Intent:* /// Look for a flag by its short name.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 86`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 89`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.858
  * `Betweenness (structural):` 0.057771 | `Closeness (structural):` 0.064983
  * `Imports (Out-Degree: 7):` anyhow::Context, crate::flags::Flag, crate::flags::FlagValue, crate::flags::defs::FLAGS, crate::flags::hiargs::HiArgs, crate::flags::lowargs::LoggingMode, crate::flags::lowargs::LowArgs, crate::flags::lowargs::SpecialMode...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `crates/ignore/src/types.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.593)
- **Top Global Matches:** file_cluster_12: 7.593, file_cluster_5: 7.674, file_cluster_0: 8.053
- **Magnitude:** 172.6 | **LOC:** 585 | **CtrlFlow:** 12.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **12**; blast radius 7.993; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (62.3%), Connectivity (formerly Api Exposure) (56.0%), Guard Balance (formerly Safety Score) (53.2%)
- **Documentation Coverage:** 19.0476% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `matched` **(Many-Argument Workhorses)** (Impact: 22.0)
    * *Intent:* /// Returns a match for the given path against this file type matcher. /// /// The path is considere...
  * `add_def` **(Compute Cores)** (Impact: 19.2)
    * *Intent:* /// Add a new file type definition specified in string form. There are two /// valid formats: /// 1....
  * `build` **(Callbacks & Closures)** (Impact: 10.5)
    * *Intent:* /// Build the current set of file type definitions *and* selections into /// a file type matcher.
  * `select` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* /// Select the file type given by `name`. /// /// If `name` is `all`, then all file types currently ...
  * `negate` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* /// Ignore the file type given by `name`. /// /// If `name` is `all`, then all file types currently ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 85`, Test Assertions `test: 6`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.993
  * `Betweenness (structural):` 0.010347 | `Closeness (structural):` 0.066638
  * `Imports (Out-Degree: 5):` crate::Error, crate::Match, crate::default_types::DEFAULT_TYPES, crate::pathutil::file_name, globset::GlobBuilder, globset::GlobSet, globset::GlobSetBuilder, regex_automata::util::pool::Pool...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `crates/ignore/src/walk.rs` (RUST) | Magnitude: 841.6 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1610), Documentation Blocks (doc: 477), Structural Keywords (return/def/void/export) (structural_boundaries: 386), Calls & Signatures With Arguments (args: 192)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `crates/ignore/src/types.rs` (RUST) | Magnitude: 172.6 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 332), Documentation Blocks (doc: 85), Structural Keywords (return/def/void/export) (structural_boundaries: 79), Branches & Conditionals (branch: 41)
- `crates/core/haystack.rs` (RUST) | Magnitude: 48.38 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Documentation Blocks (doc: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `crates/regex/src/ast.rs` (RUST) | Magnitude: 56.02 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Test Assertions (test: 33), Documentation Blocks (doc: 22)
- `crates/grep/src/lib.rs` (RUST) | Magnitude: 19.64 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 6), Decorators, Annotations & Attributes (decorators: 1)
- `crates/searcher/src/searcher/glue.rs` (RUST) | Magnitude: 386.44 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 880), Structural Keywords (return/def/void/export) (structural_boundaries: 188), Variable Declarations (core_var_decl: 186), snake_case Names (design_snake_case: 180)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `crates/regex/src/literal.rs` (RUST) | Magnitude: 321.66 | Delta: **0.077** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 682), Test Assertions (test: 184), Structural Keywords (return/def/void/export) (structural_boundaries: 145), Documentation Blocks (doc: 107)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `crates/searcher/src/searcher/mmap.rs` (RUST) | Magnitude: 27.1 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 44), Documentation Blocks (doc: 37), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Branches & Conditionals (branch: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `crates/ignore/src/gitignore.rs` (RUST) | Magnitude: 289.98 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 541), Documentation Blocks (doc: 157), Structural Keywords (return/def/void/export) (structural_boundaries: 112), Variable Declarations (core_var_decl: 68)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `crates/core/flags/defs.rs` -> Churn: **100.0%** | Cog Load: 7.1261% | Debt: 99.8669%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `crates/core/flags/defs.rs` -> **Waldir Pimenta** (100.0% isolated ownership) | Magnitude: 2303.66
- `tests/util.rs` -> **Sungjoon Moon** (100.0% isolated ownership) | Magnitude: 163.2

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `crates/core/flags/parse.rs` -> **Severity: 5.578** (Bridge: 0.0578 * Flux: 96.5527%)
- `crates/regex/src/matcher.rs` -> **Severity: 2.965** (Bridge: 0.0364 * Flux: 81.5434%)
- `crates/core/flags/hiargs.rs` -> **Severity: 1.483** (Bridge: 0.0453 * Flux: 32.7196%)
- `crates/searcher/src/searcher/mod.rs` -> **Severity: 1.469** (Bridge: 0.0201 * Flux: 73.2173%)
- `crates/regex/src/config.rs` -> **Severity: 1.194** (Bridge: 0.0395 * Flux: 30.2635%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `crates/matcher/src/lib.rs` -> **Severity: 7.475** (Embedded: 0.1547 * Error Risk: 48.3079%)
- `crates/regex/src/error.rs` -> **Severity: 7.178** (Embedded: 0.1571 * Error Risk: 45.6897%)
- `crates/matcher/src/interpolate.rs` -> **Severity: 5.554** (Embedded: 0.1036 * Error Risk: 53.6208%)
- `crates/regex/src/matcher.rs` -> **Severity: 5.505** (Embedded: 0.0856 * Error Risk: 64.2857%)
- `crates/pcre2/src/matcher.rs` -> **Severity: 5.451** (Embedded: 0.0898 * Error Risk: 60.6859%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `crates/regex/src/error.rs` -> **Severity: 2827.534** (Blast Radius: 36.354 * Doc Risk: 77.7778%)
- `crates/matcher/src/interpolate.rs` -> **Severity: 1836.427** (Blast Radius: 42.85 * Doc Risk: 42.8571%)
- `crates/globset/src/lib.rs` -> **Severity: 1775.3** (Blast Radius: 35.506 * Doc Risk: 50.0%)
- `crates/matcher/src/lib.rs` -> **Severity: 1444.172** (Blast Radius: 47.148 * Doc Risk: 30.6306%)
- `crates/core/flags/defs.rs` -> **Severity: 1214.141** (Blast Radius: 13.557 * Doc Risk: 89.5582%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 72 literal sites + 6 sites through wrappers = 78

- `eprint` (function, debug_prints, primitive): 6 call sites in 1 files -- `benchsuite/benchsuite`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 9916 call pairs -- scoped 42.5%, unique 0.0%, ambiguous 12.0%, external 45.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 9643 | 42.6% | 0.0% | 12.3% | 45.2% |
| python | 212 | 47.6% | 0.0% | 1.9% | 50.5% |
| shell | 61 | 16.4% | 0.0% | 0.0% | 83.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 91 source files by call graph, 0 headers by include count, 70 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `crates/ignore/src/lib.rs` | 28 (+1 possible) | 100 | 55 |
| `crates/globset/src/glob.rs` | 21 (+1 possible) | 41 | 50 |
| `crates/ignore/src/walk.rs` | 15 | 21 | 74 |
| `crates/matcher/src/lib.rs` | 14 (+7 possible) | 48 | 59 |
| `crates/searcher/src/searcher/mod.rs` | 9 (+3 possible) | 34 | 25 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| bstr | 18 | 27 | 0 |
| grep_matcher | 18 | 50 | 0 |
| termcolor | 9 | 19 | 0 |
| regex_automata | 7 | 15 | 0 |
| grep_regex | 6 | 8 | 0 |
| grep_searcher | 6 | 30 | 0 |
| regex_syntax | 6 | 27 | 0 |
| serde | 4 | 10 | 0 |

## APPENDIX A. STRUCTURAL SURFACE LEXICON (EQUATIONS & CONTEXT)
> **How the SAST Engine Calculates the Structural Surface Profile (Lower 0 - Higher Surface Presence 100%):**
> Most scores use a Sigmoid curve based on density (Hits / LOC) to prevent massive files from mathematically hiding their flaws. These 13 vectors are activity/content surface meters -- they describe what is present in a file, not the probability of a defect. The temporal-crucible validation record (gitgalaxy#2982, ~3,550 scanned snapshots, two repositories, pre-registered) tested the per-file-standing-risk claim to exhaustion and found it does not hold; see docs/vectors.md for the full record and gitgalaxy#2991 for the rename this drove. `risk_*` names remain the underlying column/key names for schema compatibility -- see the 'formerly' aliases below.
> 
> 1. **Complexity Load** (formerly Cognitive Load Exposure)**:** Measures the mental effort required for a developer to read and understand the file. `Density(Branches + (Flux * 2) + Async/Danger)` mitigated by `Doc Coverage`.
> 2. **Guard Balance** (formerly Error & Exception Risk Exposure)**:** Measures structural integrity and resilience against runtime errors. `Net Exposure = (Danger + Safety_Neg + Flux) - (Safety + Tests + Docs)`.
> 3. **Debt Markers** (formerly Tech Debt Exposure)**:** Measures the density of developer-annotated structural stress. `Density(TODOs [1x] + FIXMEs/Hacks [3x] + Empty Stubs [0.5x])`.
> 4. **Test Surface** (formerly Verification Risk Exposure)**:** Evaluates test coverage by comparing a function's structural complexity against the scope of the tests validating it.
> 5. **Connectivity** (formerly API Risk Exposure)**:** Measures the public surface area of a module. `Ratio(API Hits / Total Functions & Classes)`.
> 6. **Concurrency Surface** (formerly Concurrency Risk Exposure)**:** Measures the density of asynchronous operations, threading, and parallel execution logic.
> 7. **Mutation Surface** (formerly State Flux Risk Exposure)**:** Measures the frequency of data mutation and variable reassignment.
> 8. **Dead Code Surface** (formerly Commented Logic (dead code))**:** Measures the presence of abandoned, commented-out logic blocks.
> 9. **Spec Alignment** (formerly Spec Match Risk Exposure)**:** Measures how closely code aligns with formal specifications or architectural requirements.
> 10. **Historical Stability** (formerly Stability; predictive layer, promotion pending #2987)**:** Measures the recency of edits relative to the repository's entire lifespan. Part of the family the validation record actually supports as predictive -- currently ablated to zero in every scan (`GITGALAXY_DISABLE_GIT_HISTORY`, temporal-crucible#29).
> 11. **Historical Churn** (formerly Deep Churn; predictive layer, promotion pending #2987)**:** Measures the historical volatility and frequency of modification. Same predictive-layer status and ablation caveat as Historical Stability above.
> 12. **Documentation Surface** (formerly Documentation Risk Exposure)**:** Of the units extracted from a file, the weight-share a reader cannot recover from documentation -- public units count double, runtime-dynamic units count more, and a folder-level documentation umbrella shields the whole file. A ratio over units, not a density over lines; files with no extracted units have no value.
> 13. **Indentation Consistency:** Measures formatting alignment (Tabs vs. Spaces). Provided for codebase standardization context, not a functional risk.
> 
> **--- THE SECURITY & VULNERABILITY LENS ---**
> 14. **Obfuscation & Evasion Risk:** Measures the density of obfuscated logic, packed strings, and non-standard encoding.
> 15. **Logic Bomb / Sabotage Risk:** Measures condition-heavy execution leading to destructive OS, memory, or process commands.
> 16. **Injection Surface Risk Exposure:** Measures external network/I/O input flowing directly into dynamic execution contexts (XSS, SQLi, RCE).
> 17. **Memory Corruption Risk Exposure:** Measures the density of raw pointer math and manual memory allocations (Buffer Overflows, UAF).
> 18. **Credential Material** (formerly Secrets Risk Exposure)**:** Measures the presence of hardcoded credentials exposed to logs or globals.
> 
> **--- STRUCTURAL MAGNITUDE (NOT RISK) ---**
> **19. Function Magnitude (Impact Score):** Measures the physical footprint and 'heaviness' of a specific function. `((BranchHits + 1) * (Args + 1) + (0.05 * LOC)) * 10`. This is NOT a risk score.
> **20. File Magnitude (Total Impact):** Measures the total structural impact of a file. `Sum(Function Impacts) + API + Concurrency + Flux + (LOC / 50)`. This is NOT a risk score.

## AI SYSTEM INSTRUCTIONS (OUTPUT FORMAT)
> **CRITICAL TONE DIRECTIVE:** Stay in the Senior Technical Storyteller persona from Section 1. Use grounded, professional software engineering terminology (e.g., coupling, cohesion, technical debt, single responsibility) woven into a cohesive narrative -- not a dry, disconnected bullet-point audit. DO NOT use sci-fi, dramatic, or sensational jargon (e.g., 'Trojan', 'violently violates', 'parasitic', 'chimeric'). Be objective and factual, but write like you're explaining the codebase to a colleague, not filing a verdict.
> **When the user asks for an architectural review, structure your response using these directives:**
> 1. **Information Flow & Purpose (The Executive Summary):** Synthesize the overarching purpose of the codebase. Trace the information flow by analyzing the Top Dependencies ('Imports' and 'Imported By') and the Language Composition. Explain how the system's archetype drives its design, but only mention Z-Score deviations if they are highly abnormal.
> 2. **Notable Structures & Architecture:** Discuss the architecture based on the Dependency Graph. Identify the foundational load-bearers (highest inbound connections) versus the fragile orchestrators (highest outbound imports).
> 3. **Security & Vulnerabilities:** Immediately surface any critical threats flagged in the `WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)` section. If none exist, briefly confirm the repository is secure from recognized structural threats.
> 4. **Outliers & Extremes:** Focus strictly on statistical anomalies. Highlight files or directory groups with high Structural Magnitude combined with a wide Blast Radius, severe Z-Scores (Architectural Drift), or extreme spikes in individual surface vectors (like Mutation Surface or Complexity Load). Do NOT sum the surface vectors together or treat any total of them as a score -- they are independently scaled meters in different units (#3112). Ignore normal, healthy code.
> 5. **Recommended Next Steps (Refactoring for Stability):** Provide 2-3 highly specific, pragmatic suggestions focused strictly on reducing outliers. Instruct the user on how to refactor high Z-score files, decouple massive central nodes, or mitigate extreme risk exposures to stabilize the system's architecture.
