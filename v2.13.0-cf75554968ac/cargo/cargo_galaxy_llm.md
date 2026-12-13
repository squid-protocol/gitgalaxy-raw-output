# ARCHITECTURAL_BRIEF: cargo
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/rust-lang/cargo.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 2011 analyzed artifact(s), 271085 LOC.
- **Load-bearing artifact:** `crates/cargo-test-support/src/lib.rs` -- 552 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tests/testsuite/main.rs` -- pulls in 202 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/cargo/util/toml/mod.rs` at magnitude 1768.22 (structural weight, not risk).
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
| Total Artifacts | 2942 |
| Analyzed Artifacts (Scanned) | 2011 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 931 |
| Total LOC | 271085 |
| Volatility Index | 0.007 |
| % Scanned of codebase = | 68.4% |
| Dominant Lang | RUST |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.495 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3408 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 13.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.7603 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 10 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| RUST | 1220 | 267312 | 60.7% |
| XML | 383 | 3 | 19.0% |
| MARKDOWN | 242 | 0 | 12.0% |
| PLAINTEXT | 127 | 0 | 6.3% |
| JSON | 17 | 2070 | 0.8% |
| YAML | 9 | 570 | 0.4% |
| SHELL | 6 | 344 | 0.3% |
| PYTHON | 2 | 94 | 0.1% |
| DOCKERFILE | 2 | 44 | 0.1% |
| JAVASCRIPT | 1 | 637 | 0.0% |
| CSS | 1 | 6 | 0.0% |
| HTML | 1 | 5 | 0.0% |

## 4.1 SOURCE ENCODINGS
All 2011 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 55%, Large Core Modules 18%, Declarative / Non-Code 7%, Large Core Modules (3) 6%, State Mutators Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1641 | 81.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 369 | 18.3% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 931*

**Composition by Extension & Reason:**
- `.toml`: 363x Excluded (ignored directory: out), 285x Unsupported Format (.toml), 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rs`: 122x Excluded (ignored directory: out), 2x Excluded (ignored directory: vendor), 2x Excluded (ignored directory: build)
- `no_extension`: 15x Excluded (ignored directory: out), 14x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: build)
- `.lock`: 19x Excluded (ignored directory: out), 12x Excluded (Unsupported Extension: '.lock')
- `.stderr`: 19x Excluded (Unsupported Extension: '.stderr')
- `.stdout`: 14x Excluded (Unsupported Extension: '.stdout')
- `.tgz`: 10x Excluded (Explicitly Denied Extension: '.tgz')
- `.png`: 7x Excluded (Explicitly Denied Extension: '.png')
- `.svg`: 2x Excluded (ignored directory: build), 2x Excluded (ignored directory: target)
- `.json`: 2x Excluded (ignored directory: vendor), 1x Excluded (Static Asset Blob without Intent: 1481 LOC)
- `.conf`: 1x Excluded (Unsupported Extension: '.conf')
- `.1`: 1x Excluded (ignored directory: out)
- `.md`: 1x Excluded (ignored directory: out)
- `.txt`: 1x Excluded (ignored directory: out)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 92.4 | 2.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 86.2 | 13.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 8.4 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 90.8 | 13.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.9 | 1.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 8.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 10.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 76.3 | 0.7 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 6.3 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 51.0 | 63.6 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 310 | 113 | 0 | `src/cargo/util/cpu.rs` |
| cleanup | 110 | 46 | 0 | `tests/testsuite/global_cache_tracker.rs` |
| guards | 2875 | 348 | 3 | `src/cargo/util/toml/mod.rs` |
| danger | 3837 | 332 | 4 | `tests/testsuite/config.rs` |
| concurrency | 777 | 105 | 0 | `tests/testsuite/vendor.rs` |
| connectivity | 8437 | 533 | 12 | `crates/cargo-util-schemas/src/manifest/mod.rs` |
| io | 908 | 172 | 0 | `tests/testsuite/package.rs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 36 | 29 | 0 | `tests/testsuite/profile_trim_paths.rs` |
| time | 92 | 33 | 0 | `src/cargo/core/package.rs` |
| serialization | 107 | 40 | 0 | `credential/cargo-credential/src/lib.rs` |
| regex | 14 | 8 | 0 | `src/etc/cargo.bashcomp.sh` |
| events | 511 | 85 | 0 | `src/cargo/core/global_cache_tracker.rs` |
| tests | 2788 | 250 | 1 | `tests/testsuite/config.rs` |
| docs | 14676 | 439 | 10 | `src/cargo/core/compiler/fingerprint/mod.rs` |
| debt | 577 | 175 | 0 | `crates/build-rs-test-lib/build.rs` |
| mutation | 39588 | 827 | 42 | `tests/testsuite/package.rs` |
| dead_code | 753 | 489 | 1 | `src/cargo/util/context/mod.rs` |
| credential | 39 | 9 | 0 | `src/cargo/sources/git/known_hosts.rs` |
| threat | 5 | 3 | 0 | `src/cargo/sources/git/known_hosts.rs` |
| ml_ai | 70 | 15 | 0 | `src/cargo/core/compiler/timings/report.rs` |
| ui | 13 | 2 | 0 | `src/cargo/core/compiler/timings/timings.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/testsuite/package.rs` (Hits: 69)
- `crates/cargo-util/src/paths.rs` (Hits: 35)
- `tests/testsuite/doc.rs` (Hits: 31)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lib.rs** (`crates/cargo-test-support/src/lib.rs`) — 552 inbound connections
2. **ext.rs** (`tests/testsuite/utils/ext.rs`) — 384 inbound connections
3. **lib.rs** (`tests/testsuite/mock-std/library/std/src/lib.rs`) — 359 inbound connections
4. **registry.rs** (`crates/cargo-test-support/src/registry.rs`) — 336 inbound connections
5. **compare.rs** (`crates/cargo-test-support/src/compare.rs`) — 292 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **main.rs** (`tests/testsuite/main.rs`) — 202 outbound dependencies
2. **mod.rs** (`tests/testsuite/cargo_add/mod.rs`) — 165 outbound dependencies
3. **mod.rs** (`src/cargo/core/compiler/mod.rs`) — 124 outbound dependencies
4. **mod.rs** (`src/cargo/ops/mod.rs`) — 109 outbound dependencies
5. **mod.rs** (`src/cargo/util/mod.rs`) — 100 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `to_real_manifest` **(Many-Argument Workhorses)** (@ `src/cargo/util/toml/mod.rs`) -> Impact: **308.6** | LOC: 619
- `resolve_dependency` **(Many-Argument Workhorses)** (@ `src/cargo/ops/cargo_add/mod.rs`) -> Impact: **204.2** | LOC: 184
- `create_bcx` **(Many-Argument Workhorses)** (@ `src/cargo/ops/cargo_compile/mod.rs`) -> Impact: **195.0** | LOC: 456
  * *Intent:* /// Prepares all required information for the actual compilation. /// /// For how it works and what data it collects, /// please see the [module-level...
- `new` **(Many-Argument Workhorses)** (@ `src/cargo/ops/cargo_install.rs`) -> Impact: **190.9** | LOC: 213
  * *Intent:* // Returns pkg to install. None if pkg is already installed
- `clean_specs` **(Many-Argument Workhorses)** (@ `src/cargo/ops/cargo_clean.rs`) -> Impact: **166.4** | LOC: 258
- `sync` **(Many-Argument Workhorses)** (@ `src/cargo/ops/vendor.rs`) -> Impact: **159.2** | LOC: 304
- `parse` **(Many-Argument Workhorses)** (@ `src/cargo/core/compiler/custom_build.rs`) -> Impact: **146.3** | LOC: 346
  * *Intent:* /// Parses the output instructions of a build script. /// /// * `pkg_descr` --- for error messages /// * `library_name` --- for determining if `RUSTC_...
