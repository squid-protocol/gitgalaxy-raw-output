# ARCHITECTURAL_BRIEF: stdlib
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/fortran-lang/stdlib` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 540 analyzed artifact(s), 30080 LOC.
- **Load-bearing artifact:** `src/system/stdlib_system.F90` -- 33 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/system/stdlib_system_subprocess.c` -- pulls in 13 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `test/hash_functions/nmhash.h` at magnitude 1061.84 (structural weight, not risk).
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
| Total Artifacts | 902 |
| Analyzed Artifacts (Scanned) | 540 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 362 |
| Total LOC | 30080 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 59.9% |
| Dominant Lang | FORTRAN |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8285 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3719 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0517 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 16 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| FORTRAN | 425 | 26617 | 78.7% |
| PLAINTEXT | 71 | 0 | 13.1% |
| YAML | 16 | 960 | 3.0% |
| MARKDOWN | 10 | 0 | 1.9% |
| C | 10 | 1470 | 1.9% |
| CPP | 4 | 623 | 0.7% |
| PYTHON | 2 | 397 | 0.4% |
| SHELL | 1 | 10 | 0.2% |
| CSV | 1 | 3 | 0.2% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 539 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 29%, Data / Markup / Trivial 28%, Large Core Modules 26%, Interface Declarations Files 9%, Type Conversions Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 459 | 85.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 81 | 15.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 362*