- `build_work` **(Many-Argument Workhorses)** (@ `src/cargo/core/compiler/custom_build.rs`) -> Impact: **140.0** | LOC: 409
  * *Intent:* /// Constructs the unit of work of running a build script. /// /// The construction includes: /// /// * Set environment variables for the build script...
- `install_one` **(Many-Argument Workhorses)** (@ `src/cargo/ops/cargo_install.rs`) -> Impact: **136.4** | LOC: 304
- `build_base_args` **(Many-Argument Workhorses)** (@ `src/cargo/core/compiler/mod.rs`) -> Impact: **130.9** | LOC: 258
  * *Intent:* /// Adds essential rustc flags and environment variables to the command to execute.

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `tests/testsuite` | 152 | 16517.7 | 1.57% | 0.0% |
| `src/cargo/core` | 13 | 5108.3 | 7.87% | 5.74% |
| `src/cargo/ops` | 19 | 4776.24 | 15.48% | 6.97% |
| `src/cargo/core/compiler` | 19 | 4097.24 | 7.85% | 6.41% |
| `src/cargo/util` | 37 | 3471.2 | 8.26% | 9.18% |
| `src/cargo/util/toml` | 3 | 2497.78 | 12.04% | 15.21% |
| `src/cargo/core/resolver` | 10 | 2302.68 | 11.0% | 7.87% |
| `src/cargo/util/context` | 10 | 2199.68 | 8.55% | 8.97% |
| `crates/cargo-test-support/src` | 9 | 1960.66 | 5.94% | 8.16% |
| `src/bin/cargo/commands` | 40 | 1634.02 | 9.15% | 1.7% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/cargo/util/errors.rs` -> **100.0%** Exposure
- `src/cargo/util/once.rs` -> **100.0%** Exposure
- `.github/ISSUE_TEMPLATE/bug_report.yml` -> **99.9999%** Exposure
- `src/cargo/sources/path.rs` -> **99.9465%** Exposure
- `crates/mdman/src/format/mod.rs` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/cargo/util/dependency_queue.rs` -> **100.0%** Exposure
- `src/cargo/util/edit_distance.rs` -> **100.0%** Exposure
- `src/cargo/util/graph.rs` -> **100.0%** Exposure
- `src/cargo/util/network/http.rs` -> **100.0%** Exposure
- `src/cargo/util/network/sleep.rs` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `crates/cargo-util-schemas/src/manifest/mod.rs` -> **34** Orphaned Functions | **14** Duplicates
- `src/cargo/util/context/mod.rs` -> **35** Orphaned Functions | **0** Duplicates
- `crates/resolver-tests/tests/pubgrub.rs` -> **28** Orphaned Functions | **0** Duplicates
- `src/cargo/sources/path.rs` -> **0** Orphaned Functions | **24** Duplicates
- `crates/resolver-tests/tests/validated.rs` -> **20** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `src/cargo/sources/git/known_hosts.rs` -> **100.0%** Exposure
- `tests/testsuite/ssh.rs` -> **98.86%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `7` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `9542` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/cargo/util/toml/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.991)
- **Top Global Matches:** file_cluster_4: 7.991, file_cluster_6: 9.829, file_cluster_12: 13.476
- **Magnitude:** 1768.22 | **LOC:** 3335 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 36.8%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **85**; blast radius 0.589; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (87.2%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (67.3%), Guard Balance (formerly Safety Score) (52.6%)
- **Documentation Coverage:** 68.8312% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `to_real_manifest` **(Many-Argument Workhorses)** (Impact: 308.6)
  * `normalize_package_toml` **(Many-Argument Workhorses)** (Impact: 124.4)
  * `prepare_toml_for_publish` **(Many-Argument Workhorses)** (Impact: 122.3)
    * *Intent:* /// Prepares the manifest for publishing. // - Path and git components of dependency specifications ...
  * `normalize_toml` **(Many-Argument Workhorses)** (Impact: 101.5)
    * *Intent:* /// See [`Manifest::normalized_toml`] for more details
  * `dep_to_dependency` **(Many-Argument Workhorses)** (Impact: 90.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 65 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 452`, Structural Keywords (return/def/void/export) `structural_boundaries: 556`, Calls & Signatures With Arguments `args: 191`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 54`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 79`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 35`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.589
  * `Betweenness (structural):` 0.000811 | `Closeness (structural):` 0.096816
  * `Imports (Out-Degree: 32):` embedded, targets, anyhow::Context, anyhow::anyhow, anyhow::bail, cargo_platform::Platform, cargo_util::paths, cargo_util_schemas::manifest...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/cargo/core/compiler/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.304)
- **Top Global Matches:** file_cluster_6: 7.304, file_cluster_8: 12.233, file_cluster_4: 13.83
- **Magnitude:** 1369.0 | **LOC:** 2639 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 46.7%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **124**; blast radius 0.441; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (89.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.1%)
- **Documentation Coverage:** 26.3158% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_base_args` **(Many-Argument Workhorses)** (Impact: 130.9)
    * *Intent:* /// Adds essential rustc flags and environment variables to the command to execute.
  * `on_stderr_line_inner` **(Many-Argument Workhorses)** (Impact: 120.4)
    * *Intent:* /// Returns true if the line should be cached.
  * `rustc` **(Many-Argument Workhorses)** (Impact: 117.5)
    * *Intent:* /// Creates a unit of work invoking `rustc` for building the `unit`.
  * `compile` **(Many-Argument Workhorses)** (Impact: 77.7)
    * *Intent:* /// Builds up and enqueue a list of pending jobs onto the `job` queue. /// /// Starting from the `un...
  * `build_deps_args` **(Many-Argument Workhorses)** (Impact: 48.5)
    * *Intent:* /// Adds dependency-relevant rustc flags and environment variables /// to the command to execute, su...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 69 instances
* *State Mutation (weighted view):* 220
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 362`, Structural Keywords (return/def/void/export) `structural_boundaries: 517`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 82`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 61`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 184`, Test Assertions `test: 5`, Locks & Synchronization `sync_locks: 13`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.441
  * `Betweenness (structural):` 0.004576 | `Closeness (structural):` 0.093234
  * `Imports (Out-Degree: 52):` artifact, build_config, build_context, build_runner, compilation, compile_kind, crate_type, custom_build...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/cargo/util/context/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.847)
- **Top Global Matches:** file_cluster_4: 8.847, file_cluster_0: 9.071, file_cluster_12: 9.499
- **Magnitude:** 1162.4 | **LOC:** 2585 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **144** in-repo importer(s); it depends on **99**; blast radius 4.839; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (59.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.7%), Mutation Surface (formerly State Flux) (50.4%)
- **Documentation Coverage:** 30.8081% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `save_credentials` **(Many-Argument Workhorses)** (Impact: 81.3)
  * `configure` **(Many-Argument Workhorses)** (Impact: 60.4)
    * *Intent:* /// Update the instance based on settings typically passed in on /// the command-line. /// /// This ...
  * `get_cv_with_env` **(Many-Argument Workhorses)** (Impact: 38.4)
    * *Intent:* /// This is a helper for getting a CV from a file or env var.
  * `include_paths` **(Many-Argument Workhorses)** (Impact: 32.5)
    * *Intent:* /// Converts the `include` config value to a list of absolute paths.
  * `cli_args_as_table` **(Callbacks & Closures)** (Impact: 29.0)
    * *Intent:* /// Parses the CLI config args and returns them as a table.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 41 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 130
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 317`, Structural Keywords (return/def/void/export) `structural_boundaries: 397`, Calls & Signatures With Arguments `args: 203`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 48`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 35`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 97`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 61`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 369`, Test Assertions `test: 10`, Locks & Synchronization `sync_locks: 22`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.839
  * `Betweenness (structural):` 0.006944 | `Closeness (structural):` 0.1031
  * `Imports (Out-Degree: 39):` config_value, de, environment, error, key, path, schema, target...
  * `Imported By (In-Degree: 144):` (Excluded from Brief to save tokens)

### `src/cargo/core/workspace.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.711)
- **Top Global Matches:** file_cluster_4: 7.711, file_cluster_12: 11.031, file_cluster_0: 11.142
- **Magnitude:** 1070.98 | **LOC:** 2493 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 68.0%
- **Blast Radius:** changing it is visible to **68** in-repo importer(s); it depends on **79**; blast radius 2.252; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (94.9%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.1%), Mutation Surface (formerly State Flux) (67.0%)
- **Documentation Coverage:** 52.2989% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `emit_pkg_lints` **(Many-Argument Workhorses)** (Impact: 41.5)
  * `report_unknown_features_error` **(Many-Argument Workhorses)** (Impact: 39.8)
  * `find_path_deps` **(Many-Argument Workhorses)** (Impact: 36.3)
  * `find_members` **(Defensive Guards)** (Impact: 35.1)
    * *Intent:* /// After the root of a workspace has been located, probes for all members /// of a workspace. /// /...
  * `set_resolve_behavior` **(Defensive Guards)** (Impact: 30.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 150
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 304`, Structural Keywords (return/def/void/export) `structural_boundaries: 398`, Calls & Signatures With Arguments `args: 210`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 62`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 72`, Imports & Includes `import: 50`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 60`, Documentation Blocks `doc: 198`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.252
  * `Betweenness (structural):` 0.013691 | `Closeness (structural):` 0.119749
  * `Imports (Out-Degree: 48):` anyhow::Context, anyhow::anyhow, anyhow::bail, cargo_util::paths, cargo_util::paths::normalize_path, cargo_util_schemas::manifest, cargo_util_schemas::manifest::RustVersion, cargo_util_schemas::manifest::TomlDependency...
  * `Imported By (In-Degree: 68):` (Excluded from Brief to save tokens)

### `src/cargo/ops/cargo_add/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.632)
- **Top Global Matches:** file_cluster_6: 7.632, file_cluster_8: 13.381, file_cluster_4: 13.514
- **Magnitude:** 916.18 | **LOC:** 1377 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 80.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **44**; blast radius 0.338; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.2%)
- **Documentation Coverage:** 59.2593% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve_dependency` **(Many-Argument Workhorses)** (Impact: 204.2)
  * `add` **(Many-Argument Workhorses)** (Impact: 104.9)
    * *Intent:* /// Add dependencies to a manifest
  * `get_public_dependency` **(Many-Argument Workhorses)** (Impact: 76.8)
  * `get_latest_dependency` **(Many-Argument Workhorses)** (Impact: 46.9)
  * `print_action_msg` **(Defensive Guards)** (Impact: 40.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 169
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 255`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 63`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.338
  * `Betweenness (structural):` 0.000291 | `Closeness (structural):` 0.078057
  * `Imports (Out-Degree: 26):` crate_spec, anyhow::Context, cargo_util::paths, cargo_util_schemas::core::PartialVersion, cargo_util_schemas::manifest::PathBaseName, cargo_util_schemas::manifest::RustVersion, cargo_util_terminal::Shell, crate::CargoResult...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/cargo/sources/git/utils.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.698)
- **Top Global Matches:** file_cluster_6: 6.698, file_cluster_4: 8.522, file_cluster_12: 16.174
- **Magnitude:** 867.4 | **LOC:** 1786 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 45.5%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **37**; blast radius 0.452; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.6%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (72.4%), Guard Balance (formerly Safety Score) (50.6%)
- **Documentation Coverage:** 13.7931% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `github_fast_path` **(Many-Argument Workhorses)** (Impact: 80.0)
    * *Intent:* /// Attempts GitHub's special fast path for testing if we've already got an /// up-to-date copy of t...
  * `with_authentication` **(Many-Argument Workhorses)** (Impact: 74.7)
    * *Intent:* /// we fall back to the generic user of `git`. /// /// * If a username/password is allowed, then we ...
  * `fetch` **(Many-Argument Workhorses)** (Impact: 63.5)
    * *Intent:* /// Attempts to fetch the given git `reference` for a Git repository. /// /// This is the main entry...
  * `fetch_with_gitoxide` **(Many-Argument Workhorses)** (Impact: 61.1)
  * `update_submodule` **(Many-Argument Workhorses)** (Impact: 53.6)
    * *Intent:* /// Update a single Git submodule, and recurse into its submodules.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 38 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 216`, Structural Keywords (return/def/void/export) `structural_boundaries: 298`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 49`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 233`, Test Assertions `test: 7`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.452
  * `Betweenness (structural):` 0.000317 | `Closeness (structural):` 0.067197
  * `Imports (Out-Degree: 19):` anyhow::Context, anyhow::anyhow, cargo_util::ProcessBuilder, cargo_util::paths, cargo_util_terminal::Verbosity, crate::core::GitReference, crate::core::SourceId, crate::sources::git::fetch::RemoteKind...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/cargo/core/global_cache_tracker.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.942)