**Composition by Extension & Reason:**
- `.fypp`: 226x Unsupported Format (.fypp)
- `.md`: 51x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rst`: 36x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 28x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 5x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.npy`: 5x Excluded (Unsupported Extension: '.npy')
- `.mtx`: 3x Excluded (Unsupported Extension: '.mtx')
- `.manual`: 2x Excluded (Unsupported Extension: '.manual')
- `.pc`: 1x Excluded (Unsupported Extension: '.pc')
- `.py`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.css`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.dat`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 87.0 | 8.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 90.9 | 38.4 | 49.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 1.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 1.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 99.6 | 6.1 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.1 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 5.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 40.1 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 93.2 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 972 | 146 | 3 | `test/io/test_npy.f90` |
| cleanup | 146 | 42 | 0 | `test/io/test_npy.f90` |
| guards | 7557 | 435 | 23 | `src/constants/stdlib_codata.f90` |
| danger | 530 | 83 | 2 | `test/logger/test_stdlib_logger.f90` |
| concurrency | 9 | 9 | 0 | `.github/workflows/authorship.yml` |
| connectivity | 1488 | 88 | 6 | `src/constants/stdlib_codata.f90` |
| io | 419 | 85 | 2 | `test/io/test_npy.f90` |
| crypto | 0 | 0 | 0 | - |
| ipc | 30 | 5 | 0 | `test/system/test_filesystem.f90` |
| time | 60 | 10 | 0 | `test/hashmaps/test_chaining_maps.f90` |
| serialization | 2 | 1 | 0 | `example/io/example_matrix_market.f90` |
| regex | 18 | 1 | 0 | `.github/check_ai_attribution.py` |
| events | 24 | 3 | 0 | `test/logger/test_stdlib_logger.f90` |
| tests | 0 | 0 | 0 | - |
| docs | 1184 | 80 | 2 | `src/stringlist/stdlib_stringlist_type.f90` |
| debt | 1033 | 282 | 5 | `test/logger/test_stdlib_logger.f90` |
| mutation | 9792 | 385 | 34 | `test/quadrature/test_gauss.f90` |
| dead_code | 471 | 373 | 1 | `src/logger/stdlib_logger.f90` |
| credential | 3 | 1 | 0 | `.github/check_ai_attribution.py` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 546 | 117 | 2 | `src/sorting/stdlib_sorting_radix_sort.f90` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `test/io/test_npy.f90` (Hits: 37)
- `src/logger/stdlib_logger.f90` (Hits: 32)
- `test/io/test_open.f90` (Hits: 27)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **stdlib_system.F90** (`src/system/stdlib_system.F90`) — 33 inbound connections
2. **stdlib_stats.f90** (`src/stats/stdlib_stats.f90`) — 29 inbound connections
3. **stdlib_hashmap_wrappers.f90** (`src/hashmaps/stdlib_hashmap_wrappers.f90`) — 26 inbound connections
4. **stdlib_hashmaps.f90** (`src/hashmaps/stdlib_hashmaps.f90`) — 19 inbound connections
5. **stdlib_stringlist_type.f90** (`src/stringlist/stdlib_stringlist_type.f90`) — 11 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **stdlib_system_subprocess.c** (`src/system/stdlib_system_subprocess.c`) — 13 outbound dependencies
2. **stdlib_system.c** (`src/system/stdlib_system.c`) — 11 outbound dependencies
3. **test_hash_functions.f90** (`test/hash_functions/test_hash_functions.f90`) — 8 outbound dependencies
4. **test_string_to_string.f90** (`test/string/test_string_to_string.f90`) — 8 outbound dependencies
5. **README.md** (`README.md`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `test_bitset_comparisons` **(Defensive Guards)** (@ `test/bitsets/test_stdlib_bitset_large.f90`) -> Impact: **148.9** | LOC: 93
- `parse_datetime` **(Defensive Guards)** (@ `src/datetime/stdlib_datetime.f90`) -> Impact: **140.4** | LOC: 176
- `NMHASH32_9to255` **(Many-Argument Workhorses)** (@ `test/hash_functions/nmhash.h`) -> Impact: **74.8** | LOC: 155
- `test_initialization` **(Defensive Guards)** (@ `test/bitsets/test_stdlib_bitset_large.f90`) -> Impact: **71.4** | LOC: 240
- `test_slice_string` **(Defensive Guards)** (@ `test/string/test_string_functions.f90`) -> Impact: **65.4** | LOC: 148
- `SpookyHash::Short` **(Many-Argument Workhorses)** (@ `test/hash_functions/SpookyV2.cpp`) -> Impact: **65.4** | LOC: 101
  * *Intent:* // // short hash ... it could be used on any message, // but it's used by Spooky just for short messages. //
- `test_string_operations` **(Defensive Guards)** (@ `test/bitsets/test_stdlib_bitset_large.f90`) -> Impact: **60.1** | LOC: 156
- `test_bitset_operations` **(Defensive Guards)** (@ `test/bitsets/test_stdlib_bitset_large.f90`) -> Impact: **55.8** | LOC: 182
- `test_bitset_comparisons` **(Defensive Guards)** (@ `test/bitsets/test_stdlib_bitset_64.f90`) -> Impact: **54.4** | LOC: 41
- `type` **(Compute Cores)** (@ `src/hashmaps/stdlib_hashmap_open.f90`) -> Impact: **53.1** | LOC: 101

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `test/hash_functions` | 12 | 2158.24 | 23.26% | 0.0% |
| `src/system` | 8 | 1973.36 | 50.11% | 38.94% |
| `test/string` | 7 | 1457.64 | 11.41% | 0.0% |
| `src/hashmaps` | 5 | 1300.7 | 29.12% | 5.63% |
| `test/bitsets` | 2 | 964.42 | 12.23% | 0.0% |
| `test/stats` | 7 | 953.18 | 5.13% | 0.0% |
| `src/logger` | 1 | 805.38 | 68.91% | 0.0% |
| `src/sorting` | 2 | 757.04 | 33.57% | 10.14% |
| `example/linalg` | 75 | 737.32 | 7.37% | 0.0% |
| `test/io` | 6 | 714.72 | 8.17% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/system/stdlib_system_path.f90` -> **99.9897%** Exposure
- `src/ansi/stdlib_ansi_operator.f90` -> **99.9447%** Exposure
- `.github/ISSUE_TEMPLATE/01_bug.yaml` -> **97.0688%** Exposure
- `src/system/stdlib_system.c` -> **95.9316%** Exposure
- `.github/workflows/fpm-deployment.yml` -> **88.9649%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `.github/check_ai_attribution.py` -> **100.0%** Exposure
- `config/fypp_deployment.py` -> **100.0%** Exposure
- `src/quadrature/stdlib_quadrature_gauss.f90` -> **100.0%** Exposure
- `src/sorting/stdlib_sorting_radix_sort.f90` -> **100.0%** Exposure
- `src/specialfunctions/stdlib_specialfunctions_legendre.f90` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/system/stdlib_system_path.f90` -> **16** Orphaned Functions | **0** Duplicates
- `src/system/stdlib_system_subprocess.F90` -> **10** Orphaned Functions | **0** Duplicates
- `src/system/stdlib_system.c` -> **9** Orphaned Functions | **0** Duplicates
- `src/system/stdlib_system_subprocess.c` -> **7** Orphaned Functions | **0** Duplicates
- `src/ansi/stdlib_ansi_operator.f90` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `2` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `923` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `test/hash_functions/nmhash.h` (C | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.568)
- **Top Global Matches:** file_cluster_4: 7.568, file_cluster_16: 11.146, file_cluster_9: 11.597
- **Magnitude:** 1061.84 | **LOC:** 834 | **CtrlFlow:** 11.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 2.896; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (90.3%), Complexity Load (formerly Cognitive Load) (60.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (28.7%)
- **Documentation Coverage:** 88.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NMHASH32_9to255` **(Many-Argument Workhorses)** (Impact: 74.8)
  * `NMHASH32` **(Many-Argument Workhorses)** (Impact: 28.2)
  * `NMHASH32_long_round_sse` **(Many-Argument Workhorses)** (Impact: 26.3)
  * `NMHASH32_long_round_scalar` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `NMHASH32X` **(C Struct Operations)** (Impact: 25.9)
    * *Intent:* /* use 32*32->32 multiplication for short hash */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 233 instances
* *State Mutation (weighted view):* 799
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 333`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 92`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.896
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003711
  * `Imports (Out-Degree: 0):` emmintrin.h, immintrin.h, intrin.h, stdalign.h, stdint.h, string.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/logger/stdlib_logger.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.42)
- **Top Global Matches:** file_cluster_6: 8.42, file_cluster_4: 9.859, file_cluster_9: 15.543
- **Magnitude:** 805.38 | **LOC:** 1567 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 8.869; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (68.9%), Connectivity (formerly Api Exposure) (64.1%), Guard Balance (formerly Safety Score) (52.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `log_message` **(Many-Argument Workhorses)** (Impact: 49.9)
  * `add_log_file` **(Many-Argument Workhorses)** (Impact: 45.4)
  * `log_text_error` **(Many-Argument Workhorses)** (Impact: 31.7)
  * `configuration` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `remove_log_unit` **(Many-Argument Workhorses)** (Impact: 26.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 13 instances
* *Amplified Cascading Flux:* 90 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 327
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 156`, Structural Keywords (return/def/void/export) `structural_boundaries: 255`, Calls & Signatures With Arguments `args: 159`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 147`, Commented-Out Code `dead_code: 23`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 38`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 151`, Immutability (const/readonly/final) `immutability_locks: 70`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.869
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.011132
  * `Imports (Out-Degree: 0):` stdlib_ascii, stdlib_optval
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/sorting/stdlib_sorting_radix_sort.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.543)
- **Top Global Matches:** file_cluster_9: 6.543, file_cluster_15: 10.024, file_cluster_16: 10.26
- **Magnitude:** 756.04 | **LOC:** 467 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 1.454; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `int16_radix_sort` **(Defensive Guards)** (Impact: 28.6)
  * `int32_radix_sort` **(Defensive Guards)** (Impact: 28.4)
  * `int64_radix_sort` **(Defensive Guards)** (Impact: 28.4)
  * `radix_sort_u64_helper` **(Many-Argument Workhorses)** (Impact: 26.2)
  * `sp_radix_sort` **(Many-Argument Workhorses)** (Impact: 22.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 177 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 545
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 74`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 191`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` iso_c_binding, stdlib_sorting
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/datetime/stdlib_datetime.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.347)
- **Top Global Matches:** file_cluster_4: 8.347, file_cluster_15: 9.327, file_cluster_11: 9.938
- **Magnitude:** 693.04 | **LOC:** 803 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 3.926; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (87.0%), Connectivity (formerly Api Exposure) (70.7%), Guard Balance (formerly Safety Score) (56.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_datetime` **(Defensive Guards)** (Impact: 140.4)
  * `format_timedelta` **(Defensive Guards)** (Impact: 34.3)
  * `datetime` **(Defensive Guards)** (Impact: 28.1)
  * `timedelta` **(Defensive Guards)** (Impact: 16.0)
  * `civil_from_days` **(Many-Argument Workhorses)** (Impact: 14.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 80 instances
* *State Mutation (weighted view):* 280
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 109`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 142`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 120`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 51`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 99`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 55`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.926
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003711
  * `Imports (Out-Degree: 0):` stdlib_kinds, stdlib_strings
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/ascii/test_ascii.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.044)
- **Top Global Matches:** file_cluster_9: 7.044, file_cluster_15: 8.731, file_cluster_16: 9.275
- **Magnitude:** 687.84 | **LOC:** 987 | **CtrlFlow:** 29.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.454; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (60.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (31.5%), Complexity Load (formerly Cognitive Load) (17.2%)
- **Documentation Coverage:** 97.5904% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `validate` **(Compute Cores)** (Impact: 28.9)
  * `test_is_punctuation_short` **(Defensive Guards)** (Impact: 22.1)
  * `test_to_title_string` **(Defensive Guards)** (Impact: 13.0)
  * `test_to_sentence_string` **(Defensive Guards)** (Impact: 13.0)
  * `test_is_graphical_short` **(Defensive Guards)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 72 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 228
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 203`, Structural Keywords (return/def/void/export) `structural_boundaries: 248`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 84`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 42`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 250`, Documentation Blocks `doc: 39`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` iso_fortran_env, stdlib_ascii, stdlib_kinds, test_ascii, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/bitsets/test_stdlib_bitset_large.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 18.846)
- **Top Global Matches:** file_cluster_3: 18.846, file_cluster_1: 30.552, file_cluster_8: 40.164
- **Magnitude:** 658.08 | **LOC:** 1176 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (38.6%), Guard Balance (formerly Safety Score) (34.6%), Complexity Load (formerly Cognitive Load) (15.4%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_bitset_comparisons` **(Defensive Guards)** (Impact: 148.9)
  * `test_initialization` **(Defensive Guards)** (Impact: 71.4)
  * `test_string_operations` **(Defensive Guards)** (Impact: 60.1)
  * `test_bitset_operations` **(Defensive Guards)** (Impact: 55.8)
  * `test_bitset_inquiry` **(Defensive Guards)** (Impact: 51.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 44 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 136
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 194`, Structural Keywords (return/def/void/export) `structural_boundaries: 223`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 48`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 10`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 224`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` iso_fortran_env, stdlib_bitsets, stdlib_kinds, test_stdlib_bitset_large, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/quadrature/test_gauss.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.181)
- **Top Global Matches:** file_cluster_2: 6.181, file_cluster_15: 6.588, file_cluster_11: 7.338
- **Magnitude:** 528.8 | **LOC:** 658 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.454; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (43.6%), Complexity Load (formerly Cognitive Load) (21.0%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_gauss_lobatto_64` **(I/O & Config Routines)** (Impact: 7.8)
  * `test_gauss_64` **(I/O & Config Routines)** (Impact: 7.3)
  * `test_gauss_32` **(I/O & Config Routines)** (Impact: 7.0)
  * `test_gauss_lobatto_32` **(I/O & Config Routines)** (Impact: 7.0)
  * `test_gauss_analytic` **(Defensive Guards)** (Impact: 5.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 14 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 448
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 71`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 420`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 11`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 34`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` iso_fortran_env, stdlib_kinds, stdlib_quadrature, test_gauss, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/string/test_string_intrinsic.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.93)
- **Top Global Matches:** file_cluster_15: 7.93, file_cluster_16: 8.594, file_cluster_11: 9.283
- **Magnitude:** 527.1 | **LOC:** 766 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 1.454; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (64.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (28.1%), Complexity Load (formerly Cognitive Load) (15.4%)
- **Documentation Coverage:** 43.9024% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_move` **(Defensive Guards)** (Impact: 34.8)
  * `gen_scan` **(Defensive Guards)** (Impact: 15.5)
  * `gen_verify` **(Defensive Guards)** (Impact: 15.5)
  * `gen_index` **(Defensive Guards)** (Impact: 15.5)
  * `test_verify` **(Defensive Guards)** (Impact: 11.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 58 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 187
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 96`, Structural Keywords (return/def/void/export) `structural_boundaries: 183`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 71`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 41`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 222`, Documentation Blocks `doc: 67`, Immutability (const/readonly/final) `immutability_locks: 38`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` iso_fortran_env, stdlib_string_type, test_string_intrinsic, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/hashmaps/stdlib_hashmap_open.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.319)
- **Top Global Matches:** file_cluster_6: 6.319, file_cluster_4: 10.828, file_cluster_8: 15.056
- **Magnitude:** 516.22 | **LOC:** 914 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 1.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (57.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `type` **(Compute Cores)** (Impact: 53.1)
  * `init_open_map` **(Many-Argument Workhorses)** (Impact: 45.6)
  * `map_open_entry` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `in_open_map` **(Defensive Guards)** (Impact: 30.9)
  * `get_other_open_data` **(Defensive Guards)** (Impact: 26.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 17 instances
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 56 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 186
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 78`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 74`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 6`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 104`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` iso_fortran_env, stdlib_hashmap_wrappers, stdlib_hashmaps
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/system/stdlib_system.F90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.463)
- **Top Global Matches:** file_cluster_15: 7.463, file_cluster_11: 8.35, file_cluster_16: 8.383
- **Magnitude:** 500.6 | **LOC:** 1489 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **6**; blast radius 44.341; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Connectivity (formerly Api Exposure) (99.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.8%)
- **Documentation Coverage:** 84.4037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_runtime_os` **(I/O & Config Routines)** (Impact: 24.5)
  * `make_directory_all` **(Compute Cores)** (Impact: 16.4)
  * `OS_NAME` **(Defensive Guards)** (Impact: 16.3)
  * `stdlib_setenv` **(Defensive Guards)** (Impact: 13.8)
  * `delete_file` **(Defensive Guards)** (Impact: 10.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 285`, Calls & Signatures With Arguments `args: 262`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 54`
* *Risk/State:* State Mutation `state_mutation: 73`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 86`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 134`, Documentation Blocks `doc: 96`, Immutability (const/readonly/final) `immutability_locks: 79`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 44.341
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.061425
  * `Imports (Out-Degree: 0):` iso_c_binding, stdlib_error, stdlib_kinds, stdlib_optval, stdlib_string_type, stdlib_strings
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `test/datetime/test_datetime.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.455)
- **Top Global Matches:** file_cluster_15: 6.455, file_cluster_2: 7.104, file_cluster_16: 7.363
- **Magnitude:** 496.9 | **LOC:** 769 | **CtrlFlow:** 16.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (62.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.6%), Complexity Load (formerly Cognitive Load) (22.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_timedelta_ms_rollover` **(Defensive Guards)** (Impact: 12.8)
  * `test_format_timedelta` **(Defensive Guards)** (Impact: 12.2)
  * `test_format_timedelta_compact` **(Defensive Guards)** (Impact: 12.2)
  * `test_dt_plus_td` **(Defensive Guards)** (Impact: 11.4)
  * `test_constructor_datetime` **(Defensive Guards)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 56 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 190
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 169`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 78`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 40`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 193`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` iso_fortran_env, stdlib_datetime, stdlib_kinds, test_datetime, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/hashmaps/stdlib_hashmap_chaining.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.802)
- **Top Global Matches:** file_cluster_4: 7.802, file_cluster_6: 9.147, file_cluster_9: 13.306
- **Magnitude:** 454.5 | **LOC:** 884 | **CtrlFlow:** 20.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 1.866; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.9%), Guard Balance (formerly Safety Score) (44.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init_chaining_map` **(Many-Argument Workhorses)** (Impact: 42.7)
  * `map_chain_entry` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `remove_chaining_entry` **(Many-Argument Workhorses)** (Impact: 29.3)
  * `get_other_chaining_data` **(Defensive Guards)** (Impact: 26.7)
  * `set_other_chaining_data` **(Defensive Guards)** (Impact: 22.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 11 instances
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 46 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 57`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 109`, Immutability (const/readonly/final) `immutability_locks: 21`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.866
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001855
  * `Imports (Out-Degree: 2):` stdlib_hashmaps
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/string/test_string_functions.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.811)
- **Top Global Matches:** file_cluster_4: 7.811, file_cluster_6: 9.822, file_cluster_9: 12.847
- **Magnitude:** 417.66 | **LOC:** 739 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.454; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (32.2%), Complexity Load (formerly Cognitive Load) (14.1%)
- **Documentation Coverage:** 94.7368% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_slice_string` **(Defensive Guards)** (Impact: 65.4)
  * `test_slice_gen` **(Defensive Guards)** (Impact: 31.0)
  * `test_replace_all` **(Defensive Guards)** (Impact: 23.5)
  * `test_count` **(Defensive Guards)** (Impact: 21.2)
  * `reference_slice` **(Defensive Guards)** (Impact: 19.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 27 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 137`, Structural Keywords (return/def/void/export) `structural_boundaries: 171`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 65`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 19`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 172`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` iso_fortran_env, stdlib_optval, stdlib_string_type, stdlib_strings, test_string_functions, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/system/stdlib_system_subprocess.F90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.451)
- **Top Global Matches:** file_cluster_4: 7.451, file_cluster_15: 10.33, file_cluster_16: 11.095
- **Magnitude:** 394.4 | **LOC:** 743 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (46.3%), Complexity Load (formerly Cognitive Load) (42.8%)
- **Documentation Coverage:** 61.5385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_open` **(Many-Argument Workhorses)** (Impact: 49.6)
  * `getfile` **(Many-Argument Workhorses)** (Impact: 37.6)
  * `assemble_cmd` **(Defensive Guards)** (Impact: 17.4)
  * `save_completed_state` **(Defensive Guards)** (Impact: 12.5)
  * `launch_synchronous` **(Defensive Guards)** (Impact: 12.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 47 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 195`, Calls & Signatures With Arguments `args: 166`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 59`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 118`, Documentation Blocks `doc: 77`, Immutability (const/readonly/final) `immutability_locks: 53`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` iso_c_binding, iso_fortran_env, stdlib_linalg_state, stdlib_strings, stdlib_system
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/constants/stdlib_codata.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.605)
- **Top Global Matches:** file_cluster_2: 6.605, file_cluster_17: 6.713, file_cluster_15: 7.94
- **Magnitude:** 392.42 | **LOC:** 1784 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 3.926; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (95.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 356`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 356`, Immutability (const/readonly/final) `immutability_locks: 356`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.926
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003711
  * `Imports (Out-Degree: 0):` stdlib_codata_type, stdlib_kinds
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/hash_functions/SpookyV2.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.58)
- **Top Global Matches:** file_cluster_6: 6.58, file_cluster_8: 11.823, file_cluster_4: 13.665
- **Magnitude:** 342.32 | **LOC:** 352 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 14.516; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (82.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.5%)
- **Documentation Coverage:** 88.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SpookyHash::Short` **(Many-Argument Workhorses)** (Impact: 65.4)
    * *Intent:* // // short hash ... it could be used on any message, // but it's used by Spooky just for short mess...
  * `SpookyHash::Update` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* // add a message fragment to the state
  * `SpookyHash::Hash128` **(Many-Argument Workhorses)** (Impact: 18.7)
    * *Intent:* // do the whole hash in one call
  * `SpookyHash::Final` **(Many-Argument Workhorses)** (Impact: 7.5)
    * *Intent:* // report the hash for the concatenation of all message fragments so far
  * `SpookyHash::Init` **(Parameter Forwarders)** (Impact: 2.1)
    * *Intent:* // init spooky state
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 219
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 91`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.516
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005566
  * `Imports (Out-Degree: 1):` SpookyV2.h, memory.h
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/system/stdlib_load_library.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.09)
- **Top Global Matches:** file_cluster_15: 7.09, file_cluster_16: 7.88, file_cluster_11: 8.55
- **Magnitude:** 335.0 | **LOC:** 510 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 3.926; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (58.1%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 20.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lib_open` **(Many-Argument Workhorses)** (Impact: 30.0)
  * `candidate_names` **(Defensive Guards)** (Impact: 18.8)
  * `lookup` **(Many-Argument Workhorses)** (Impact: 15.0)
  * `lib_close` **(Defensive Guards)** (Impact: 8.3)
  * `library_filename` **(Defensive Guards)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 56 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 172
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 97`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* State Mutation `state_mutation: 60`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 24`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 114`, Immutability (const/readonly/final) `immutability_locks: 27`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.926
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.003711
  * `Imports (Out-Degree: 1):` iso_c_binding, stdlib_error, stdlib_kinds, stdlib_string_type, stdlib_strings, stdlib_system
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/stringlist/stdlib_stringlist_type.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.237)
- **Top Global Matches:** file_cluster_15: 7.237, file_cluster_11: 7.518, file_cluster_16: 8.003
- **Magnitude:** 318.12 | **LOC:** 736 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **2**; blast radius 15.049; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (70.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `insert_before_empty_positions` **(Defensive Guards)** (Impact: 9.7)
  * `eq_stringlist` **(Defensive Guards)** (Impact: 7.8)
  * `eq_stringlist_carray` **(Defensive Guards)** (Impact: 7.8)
  * `eq_stringlist_sarray` **(Defensive Guards)** (Impact: 7.8)
  * `insert_before_stringlist_int_impl` **(Defensive Guards)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 42 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 139`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* State Mutation `state_mutation: 68`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 32`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 87`, Documentation Blocks `doc: 142`, Immutability (const/readonly/final) `immutability_locks: 70`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 15.049
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.020408
  * `Imports (Out-Degree: 0):` stdlib_math, stdlib_string_type
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `test/bitsets/test_stdlib_bitset_64.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.945)
- **Top Global Matches:** file_cluster_6: 7.945, file_cluster_4: 8.899, file_cluster_9: 15.076
- **Magnitude:** 306.34 | **LOC:** 623 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (47.2%), Guard Balance (formerly Safety Score) (30.3%), Complexity Load (formerly Cognitive Load) (9.1%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_bitset_comparisons` **(Defensive Guards)** (Impact: 54.4)
  * `test_initialization` **(Defensive Guards)** (Impact: 36.4)
  * `test_io` **(Defensive Guards)** (Impact: 21.9)
  * `test_bitset_inquiry` **(Defensive Guards)** (Impact: 19.9)
  * `test_bit_operations` **(Defensive Guards)** (Impact: 19.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 16 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 89`, Structural Keywords (return/def/void/export) `structural_boundaries: 126`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 20`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 16`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 125`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` iso_fortran_env, stdlib_bitsets, stdlib_kinds, test_stdlib_bitset_64, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/stats/test_moment.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.616)
- **Top Global Matches:** file_cluster_15: 8.616, file_cluster_16: 9.407, file_cluster_11: 9.408
- **Magnitude:** 295.64 | **LOC:** 1093 | **CtrlFlow:** 0.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (72.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (23.7%), Complexity Load (formerly Cognitive Load) (1.5%)
- **Documentation Coverage:** 98.8506% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tester` **(Defensive Guards)** (Impact: 4.5)
  * `collect_moment` **(I/O & Config Routines)** (Impact: 2.9)
  * `test_sp_dim3_order2` **(Defensive Guards)** (Impact: 2.7)
  * `test_dp_dim3_order2` **(Defensive Guards)** (Impact: 2.7)
  * `test_int32_dim3_order2` **(Defensive Guards)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 88`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 267`, Documentation Blocks `doc: 86`, Immutability (const/readonly/final) `immutability_locks: 89`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` ieee_arithmetic, iso_fortran_env, stdlib_kinds, stdlib_stats, test_moment, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/system/stdlib_system_subprocess.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.696)
- **Top Global Matches:** file_cluster_15: 5.696, file_cluster_16: 7.734, file_cluster_11: 7.971
- **Magnitude:** 289.7 | **LOC:** 437 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 1.454; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.2%), Complexity Load (formerly Cognitive Load) (66.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `process_create_windows` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* // On Windows systems: create a new process
  * `process_query_status_windows` **(Many-Argument Workhorses)** (Impact: 24.8)
    * *Intent:* // Query process state on a Windows system
  * `process_query_status_unix` **(Many-Argument Workhorses)** (Impact: 24.3)
    * *Intent:* ///////////////////////////////////////////////////////////////////////////////////// // Unix-specif...
  * `process_wait` **(Compute Cores)** (Impact: 17.8)
    * *Intent:* // Cross-platform interface: sleep(seconds)
  * `process_kill_windows` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* // Kill a process on Windows by sending a PROCESS_TERMINATE signal. // Return true if the operation ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 39 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 120
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 45`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 42`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 17`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` errno.h, signal.h, stdbool.h, stdint.h, stdio.h, stdlib.h, string.h, stat.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/array/test_logicalloc.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.866)
- **Top Global Matches:** file_cluster_15: 6.866, file_cluster_2: 7.469, file_cluster_11: 7.76
- **Magnitude:** 274.1 | **LOC:** 369 | **CtrlFlow:** 8.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.7%), Connectivity (formerly Api Exposure) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.3%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_trueloc_where` **(Defensive Guards)** (Impact: 7.3)
  * `test_falseloc_where` **(Defensive Guards)** (Impact: 7.3)
  * `test_trueloc_pack` **(Defensive Guards)** (Impact: 6.0)
  * `test_falseloc_pack` **(Defensive Guards)** (Impact: 6.0)
  * `test_trueloc_merge` **(Defensive Guards)** (Impact: 5.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 20 instances
* *Amplified Cascading Flux:* 56 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 72`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 15`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 50`, Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` iso_fortran_env, stdlib_array, stdlib_kinds, stdlib_strings, test_logicalloc, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/system/test_filesystem.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.5)
- **Top Global Matches:** file_cluster_15: 7.5, file_cluster_16: 8.16, file_cluster_2: 8.353
- **Magnitude:** 254.32 | **LOC:** 592 | **CtrlFlow:** 18.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (36.1%), Complexity Load (formerly Cognitive Load) (11.5%)
- **Documentation Coverage:** 90.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exists_symlink` **(Defensive Guards)** (Impact: 20.8)
  * `test_cwd` **(Defensive Guards)** (Impact: 16.7)
  * `test_exists_dir` **(Defensive Guards)** (Impact: 13.3)
  * `test_make_directory_all` **(Defensive Guards)** (Impact: 11.2)
  * `test_delete_directory` **(Defensive Guards)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 23 instances
* *Amplified Cascading Flux:* 16 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 125`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 23`, State Mutation `state_mutation: 32`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 20`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` iso_fortran_env, stdlib_error, stdlib_strings, stdlib_system, test_filesystem, testdrive
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `.github/check_ai_attribution.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.895)
- **Top Global Matches:** file_cluster_12: 7.895, file_cluster_15: 8.871, file_cluster_9: 9.317
- **Magnitude:** 246.98 | **LOC:** 363 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.454; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (53.6%)
- **Documentation Coverage:** 48.625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `commits` **(I/O & Config Routines)** (Impact: 16.8)
    * *Intent:* """(sha, author, message) of every non-merge commit in the pull request."""
  * `main` **(I/O & Config Routines)** (Impact: 16.1)
  * `line_finding` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* """The first pattern that hits `line`, or None."""
  * `selftest` **(Compute Cores)** (Impact: 11.9)
  * `check_text` **(Generic / Templated Code)** (Impact: 4.6)
    * *Intent:* """(line number, finding) for every line of `text` that credits an AI tool."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 154
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 66`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, os, re, subprocess, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/logger/test_stdlib_logger.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 16.354)
- **Top Global Matches:** file_cluster_3: 16.354, file_cluster_1: 33.897, file_cluster_8: 37.233
- **Magnitude:** 242.74 | **LOC:** 846 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 1.454; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.9%), Complexity Load (formerly Cognitive Load) (9.2%), Connectivity (formerly Api Exposure) (5.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_adding_log_units` **(I/O & Config Routines)** (Impact: 50.0)
  * `test_logging_configuration` **(I/O & Config Routines)** (Impact: 42.2)
  * `test_removing_log_units` **(I/O & Config Routines)** (Impact: 34.6)
  * `test_adding_log_files` **(I/O & Config Routines)** (Impact: 27.6)
  * `test_level` **(I/O & Config Routines)** (Impact: 19.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 64 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 128`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 64`, State Mutation `state_mutation: 35`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 66`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.454
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` stdlib_logger
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `example/linalg/example_diag5.f90` (FORTRAN) | Magnitude: 4.7 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Variable Declarations (core_var_decl: 4), Short Names (design_short_vars: 4)
- `example/quadrature/example_simps_weights.f90` (FORTRAN) | Magnitude: 2.68 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Defensive Checks (assert/try/guards) (safety: 2), Function Declarations (func_start: 1)
- `example/quadrature/example_trapz_weights.f90` (FORTRAN) | Magnitude: 2.68 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Defensive Checks (assert/try/guards) (safety: 2), Function Declarations (func_start: 1)
- `example/bitsets/example_bitsets_bits.f90` (FORTRAN) | Magnitude: 5.84 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Defensive Checks (assert/try/guards) (safety: 2), Branches & Conditionals (branch: 1)
- `example/specialfunctions_activations/example_elu.f90` (FORTRAN) | Magnitude: 3.82 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 3), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `example/quadrature/example_gauss_legendre.f90` (FORTRAN) | Magnitude: 1.68 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Defensive Checks (assert/try/guards) (safety: 2), Imports & Includes (import: 2)
- `example/quadrature/example_gauss_legendre_lobatto.f90` (FORTRAN) | Magnitude: 1.68 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Defensive Checks (assert/try/guards) (safety: 2), Imports & Includes (import: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `example/specialmatrices/example_sym_tridiagonal_dp_type.f90` (FORTRAN) | Magnitude: 3.12 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Defensive Checks (assert/try/guards) (safety: 2), Imports & Includes (import: 2)
- `example/linalg/example_diag4.f90` (FORTRAN) | Magnitude: 2.58 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Space Indentation (indent_spaces: 7), Defensive Checks (assert/try/guards) (safety: 2), Variable Declarations (core_var_decl: 2)
- `example/quadrature/example_simps.f90` (FORTRAN) | Magnitude: 1.66 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 6), Defensive Checks (assert/try/guards) (safety: 2), Print / Console Output (debug_prints: 2)
- `example/quadrature/example_trapz.f90` (FORTRAN) | Magnitude: 1.66 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 6), Defensive Checks (assert/try/guards) (safety: 2), Print / Console Output (debug_prints: 2)
- `example/hashmaps/example_hashmaps_free_key.f90` (FORTRAN) | Magnitude: 2.84 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Defensive Checks (assert/try/guards) (safety: 4), Calls & Signatures With Arguments (args: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `.github/check_ai_attribution.py` -> **Jeremie Vandenplas** (100.0% isolated ownership) | Magnitude: 246.98
- `config/fypp_deployment.py` -> **Jeremie Vandenplas** (100.0% isolated ownership) | Magnitude: 162.46
- `example/linalg/example_solve_custom.f90` -> **Jeremie Vandenplas** (100.0% isolated ownership) | Magnitude: 92.04

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/system/stdlib_load_library.f90` -> **Severity: 0.001** (Bridge: 0.0 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/system/stdlib_system.F90` -> **Severity: 2.571** (Embedded: 0.0614 * Error Risk: 41.8495%)
- `src/hashmaps/stdlib_hashmap_wrappers.f90` -> **Severity: 1.036** (Embedded: 0.0505 * Error Risk: 20.519%)
- `src/stringlist/stdlib_stringlist_type.f90` -> **Severity: 0.896** (Embedded: 0.0204 * Error Risk: 43.8992%)
- `src/logger/stdlib_logger.f90` -> **Severity: 0.589** (Embedded: 0.0111 * Error Risk: 52.9168%)
- `src/hashmaps/stdlib_hashmaps.f90` -> **Severity: 0.575** (Embedded: 0.0352 * Error Risk: 16.3055%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/hashmaps/stdlib_hashmap_wrappers.f90` -> **Severity: 3977.6** (Blast Radius: 39.776 * Doc Risk: 100.0%)
- `src/system/stdlib_system.F90` -> **Severity: 3742.544** (Blast Radius: 44.341 * Doc Risk: 84.4037%)
- `src/hashmaps/stdlib_hashmaps.f90` -> **Severity: 1749.0** (Blast Radius: 17.49 * Doc Risk: 100.0%)
- `test/hash_functions/SpookyV2.cpp` -> **Severity: 1286.118** (Blast Radius: 14.516 * Doc Risk: 88.6%)
- `test/hash_functions/SpookyV2.h` -> **Severity: 1286.118** (Blast Radius: 14.516 * Doc Risk: 88.6%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3046 call pairs -- scoped 25.9%, unique 0.2%, ambiguous 1.2%, external 72.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| fortran | 2723 | 25.4% | 0.3% | 1.2% | 73.1% |
| c | 174 | 24.1% | 0.0% | 1.1% | 74.7% |
| python | 92 | 22.8% | 0.0% | 0.0% | 77.2% |
| cpp | 56 | 58.9% | 0.0% | 0.0% | 41.1% |
| shell | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 442 source files by call graph, 4 headers by include count, 94 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/system/stdlib_system.F90` | 22 (+8 possible) | 49 | 27 |
| `src/hashmaps/stdlib_hashmap_wrappers.f90` | 10 | 10 | 0 |
| `src/hashmaps/stdlib_hashmaps.f90` | 4 | 6 | 0 |
| `src/array/stdlib_array.f90` | 3 | 12 | 12 |
| `src/datetime/stdlib_datetime.f90` | 2 | 31 | 39 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| fypp | 1 | 1 | 0 |
| joblib | 1 | 1 | 0 |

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