- **Top Global Matches:** file_cluster_4: 6.942, file_cluster_15: 9.126, file_cluster_0: 9.337
- **Magnitude:** 826.1 | **LOC:** 1840 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **27**; blast radius 0.662; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (65.3%), Connectivity (formerly Api Exposure) (61.4%), Guard Balance (formerly Safety Score) (49.6%)
- **Documentation Coverage:** 9.6386% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `populate_untracked` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* /// Updates the database to add any files that are currently not tracked /// (such as when they are ...
  * `clean_inner` **(Many-Argument Workhorses)** (Impact: 59.5)
  * `get_git_items_to_clean_size` **(Many-Argument Workhorses)** (Impact: 53.3)
    * *Intent:* /// Adds paths to delete from the git cache, keeping the total size under /// the give value. /// //...
  * `sync_db_with_files` **(Many-Argument Workhorses)** (Impact: 41.9)
    * *Intent:* /// 2. Adds missing entries to the database that are on disk (such as when /// files are added by ol...
  * `get_registry_items_to_clean_size_both` **(Many-Argument Workhorses)** (Impact: 32.1)
    * *Intent:* /// Adds paths to delete from both `registry_crate` and `registry_src` in /// order to keep the tota...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *Api Near Db Sink:* 1 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 237`, Structural Keywords (return/def/void/export) `structural_boundaries: 323`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 43`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 348`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.662
  * `Betweenness (structural):` 0.000315 | `Closeness (structural):` 0.083109
  * `Imports (Out-Degree: 14):` anyhow::Context, anyhow::bail, cargo_util::paths, cargo_util_terminal::Verbosity, crate::CargoResult, crate::GlobalContext, crate::core::gc::GcOpts, crate::ops::CleanContext...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `crates/cargo-util-schemas/src/manifest/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.548)
- **Top Global Matches:** file_cluster_0: 7.548, file_cluster_13: 11.486, file_cluster_10: 11.914
- **Magnitude:** 775.02 | **LOC:** 1840 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **39** in-repo importer(s); it depends on **23**; blast radius 1.793; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (88.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (49.2%), Mutation Surface (formerly State Flux) (29.2%)
- **Documentation Coverage:** 89.1192% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge` **(Defensive Guards)** (Impact: 46.2)
    * *Intent:* /// Overwrite self's values with the given profile.
  * `deserialize` **(Generic / Templated Code)** (Impact: 15.0)
  * `visit_map` **(Defensive Guards)** (Impact: 15.0)
    * *Intent:* // Deserialize MyMap from an abstract "map" provided by the // Deserializer. The MapAccess input is ...
  * `fmt` **(Defensive Guards)** (Impact: 12.9)
  * `deserialize` **(Callbacks & Closures)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 58
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 189`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 20`, Duplicated Logic `duplicate_logic: 14`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* Public / Exported Surface `api: 269`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 58`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.793
  * `Betweenness (structural):` 0.000283 | `Closeness (structural):` 0.100335
  * `Imports (Out-Degree: 7):` rust_version, crate::core::PackageIdSpec, crate::restricted_names, crate::restricted_names::NameValidationError, crate::schema::TomlValueWrapper, rust_version::RustVersion, rust_version::RustVersionError, serde::Deserialize...
  * `Imported By (In-Degree: 39):` (Excluded from Brief to save tokens)

### `tests/testsuite/build.rs` (RUST | Tier 1)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.163)
- **Top Global Matches:** file_cluster_13: 8.163, file_cluster_12: 8.263, file_cluster_2: 8.622
- **Magnitude:** 756.82 | **LOC:** 6531 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **58**; blast radius 0.26; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (83.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (52.2%), Guard Balance (formerly Safety Score) (50.2%), Concurrency Surface (formerly Concurrency) (12.2%)
- **Documentation Coverage:** 98.9744% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `close_output` **(I/O & Config Routines)** (Impact: 12.1)
  * `cdylib_not_lifted` **(I/O & Config Routines)** (Impact: 9.9)
  * `cdylib_final_outputs` **(I/O & Config Routines)** (Impact: 9.9)
  * `crate_env_vars` **(I/O & Config Routines)** (Impact: 7.0)
  * `pipelining_big_graph` **(I/O & Config Routines)** (Impact: 6.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 310`, Calls & Signatures With Arguments `args: 282`, Function Declarations `func_start: 250`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 49`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 194`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 8`, Test Assertions `test: 138`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.26
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.000895
  * `Imports (Out-Degree: 19):` a, aaaaa, bar, baz, bbbbb, build, cargo::GlobalContext, cargo::core::Workspace...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/cargo/util/toml_mut/dependency.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.743)
- **Top Global Matches:** file_cluster_5: 7.743, file_cluster_12: 9.9, file_cluster_7: 10.535
- **Magnitude:** 715.4 | **LOC:** 1321 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **20**; blast radius 0.594; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (73.5%), Guard Balance (formerly Safety Score) (60.5%), Complexity Load (formerly Cognitive Load) (17.7%)
- **Documentation Coverage:** 37.2881% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_toml` **(Many-Argument Workhorses)** (Impact: 124.4)
    * *Intent:* /// Create a dependency from a TOML table entry.
  * `update_toml` **(Many-Argument Workhorses)** (Impact: 113.0)
    * *Intent:* /// Modify existing entry to match this dependency.
  * `to_toml` **(Many-Argument Workhorses)** (Impact: 46.9)
    * *Intent:* /// Convert dependency to TOML. /// /// Returns a tuple with the dependency's name and either the ve...
  * `source_id` **(Defensive Guards)** (Impact: 14.7)
    * *Intent:* /// Get the `SourceID` for this dependency.
  * `path_field` **(Many-Argument Workhorses)** (Impact: 13.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 143`, Structural Keywords (return/def/void/export) `structural_boundaries: 257`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 67`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 64`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 75`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 82`, Test Assertions `test: 46`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.594
  * `Betweenness (structural):` 7.6e-05 | `Closeness (structural):` 0.067699
  * `Imports (Out-Degree: 13):` cargo_util::paths, cargo_util_schemas::manifest::PathBaseName, crate::CargoResult, crate::GlobalContext, crate::core::Features, crate::core::GitReference, crate::core::SourceId, crate::core::Summary...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/cargo/ops/cargo_update.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.726)
- **Top Global Matches:** file_cluster_6: 7.726, file_cluster_4: 11.141, file_cluster_8: 16.243
- **Magnitude:** 708.58 | **LOC:** 1258 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **40**; blast radius 0.435; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.9%), Connectivity (formerly Api Exposure) (53.6%), Guard Balance (formerly Safety Score) (50.9%)
- **Documentation Coverage:** 84.0909% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `upgrade_dependency` **(Many-Argument Workhorses)** (Impact: 70.5)
  * `update_lockfile` **(Many-Argument Workhorses)** (Impact: 66.0)
  * `write_manifest_upgrades` **(Many-Argument Workhorses)** (Impact: 59.6)
    * *Intent:* /// Update manifests with upgraded versions, and write to disk. Based on /// cargo-edit. Returns tru...
  * `print_lockfile_updates` **(Many-Argument Workhorses)** (Impact: 50.6)
  * `upgrade_manifests` **(Many-Argument Workhorses)** (Impact: 37.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 29 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 303`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 37`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.435
  * `Betweenness (structural):` 0.000217 | `Closeness (structural):` 0.07813
  * `Imports (Out-Degree: 28):` anyhow::Context, cargo_util_schemas::core::PartialVersion, cargo_util_terminal::Verbosity, crate::core::PackageId, crate::core::PackageIdSpec, crate::core::PackageIdSpecQuery, crate::core::Registry, crate::core::Resolve...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `crates/cargo-test-support/src/registry.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.372)
- **Top Global Matches:** file_cluster_5: 7.372, file_cluster_12: 7.628, file_cluster_7: 9.791
- **Magnitude:** 706.5 | **LOC:** 1879 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **336** in-repo importer(s); it depends on **34**; blast radius 14.339; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (86.2%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.1%), Guard Balance (formerly Safety Score) (56.2%)
- **Documentation Coverage:** 22.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_authorized` **(Many-Argument Workhorses)** (Impact: 52.0)
  * `build` **(Compute Cores)** (Impact: 45.8)
    * *Intent:* /// Initializes the registry.
  * `append_manifest` **(Many-Argument Workhorses)** (Impact: 40.6)
  * `index` **(Compute Cores)** (Impact: 23.2)
    * *Intent:* /// Serve the registry index
  * `start` **(Compute Cores)** (Impact: 22.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 25 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *Async & Concurrency (weighted view):* 11
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 321`, Calls & Signatures With Arguments `args: 110`, Function Declarations `func_start: 96`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 72`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 102`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 249`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 14.339
  * `Betweenness (structural):` 0.000451 | `Closeness (structural):` 0.195895
  * `Imports (Out-Degree: 6):` cargo_util::Sha256, cargo_util::paths::append, crate::git::repo, crate::paths, crate::publish::create_index_line, crate::publish::write_to_index, flate2::Compression, flate2::write::GzEncoder...
  * `Imported By (In-Degree: 336):` (Excluded from Brief to save tokens)

### `src/cargo/ops/fix/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.941)
- **Top Global Matches:** file_cluster_8: 7.941, file_cluster_6: 12.638, file_cluster_4: 20.849
- **Magnitude:** 704.04 | **LOC:** 1453 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 60.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **58**; blast radius 0.411; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (33.9%)
- **Documentation Coverage:** 63.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `migrate_manifests` **(Many-Argument Workhorses)** (Impact: 71.5)
  * `rustfix_and_fix` **(Many-Argument Workhorses)** (Impact: 68.8)
    * *Intent:* /// Executes `rustc` to apply one round of suggestions to the crate in question. /// /// This will f...
  * `rustfix_crate` **(Many-Argument Workhorses)** (Impact: 62.9)
    * *Intent:* /// Attempts to apply fixes to a single crate. /// /// This runs `rustc` (possibly multiple times) t...
  * `check_resolver_change` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `fix` **(Many-Argument Workhorses)** (Impact: 43.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 37 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 197`, Structural Keywords (return/def/void/export) `structural_boundaries: 283`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 70`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 14`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Documentation Blocks `doc: 110`, Test Assertions `test: 8`, Locks & Synchronization `sync_locks: 2`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.411
  * `Betweenness (structural):` 0.000677 | `Closeness (structural):` 0.078003
  * `Imports (Out-Degree: 31):` fix_edition, anyhow::Context, anyhow::bail, cargo_util::ProcessBuilder, cargo_util::exit_status_to_string, cargo_util::is_simple_exit_code, cargo_util::paths, cargo_util_schemas::manifest::TomlManifest...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/cargo/util/toml/targets.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.191)
- **Top Global Matches:** file_cluster_0: 8.191, file_cluster_12: 8.37, file_cluster_4: 9.242
- **Magnitude:** 699.94 | **LOC:** 1259 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **29**; blast radius 0.271; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.8%), Connectivity (formerly Api Exposure) (29.0%)
- **Documentation Coverage:** 89.5833% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `normalize_targets_with_legacy_path` **(Many-Argument Workhorses)** (Impact: 55.6)
  * `normalize_lib` **(Many-Argument Workhorses)** (Impact: 53.9)
  * `toml_targets_and_inferred` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `normalize_bins` **(Many-Argument Workhorses)** (Impact: 48.9)
  * `to_targets` **(Many-Argument Workhorses)** (Impact: 47.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 36 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 41`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 50`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 7`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 25`, Immutability (const/readonly/final) `immutability_locks: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.271
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.078276
  * `Imports (Out-Degree: 11):` anyhow::Context, cargo_util::paths, cargo_util_schemas::manifest::PathValue, cargo_util_schemas::manifest::StringOrVec, cargo_util_schemas::manifest::TomlBenchTarget, cargo_util_schemas::manifest::TomlBinTarget, cargo_util_schemas::manifest::TomlExampleTarget, cargo_util_schemas::manifest::TomlLibTarget...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/cargo/core/compiler/custom_build.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.368)
- **Top Global Matches:** file_cluster_6: 8.368, file_cluster_4: 9.758, file_cluster_12: 16.13
- **Magnitude:** 657.44 | **LOC:** 1468 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 47.4%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **31**; blast radius 0.42; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (87.2%), Mutation Surface (formerly State Flux) (82.8%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (56.0%)
- **Documentation Coverage:** 21.9512% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 146.3)
    * *Intent:* /// Parses the output instructions of a build script. /// /// * `pkg_descr` --- for error messages /...
  * `build_work` **(Many-Argument Workhorses)** (Impact: 140.0)
    * *Intent:* /// Constructs the unit of work of running a build script. /// /// The construction includes: /// //...
  * `build` **(Many-Argument Workhorses)** (Impact: 35.5)
    * *Intent:* // Recursive function to build up the map we're constructing. This function // memoizes all of its r...
  * `build_map` **(Compute Cores)** (Impact: 31.8)
    * *Intent:* /// scripts. /// /// The important one here is [`build_scripts`], which for each `(package, /// meta...
  * `parse_rustc_flags` **(Defensive Guards)** (Impact: 16.1)
    * *Intent:* /// Parses [`cargo::rustc-flags`] instruction. /// /// [`cargo::rustc-flags`]: https://doc.rust-lang...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 31 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 221`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 45`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 221`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.42
  * `Betweenness (structural):` 0.0001 | `Closeness (structural):` 0.079219
  * `Imports (Out-Degree: 18):` anyhow::Context, anyhow::bail, cargo_platform::Cfg, cargo_util::paths, cargo_util_schemas::manifest::RustVersion, crate::core::PackageId, crate::core::Target, crate::core::compiler::CompileMode...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `tests/testsuite/package.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.906)
- **Top Global Matches:** file_cluster_12: 6.906, file_cluster_2: 7.973, file_cluster_13: 8.269
- **Magnitude:** 651.42 | **LOC:** 8033 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **29**; blast radius 0.26; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (71.0%), Guard Balance (formerly Safety Score) (52.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (40.0%), Dead Code Surface (formerly Dead Code) (4.8%)
- **Documentation Coverage:** 99.2248% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `symlink_filesizes` **(I/O & Config Routines)** (Impact: 8.2)
  * `larger_filesizes` **(I/O & Config Routines)** (Impact: 6.6)
  * `long_file_names` **(I/O & Config Routines)** (Impact: 6.4)
  * `git_core_symlinks_false` **(I/O & Config Routines)** (Impact: 6.3)
  * `include_exclude_test` **(Many-Argument Workhorses)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 338`, Calls & Signatures With Arguments `args: 150`, Function Declarations `func_start: 141`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 101`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 9`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 69`, Public / Exported Surface `api: 124`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 26`, Test Assertions `test: 25`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.26
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.000895
  * `Imports (Out-Degree: 12):` aux, con, bar, cargo::util::HumanBytes, cargo_test_support::Project, cargo_test_support::ProjectBuilder, cargo_test_support::basic_manifest, cargo_test_support::git...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/testsuite/registry.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.535)
- **Top Global Matches:** file_cluster_12: 7.535, file_cluster_5: 9.09, file_cluster_13: 9.209
- **Magnitude:** 648.8 | **LOC:** 4791 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 55.6%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **32**; blast radius 0.307; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (80.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (66.9%), Guard Balance (formerly Safety Score) (52.8%), Complexity Load (formerly Cognitive Load) (2.6%)
- **Documentation Coverage:** 99.661% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sparse_retry_multiple` **(I/O & Config Routines)** (Impact: 12.6)
  * `dl_retry_multiple` **(I/O & Config Routines)** (Impact: 12.4)
  * `chmod_readonly` **(Compute Cores)** (Impact: 7.5)
  * `inaccessible_registry_cache_still_works` **(I/O & Config Routines)** (Impact: 6.6)
  * `sparse_blocking_count` **(I/O & Config Routines)** (Impact: 6.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 330`, Calls & Signatures With Arguments `args: 253`, Function Declarations `func_start: 175`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 11`
* *Architecture:* File & Network I/O `io: 27`, Public / Exported Surface `api: 122`, Imports & Includes `import: 19`
* *Defense:* Documentation Blocks `doc: 4`, Test Assertions `test: 19`, Locks & Synchronization `sync_locks: 18`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.307
  * `Betweenness (structural):` 0.001082 | `Closeness (structural):` 0.089715
  * `Imports (Out-Degree: 10):` bar, cargo::core::SourceId, cargo_test_support::assert_deterministic_mtime, cargo_test_support::basic_manifest, cargo_test_support::git, cargo_test_support::paths, cargo_test_support::project, cargo_test_support::registry...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/cargo/ops/cargo_install.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.735)
- **Top Global Matches:** file_cluster_6: 6.735, file_cluster_4: 11.586, file_cluster_8: 14.586
- **Magnitude:** 627.48 | **LOC:** 1012 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 70.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **45**; blast radius 0.313; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (69.8%), Mutation Surface (formerly State Flux) (59.3%), Guard Balance (formerly Safety Score) (51.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 190.9)
    * *Intent:* // Returns pkg to install. None if pkg is already installed
  * `install_one` **(Many-Argument Workhorses)** (Impact: 136.4)
  * `install` **(Many-Argument Workhorses)** (Impact: 90.1)
  * `remove_orphaned_bins` **(Many-Argument Workhorses)** (Impact: 34.4)
    * *Intent:* /// Removes executables that are no longer part of a package that was /// previously installed.
  * `make_ws_rustc_target` **(Many-Argument Workhorses)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 18 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 178`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 24`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 3`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.313
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.077984
  * `Imports (Out-Degree: 32):` anyhow::Context, anyhow::bail, cargo_util::paths, cargo_util_schemas::core::PartialVersion, cargo_util_terminal::report::Level, crate::core::Dependency, crate::core::Edition, crate::core::Package...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `crates/cargo-test-support/src/lib.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 6.699)
- **Top Global Matches:** file_cluster_5: 6.699, file_cluster_12: 8.371, file_cluster_7: 10.376
- **Magnitude:** 622.4 | **LOC:** 1765 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **552** in-repo importer(s); it depends on **42**; blast radius 91.316; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (72.8%), Debt Markers (formerly Tech Debt) (65.3%), Guard Balance (formerly Safety Score) (53.8%)
- **Documentation Coverage:** 38.3886% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `match_output` **(Many-Argument Workhorses)** (Impact: 40.7)
  * `verify_checks_output` **(Many-Argument Workhorses)** (Impact: 21.1)
  * `match_process` **(Many-Argument Workhorses)** (Impact: 16.4)
  * `arg_line` **(Compute Cores)** (Impact: 14.5)
  * `symlink` **(Defensive Guards)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 13 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 6
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 287`, Calls & Signatures With Arguments `args: 147`, Function Declarations `func_start: 124`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, Process Exit, Eval & Shell Execution `high_risk_execution: 19`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 118`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 424`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 91.316
  * `Betweenness (structural):` 0.037331 | `Closeness (structural):` 0.270086
  * `Imports (Out-Degree: 14):` compare, containers, cross_compile, git, install, paths, publish, registry...
  * `Imported By (In-Degree: 552):` (Excluded from Brief to save tokens)

### `src/cargo/util/command_prelude.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.144)
- **Top Global Matches:** file_cluster_0: 7.144, file_cluster_15: 9.02, file_cluster_10: 9.486
- **Magnitude:** 610.2 | **LOC:** 1533 | **CtrlFlow:** 10.8% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **47** in-repo importer(s); it depends on **61**; blast radius 2.844; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (64.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.0%), Guard Balance (formerly Safety Score) (51.6%)
- **Documentation Coverage:** 94.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile_options` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `root_manifest` **(Compute Cores)** (Impact: 28.0)
  * `check_optional_opts` **(Many-Argument Workhorses)** (Impact: 23.4)
  * `get_workspace_profile_candidates` **(Compute Cores)** (Impact: 12.4)
  * `get_pkg_id_spec_candidates` **(I/O & Config Routines)** (Impact: 11.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 21 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 69
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 182`, Calls & Signatures With Arguments `args: 143`, Function Declarations `func_start: 101`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 27`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 17`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.844
  * `Betweenness (structural):` 0.00175 | `Closeness (structural):` 0.081433
  * `Imports (Out-Degree: 35):` anyhow::bail, cargo_util::paths, cargo_util_schemas::manifest::ProfileName, cargo_util_schemas::manifest::RegistryName, cargo_util_schemas::manifest::StringOrVec, cargo_util_terminal, clap::Arg, clap::ArgAction...
  * `Imported By (In-Degree: 47):` (Excluded from Brief to save tokens)

### `src/cargo/ops/cargo_package/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.046)
- **Top Global Matches:** file_cluster_6: 8.046, file_cluster_4: 12.212, file_cluster_8: 15.711
- **Magnitude:** 601.36 | **LOC:** 1235 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **59**; blast radius 0.475; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (56.7%), Guard Balance (formerly Safety Score) (50.5%), Mutation Surface (formerly State Flux) (34.6%)
- **Documentation Coverage:** 60.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_ar_list` **(Many-Argument Workhorses)** (Impact: 70.9)
    * *Intent:* /// Builds list of files to archive.
  * `do_package` **(Many-Argument Workhorses)** (Impact: 57.1)
  * `tar` **(Many-Argument Workhorses)** (Impact: 49.5)
    * *Intent:* /// Compresses and packages a list of [`ArchiveFile`]s and writes into the given file. /// /// Retur...
  * `build_lock` **(Many-Argument Workhorses)** (Impact: 41.0)
    * *Intent:* /// Construct `Cargo.lock` for the package to be published.
  * `add_package` **(Many-Argument Workhorses)** (Impact: 33.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 46
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 242`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 20`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 26`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 58`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.475
  * `Betweenness (structural):` 0.000743 | `Closeness (structural):` 0.078203
  * `Imports (Out-Degree: 38):` vcs, verify, anyhow::Context, anyhow::bail, cargo_util::paths, cargo_util_schemas::index::IndexPackage, cargo_util_schemas::index::RegistryDependency, cargo_util_schemas::messages...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `tests/testsuite/build_script.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.955)
- **Top Global Matches:** file_cluster_2: 7.955, file_cluster_13: 8.333, file_cluster_15: 8.385
- **Magnitude:** 590.88 | **LOC:** 6815 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 46.2%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **35**; blast radius 0.26; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (74.8%), Connectivity (formerly Api Exposure) (62.8%), Guard Balance (formerly Safety Score) (50.4%), Concurrency Surface (formerly Concurrency) (12.1%)
- **Documentation Coverage:** 99.2278% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_rename_with_link_search_path` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `rerun_if_directory` **(I/O & Config Routines)** (Impact: 12.5)
  * `custom_build_env_vars` **(I/O & Config Routines)** (Impact: 5.0)
  * `duplicate_script_with_extra_env` **(I/O & Config Routines)** (Impact: 4.5)
  * `custom_build_env_var_rustc_linker` **(I/O & Config Routines)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 222`, Calls & Signatures With Arguments `args: 338`, Function Declarations `func_start: 250`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 5`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 129`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 15`
* *Defense:* Documentation Blocks `doc: 29`, Test Assertions `test: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.26
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000895
  * `Imports (Out-Degree: 13):` a, aaaaa, b, bar, cargo_test_support::basic_manifest, cargo_test_support::compare::assert_e2e, cargo_test_support::cross_compile, cargo_test_support::git...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/cargo/core/profiles.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.016)
- **Top Global Matches:** file_cluster_0: 7.016, file_cluster_16: 8.209, file_cluster_15: 8.358
- **Magnitude:** 583.1 | **LOC:** 1462 | **CtrlFlow:** 13.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **36**; blast radius 0.614; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (57.0%), Guard Balance (formerly Safety Score) (49.6%)
- **Documentation Coverage:** 21.7391% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `merge_profile` **(Defensive Guards)** (Impact: 36.0)
    * *Intent:* /// Merge the given TOML profile into the given `Profile`. /// /// Does not merge overrides (see `me...
  * `validate_packages_unmatched` **(Many-Argument Workhorses)** (Impact: 29.7)
    * *Intent:* /// Check for any profile override specs that do not match any known packages. /// /// This helps ch...
  * `merge_toml_overrides` **(Many-Argument Workhorses)** (Impact: 29.1)
    * *Intent:* /// Merge package and build overrides from the given TOML profile into the given `Profile`.
  * `merge_config_profiles` **(Defensive Guards)** (Impact: 24.9)
    * *Intent:* /// Takes the manifest profiles, and overlays the config profiles on-top. /// /// Returns a new copy...
  * `get_profile` **(Many-Argument Workhorses)** (Impact: 23.7)
    * *Intent:* /// Retrieves the profile for a target. /// `is_member` is whether or not this package is a member o...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 34 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 115
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 179`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 63`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 47`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 55`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 38`, Documentation Blocks `doc: 277`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.614
  * `Betweenness (structural):` 0.000121 | `Closeness (structural):` 0.081019
  * `Imports (Out-Degree: 19):` anyhow::Context, anyhow::bail, cargo_util_schemas::manifest::ProfilePackageSpec, cargo_util_schemas::manifest::StringOrBool, cargo_util_schemas::manifest::TomlDebugInfo, cargo_util_schemas::manifest::TomlProfile, cargo_util_schemas::manifest::TomlProfiles, cargo_util_schemas::manifest::TomlTrimPaths...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/cargo/ops/cargo_compile/mod.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.818)
- **Top Global Matches:** file_cluster_8: 6.818, file_cluster_6: 15.295, file_cluster_3: 22.583
- **Magnitude:** 575.42 | **LOC:** 1235 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 45.5%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **62**; blast radius 0.658; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (72.4%), Guard Balance (formerly Safety Score) (52.2%)
- **Documentation Coverage:** 10.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_bcx` **(Many-Argument Workhorses)** (Impact: 195.0)
    * *Intent:* /// Prepares all required information for the actual compilation. /// /// For how it works and what ...
  * `traverse_and_share` **(Many-Argument Workhorses)** (Impact: 60.8)
    * *Intent:* /// Recursive function for rebuilding the graph. /// /// This walks `unit_graph`, starting at the gi...
  * `validate_target_path_as_source_file` **(Many-Argument Workhorses)** (Impact: 57.8)
    * *Intent:* // Checks if a target path exists and is a source file, not a directory
  * `remove_duplicate_doc` **(Many-Argument Workhorses)** (Impact: 47.2)
    * *Intent:* /// filename collisions. /// /// Rustdoc only separates units by crate name in the file directory //...
  * `compile_ws` **(Many-Argument Workhorses)** (Impact: 22.2)
    * *Intent:* /// Like [`compile_with_exec`] but without warnings from manifest parsing.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 26 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 80
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 140`, Structural Keywords (return/def/void/export) `structural_boundaries: 219`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 28`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 134`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.658
  * `Betweenness (structural):` 0.000371 | `Closeness (structural):` 0.079614
  * `Imports (Out-Degree: 37):` compile_filter, packages, unit_generator, cargo_util_terminal::report::Group, cargo_util_terminal::report::Level, cargo_util_terminal::report::Origin, compile_filter::CompileFilter, compile_filter::FilterRule...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `src/cargo/ops/cargo_new.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.74)
- **Top Global Matches:** file_cluster_4: 7.74, file_cluster_6: 8.331, file_cluster_12: 14.642
- **Magnitude:** 572.06 | **LOC:** 1097 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **33**; blast radius 0.456; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.8%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (64.0%), Guard Balance (formerly Safety Score) (55.5%)
- **Documentation Coverage:** 68.9655% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mk` **(Many-Argument Workhorses)** (Impact: 67.9)
  * `check_name` **(Many-Argument Workhorses)** (Impact: 54.6)
    * *Intent:* /// See also `util::toml::embedded::sanitize_name`
  * `init` **(Many-Argument Workhorses)** (Impact: 52.5)
  * `detect_source_paths_and_types` **(Many-Argument Workhorses)** (Impact: 27.5)
  * `init_vcs` **(Many-Argument Workhorses)** (Impact: 25.6)
    * *Intent:* /// Initializes the correct VCS system based on the provided config.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 39 instances
* *State Mutation (weighted view):* 126
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 168`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 52`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 48`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 14`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.456
  * `Betweenness (structural):` 0.000482 | `Closeness (structural):` 0.078847
  * `Imports (Out-Degree: 17):` anyhow::Context, anyhow::anyhow, cargo_util::paths, cargo_util::paths::write_atomic, cargo_util_schemas::manifest::PackageName, cargo_util_terminal::Shell, crate::core::Edition, crate::core::Workspace...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `crates/cargo-util/src/process_error.rs` (RUST) | Magnitude: 80.24 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 127), Variable Declarations (core_var_decl: 39), Documentation Blocks (doc: 32), UPPER_CASE Names (design_upper_case: 31)
- `src/cargo/util/local_poll_adapter.rs` (RUST) | Magnitude: 54.7 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 119), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Test Assertions (test: 23), Generics & Type Parameters (generics: 19)
- `src/cargo/sources/registry/http_remote.rs` (RUST) | Magnitude: 286.08 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 460), Structural Keywords (return/def/void/export) (structural_boundaries: 113), Branches & Conditionals (branch: 74), Documentation Blocks (doc: 57)
- `src/cargo/ops/cargo_read_manifest.rs` (RUST) | Magnitude: 8.64 | Delta: **0.134** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 3)
- `src/cargo/util/mod.rs` (RUST) | Magnitude: 103.06 | Delta: **0.19** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 95), Space Indentation (indent_spaces: 80), Public / Exported Surface (api: 64), Imports & Includes (import: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/cargo/sources/git/mod.rs` (RUST) | Magnitude: 17.96 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Documentation Blocks (doc: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Public / Exported Surface (api: 6)
- `crates/cargo-test-support/containers/sshd/Dockerfile` (DOCKERFILE) | Magnitude: 19.74 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Short-Circuit Boolean Operators (short_circuit: 9), Function Declarations (func_start: 8), Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4)
- `crates/cargo-util/src/process_builder.rs` (RUST) | Magnitude: 354.76 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 487), Structural Keywords (return/def/void/export) (structural_boundaries: 194), Documentation Blocks (doc: 108), Branches & Conditionals (branch: 85)
- `src/cargo/core/compiler/fingerprint/rustdoc.rs` (RUST) | Magnitude: 87.14 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 180), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Documentation Blocks (doc: 43), Branches & Conditionals (branch: 32)
- `tests/testsuite/build_dir.rs` (RUST) | Magnitude: 125.2 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 687), Variable Declarations (core_var_decl: 80), snake_case Names (design_snake_case: 78), Structural Keywords (return/def/void/export) (structural_boundaries: 60)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/testsuite/artifact_dir.rs` (RUST) | Magnitude: 69.04 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 276), Calls & Signatures With Arguments (args: 31), Variable Declarations (core_var_decl: 31), snake_case Names (design_snake_case: 31)
- `tests/testsuite/cross_compile.rs` (RUST) | Magnitude: 164.4 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1047), Variable Declarations (core_var_decl: 209), snake_case Names (design_snake_case: 208), Structural Keywords (return/def/void/export) (structural_boundaries: 76)
- `tests/testsuite/rustflags.rs` (RUST) | Magnitude: 178.72 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1163), Variable Declarations (core_var_decl: 163), snake_case Names (design_snake_case: 163), Calls & Signatures With Arguments (args: 104)
- `tests/testsuite/cargo_add/overwrite_name_dev_noop/mod.rs` (RUST) | Magnitude: 2.88 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 3)
- `tests/testsuite/cargo_add/overwrite_name_noop/mod.rs` (RUST) | Magnitude: 2.88 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `crates/xtask-stale-label/src/main.rs` (RUST) | Magnitude: 23.04 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/bin/cargo/commands/mod.rs` (RUST) | Magnitude: 51.18 | Delta: **0.151** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Public / Exported Surface (api: 42), Pointers & Addressing (pointers: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `tests/testsuite/cargo_info/mod.rs` (RUST) | Magnitude: 3.0 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 36), Space Indentation (indent_spaces: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `tests/testsuite/cargo_add/mod.rs` (RUST) | Magnitude: 18.3 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 165)
- `tests/testsuite/cargo_remove/mod.rs` (RUST) | Magnitude: 15.76 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 38)
- `tests/testsuite/cargo_help/mod.rs` (RUST) | Magnitude: 15.24 | Delta: **0.147** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12)
- `src/cargo/core/mod.rs` (RUST) | Magnitude: 40.62 | Delta: **0.195** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 28), Public / Exported Surface (api: 25), Imports & Includes (import: 13), Space Indentation (indent_spaces: 2)
- `tests/testsuite/cargo_new/mod.rs` (RUST) | Magnitude: 15.34 | Delta: **0.239** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `tests/testsuite/cargo_add/rust_version_ignore/mod.rs` (RUST) | Magnitude: 3.0 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 3)
- `tests/testsuite/cargo_report_sessions/mod.rs` (RUST) | Magnitude: 26.04 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 125), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Calls & Signatures With Arguments (args: 10), Function Declarations (func_start: 10)
- `tests/testsuite/publish_lockfile.rs` (RUST) | Magnitude: 54.3 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 322), Variable Declarations (core_var_decl: 68), snake_case Names (design_snake_case: 68), Calls & Signatures With Arguments (args: 30)
- `tests/testsuite/cargo_info/specify_version_within_ws_and_conflict_with_lockfile/mod.rs` (RUST) | Magnitude: 4.12 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 3), Variable Declarations (core_var_decl: 3)
- `tests/testsuite/cargo_info/specify_version_within_ws_and_match_with_lockfile/mod.rs` (RUST) | Magnitude: 4.12 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Imports & Includes (import: 3), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/etc/cargo.bashcomp.sh` (SHELL) | Magnitude: 185.72 | Delta: **0.182** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 241), Structural Keywords (return/def/void/export) (structural_boundaries: 186), Variable Declarations (core_var_decl: 105), snake_case Names (design_snake_case: 89)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `crates/rustfix/src/replace.rs` (RUST) | Magnitude: 103.96 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 243), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Documentation Blocks (doc: 52), Test Assertions (test: 48)
- `crates/resolver-tests/src/sat.rs` (RUST) | Magnitude: 223.04 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 416), Structural Keywords (return/def/void/export) (structural_boundaries: 99), Branches & Conditionals (branch: 60), Generics & Type Parameters (generics: 50)
- `src/cargo/util/restricted_names.rs` (RUST) | Magnitude: 17.1 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Calls & Signatures With Arguments (args: 9), Documentation Blocks (doc: 7), Function Declarations (func_start: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/testsuite/global_cache_tracker.rs` (RUST) | Magnitude: 261.28 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1443), Variable Declarations (core_var_decl: 277), snake_case Names (design_snake_case: 277), Structural Keywords (return/def/void/export) (structural_boundaries: 244)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/cargo/core/resolver/errors.rs` -> Churn: **80.6%** | Cog Load: 35.7627% | Debt: 50.7911%
- `src/cargo/util/context/mod.rs` -> Churn: **56.67%** | Cog Load: 12.6056% | Debt: 59.3482%
- `src/cargo/sources/registry/mod.rs` -> Churn: **52.18%** | Cog Load: 12.7041% | Debt: 52.507%
- `src/cargo/util/mod.rs` -> Churn: **52.18%** | Cog Load: 5.4199% | Debt: 70.4909%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/cargo/core/global_cache_tracker.rs` -> **Ed Page** (100.0% isolated ownership) | Magnitude: 826.1
- `crates/cargo-util-schemas/src/manifest/mod.rs` -> **Ed Page** (100.0% isolated ownership) | Magnitude: 775.02
- `src/cargo/core/profiles.rs` -> **Ed Page** (100.0% isolated ownership) | Magnitude: 583.1
- `src/cargo/core/compiler/build_context/target_info.rs` -> **Eric Huss** (100.0% isolated ownership) | Magnitude: 551.16
- `src/cargo/core/compiler/fingerprint/mod.rs` -> **Weihang Lo** (87.5% isolated ownership) | Magnitude: 530.18

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `crates/cargo-test-support/src/lib.rs` -> **Severity: 1.538** (Bridge: 0.0373 * Flux: 41.2036%)
- `src/cargo/ops/tree/graph.rs` -> **Severity: 1.333** (Bridge: 0.0343 * Flux: 38.8559%)
- `src/cargo/core/workspace.rs` -> **Severity: 0.918** (Bridge: 0.0137 * Flux: 67.0494%)
- `src/cargo/core/compiler/build_context/target_info.rs` -> **Severity: 0.544** (Bridge: 0.0058 * Flux: 94.1711%)
- `src/cargo/core/compiler/mod.rs` -> **Severity: 0.409** (Bridge: 0.0046 * Flux: 89.4623%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `crates/cargo-test-support/src/lib.rs` -> **Severity: 14.531** (Embedded: 0.2701 * Error Risk: 53.8005%)
- `crates/cargo-test-support/src/containers.rs` -> **Severity: 13.023** (Embedded: 0.1628 * Error Risk: 80.0%)
- `crates/cargo-test-macro/src/lib.rs` -> **Severity: 11.34** (Embedded: 0.1631 * Error Risk: 69.526%)
- `crates/cargo-test-support/src/publish.rs` -> **Severity: 11.11** (Embedded: 0.1638 * Error Risk: 67.8151%)
- `crates/cargo-test-support/src/registry.rs` -> **Severity: 11.012** (Embedded: 0.1959 * Error Risk: 56.216%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tests/testsuite/mock-std/library/std/src/lib.rs` -> **Severity: 14698.1** (Blast Radius: 146.981 * Doc Risk: 100.0%)
- `crates/cargo-test-support/src/lib.rs` -> **Severity: 3505.493** (Blast Radius: 91.316 * Doc Risk: 38.3886%)
- `crates/cargo-test-support/src/compare.rs` -> **Severity: 913.565** (Blast Radius: 14.534 * Doc Risk: 62.8571%)
- `crates/cargo-test-support/src/paths.rs` -> **Severity: 618.06** (Blast Radius: 14.339 * Doc Risk: 43.1034%)
- `src/cargo/util/errors.rs` -> **Severity: 542.553** (Blast Radius: 6.375 * Doc Risk: 85.1064%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 300 literal sites + 22 sites through wrappers = 322
- **`panics_and_aborts`:** 292 literal sites + 66 sites through wrappers = 358

- `var_or_panic` (function, panics_and_aborts, primitive): 42 call sites in 1 files -- `crates/build-rs/src/input.rs`
- `emit` (function, debug_prints, primitive): 22 call sites in 1 files -- `crates/build-rs/src/output.rs`
- `name_or_panic` (function, panics_and_aborts, primitive): 22 call sites in 1 files -- `src/cargo/util/toml/targets.rs`
- `expand` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/cargo/util/toml/embedded.rs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 80045 call pairs -- scoped 45.3%, unique 0.0%, ambiguous 22.4%, external 32.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| rust | 79935 | 45.4% | 0.0% | 22.4% | 32.2% |
| javascript | 49 | 8.2% | 0.0% | 0.0% | 91.8% |
| shell | 42 | 28.6% | 0.0% | 0.0% | 71.4% |
| python | 19 | 15.8% | 0.0% | 5.3% | 78.9% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 971 source files by call graph, 0 headers by include count, 1040 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `crates/cargo-test-support/src/lib.rs` | 463 (+88 possible) | 3860 | 1143 |
| `crates/cargo-test-support/src/compare.rs` | 291 | 365 | 529 |
| `src/cargo/ops/cargo_install.rs` | 288 | 297 | 33 |
| `credential/cargo-credential/src/secret.rs` | 243 | 854 | 953 |
| `src/cargo/util/context/mod.rs` | 153 (+23 possible) | 429 | 379 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| anyhow | 114 | 186 | 0 |
| tracing | 42 | 65 | 0 |
| url | 32 | 32 | 0 |
| itertools | 27 | 27 | 0 |
| snapbox | 21 | 45 | 0 |
| baz | 12 | 13 | 0 |
| windows_sys | 12 | 60 | 0 |
| a | 11 | 14 | 0 |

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
