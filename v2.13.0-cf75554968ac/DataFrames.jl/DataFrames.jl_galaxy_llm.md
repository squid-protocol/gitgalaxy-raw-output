# ARCHITECTURAL_BRIEF: DataFrames.jl
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/JuliaData/DataFrames.jl.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 102 analyzed artifact(s), 45317 LOC.
- **Load-bearing artifact:** `src/abstractdataframe/iteration.jl` -- 31 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `.github/workflows/ci.yml` -- pulls in 9 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/abstractdataframe/abstractdataframe.jl` at magnitude 1023.7 (structural weight, not risk).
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
| Total Artifacts | 113 |
| Analyzed Artifacts (Scanned) | 102 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 11 |
| Total LOC | 45317 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 90.3% |
| Dominant Lang | JULIA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2556 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1788 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 20.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1092 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JULIA | 71 | 45002 | 69.6% |
| MARKDOWN | 24 | 0 | 23.5% |
| YAML | 4 | 149 | 3.9% |
| SHELL | 2 | 15 | 2.0% |
| CSV | 1 | 151 | 1.0% |

## 4.1 SOURCE ENCODINGS
All 102 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 30%, State Mutators Files 28%, Declarative / Non-Code 25%, Large Core Modules (2) 6%, Large Core Modules (3) 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 78 | 76.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 24 | 23.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 11*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.jl`: 1x Excluded (Lexical Monotony: High structural repetition detected in 2177 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 3046 LOC)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.bib`: 1x Excluded (Unsupported Extension: '.bib')
- `.ico`: 1x Excluded (Explicitly Denied Extension: '.ico')
- `.csv`: 1x Excluded (Embedded Array/Matrix Payload: 9009 commas in 1002 LOC)
- `.png`: 1x Excluded (Explicitly Denied Extension: '.png')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 66.4 | 10.9 | 6.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.0 | 41.4 | 39.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 53.0 | 5.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 30.3 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 33.1 | 0.7 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 99.6 | 4.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 99.9 | 15.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 14.8 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 54.3 | 75.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 912 | 49 | 26 | `test/join.jl` |
| cleanup | 6 | 3 | 0 | `test/dataframerow.jl` |
| guards | 1575 | 62 | 46 | `test/grouping.jl` |
| danger | 3324 | 38 | 101 | `src/abstractdataframe/abstractdataframe.jl` |
| concurrency | 79 | 13 | 2 | `test/multithreading.jl` |
| connectivity | 6 | 3 | 0 | `src/other/tables.jl` |
| io | 74 | 12 | 1 | `src/abstractdataframe/io.jl` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 11 | 3 | 0 | `test/dataframe.jl` |
| serialization | 0 | 0 | 0 | - |
| regex | 83 | 5 | 0 | `test/insertion.jl` |
| events | 459 | 14 | 2 | `test/insertion.jl` |
| tests | 11797 | 29 | 322 | `test/metadata.jl` |
| docs | 339 | 29 | 11 | `src/abstractdataframe/abstractdataframe.jl` |
| debt | 84 | 25 | 2 | `src/abstractdataframe/io.jl` |
| mutation | 12453 | 73 | 290 | `test/grouping.jl` |
| dead_code | 61 | 23 | 2 | `src/abstractdataframe/abstractdataframe.jl` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 300 | 36 | 8 | `test/index.jl` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.2133**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `src/abstractdataframe/io.jl` (Hits: 24)
- `test/io.jl` (Hits: 13)
- `src/groupeddataframe/show.jl` (Hits: 12)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **iteration.jl** (`src/abstractdataframe/iteration.jl`) — 31 inbound connections
2. **abstractdataframe.jl** (`src/abstractdataframe/abstractdataframe.jl`) — 29 inbound connections
3. **dataframe.jl** (`src/dataframe/dataframe.jl`) — 22 inbound connections
4. **utils.jl** (`src/other/utils.jl`) — 14 inbound connections
5. **DataFrames.jl** (`src/DataFrames.jl`) — 13 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **ci.yml** (`.github/workflows/ci.yml`) — 9 outbound dependencies
2. **constructor_and_indexing_performance.jl** (`benchmarks/constructor_and_indexing/constructor_and_indexing_performance.jl`) — 4 outbound dependencies
3. **grouping_performance.jl** (`benchmarks/grouping_performance.jl`) — 4 outbound dependencies
4. **join_performance.jl** (`benchmarks/joins/join_performance.jl`) — 4 outbound dependencies
5. **make.jl** (`docs/make.jl`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `Anonymous_Block_[Truncated]` **(Many-Argument Workhorses)** (@ `src/join/composer.jl`) -> Impact: **358.4** | LOC: 1488
- `_row_inserter!` **(Many-Argument Workhorses)** (@ `src/dataframe/insertion.jl`) -> Impact: **235.9** | LOC: 193
- `row_group_slots!_[Truncated]` **(Many-Argument Workhorses)** (@ `src/groupeddataframe/utils.jl`) -> Impact: **158.2** | LOC: 225
  * *Intent:* # Optimized method for arrays for which DataAPI.refpool is defined and returns an AbstractVector
- `Anonymous_Block_[Truncated]` **(Many-Argument Workhorses)** (@ `src/abstractdataframe/show.jl`) -> Impact: **157.1** | LOC: 356
- `show_[Truncated]` **(Many-Argument Workhorses)** (@ `src/groupeddataframe/show.jl`) -> Impact: **155.2** | LOC: 195
- `_show` **(Many-Argument Workhorses)** (@ `src/abstractdataframe/show.jl`) -> Impact: **153.6** | LOC: 352
  * *Intent:* # When PrettyTables v2 is more widely adopted in the ecosystem, we can remove this # function. In this case, we should also update the compat bounds i...
- `select_transform!` **(Many-Argument Workhorses)** (@ `src/abstractdataframe/selection.jl`) -> Impact: **152.9** | LOC: 117
- `_spawn_for_chunks_helper_[Truncated]` **(Many-Argument Workhorses)** (@ `src/other/utils.jl`) -> Impact: **145.8** | LOC: 316
- `insertcols!` **(Many-Argument Workhorses)** (@ `src/abstractdataframe/abstractdataframe.jl`) -> Impact: **128.4** | LOC: 134
- `_join` **(Many-Argument Workhorses)** (@ `src/join/composer.jl`) -> Impact: **121.5** | LOC: 143

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/abstractdataframe` | 12 | 4529.16 | 11.74% | 9.42% |
| `test` | 30 | 2631.12 | 4.75% | 0.0% |
| `src/groupeddataframe` | 7 | 2572.48 | 22.84% | 10.01% |
| `src/join` | 3 | 1547.62 | 12.94% | 11.59% |
| `src/other` | 7 | 1529.68 | 20.62% | 12.93% |
| `src/dataframe` | 2 | 1517.52 | 33.11% | 5.9% |
| `src/dataframerow` | 2 | 268.84 | 6.15% | 13.79% |
| `src/subdataframe` | 1 | 247.2 | 24.96% | 52.97% |
| `docs/src/man` | 13 | 182.94 | 0.0% | 0.0% |
| `benchmarks/joins` | 3 | 104.48 | 9.01% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/subdataframe/subdataframe.jl` -> **52.9727%** Exposure
- `src/abstractdataframe/prettytables_v2.jl` -> **37.7541%** Exposure
- `src/other/names.jl` -> **37.7541%** Exposure
- `src/dataframerow/dataframerow.jl` -> **27.5784%** Exposure
- `src/join/core.jl` -> **24.7265%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `benchmarks/constructor_and_indexing/constructor_and_indexing_performance.jl` -> **99.9254%** Exposure
- `src/other/precompile.jl` -> **99.5403%** Exposure
- `src/dataframe/insertion.jl` -> **99.5018%** Exposure
- `src/other/index.jl` -> **96.9427%** Exposure
- `src/other/broadcasting.jl` -> **86.4303%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/join.jl` -> **0** Orphaned Functions | **12** Duplicates
- `src/abstractdataframe/abstractdataframe.jl` -> **6** Orphaned Functions | **0** Duplicates
- `src/dataframerow/dataframerow.jl` -> **6** Orphaned Functions | **0** Duplicates
- `src/other/metadata.jl` -> **6** Orphaned Functions | **0** Duplicates
- `src/join/core.jl` -> **5** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `88` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/abstractdataframe/abstractdataframe.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.858)
- **Top Global Matches:** file_cluster_4: 7.858, file_cluster_15: 8.568, file_cluster_16: 10.106
- **Magnitude:** 1023.7 | **LOC:** 2997 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); blast radius 94.167; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (94.7%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (22.5%)
- **Documentation Coverage:** 53.5088% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `insertcols!` **(Many-Argument Workhorses)** (Impact: 128.4)
  * `_describe` **(Many-Argument Workhorses)** (Impact: 45.7)
  * `fillcombinations` **(Many-Argument Workhorses)** (Impact: 40.8)
  * `flatten` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `dropmissing` **(Many-Argument Workhorses)** (Impact: 28.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 25 instances
* *Amplified Cascading Flux:* 21 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 455
* *State Mutation (weighted view):* 74
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 213`, Structural Keywords (return/def/void/export) `structural_boundaries: 227`, Calls & Signatures With Arguments `args: 108`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 480`, State Mutation `state_mutation: 32`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 62`, Documentation Blocks `doc: 82`, Immutability (const/readonly/final) `immutability_locks: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 94.167
  * `Betweenness (structural):` 0.018741 | `Closeness (structural):` 0.324887
  * `Imports (Out-Degree: 11):` None
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `src/join/composer.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.976)
- **Top Global Matches:** file_cluster_6: 6.976, file_cluster_4: 12.82, file_cluster_8: 13.222
- **Magnitude:** 982.4 | **LOC:** 1608 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); blast radius 61.567; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (98.4%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (21.4%)
- **Documentation Coverage:** 73.0769% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Anonymous_Block_[Truncated]` **(Many-Argument Workhorses)** (Impact: 358.4)
  * `_join` **(Many-Argument Workhorses)** (Impact: 121.5)
  * `_compose_joined_table` **(Many-Argument Workhorses)** (Impact: 103.6)
  * `DataFrameJoiner` **(Many-Argument Workhorses)** (Impact: 72.9)
  * `_propagate_join_metadata!` **(Many-Argument Workhorses)** (Impact: 52.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 24 instances
* *Amplified Cascading Flux:* 11 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 366
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 390`, State Mutation `state_mutation: 22`, Commented-Out Code `dead_code: 2`
* *Architecture:* Async & Concurrency `concurrency: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 61.567
  * `Betweenness (structural):` 0.00815 | `Closeness (structural):` 0.242637
  * `Imports (Out-Degree: 10):` None
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `src/abstractdataframe/selection.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.948)
- **Top Global Matches:** file_cluster_15: 7.948, file_cluster_4: 8.611, file_cluster_16: 9.273
- **Magnitude:** 901.88 | **LOC:** 1885 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 3.8; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (92.6%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (20.6%)
- **Documentation Coverage:** 88.4058% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `select_transform!` **(Many-Argument Workhorses)** (Impact: 152.9)
  * `_add_col_check_copy` **(Many-Argument Workhorses)** (Impact: 46.9)
  * `broadcast_pair` **(Defensive Guards)** (Impact: 43.3)
  * `_manipulate` **(Many-Argument Workhorses)** (Impact: 35.5)
  * `normalize_selection` **(Defensive Guards)** (Impact: 31.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 15 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 273
* *State Mutation (weighted view):* 47
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 190`, Structural Keywords (return/def/void/export) `structural_boundaries: 165`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 68`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 279`, State Mutation `state_mutation: 17`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Documentation Blocks `doc: 14`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.8
  * `Betweenness (structural):` 0.0019 | `Closeness (structural):` 0.060349
  * `Imports (Out-Degree: 9):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/dataframe/insertion.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.802)
- **Top Global Matches:** file_cluster_4: 8.802, file_cluster_6: 9.411, file_cluster_15: 14.792
- **Magnitude:** 814.42 | **LOC:** 1136 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); blast radius 29.155; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (96.2%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 70.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_row_inserter!` **(Many-Argument Workhorses)** (Impact: 235.9)
  * `_append_or_prepend!` **(Many-Argument Workhorses)** (Impact: 120.4)
  * `_row_inserter!` **(Many-Argument Workhorses)** (Impact: 62.1)
  * `_dfr_row_inserter!` **(Many-Argument Workhorses)** (Impact: 39.0)
  * `insert!` **(Defensive Guards)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 39 instances
* *Amplified Cascading Flux:* 60 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 205
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 113`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 244`, State Mutation `state_mutation: 80`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 81`, Documentation Blocks `doc: 11`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.155
  * `Betweenness (structural):` 0.007571 | `Closeness (structural):` 0.217822
  * `Imports (Out-Degree: 8):` None
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/groupeddataframe/splitapplycombine.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.41)
- **Top Global Matches:** file_cluster_4: 6.41, file_cluster_6: 9.248, file_cluster_12: 12.564
- **Magnitude:** 735.9 | **LOC:** 983 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 5.719; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.8%), Mutation Surface (formerly State Flux) (43.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_combine_prepare_norm` **(Many-Argument Workhorses)** (Impact: 88.2)
  * `_combine_process_pair_astable` **(Many-Argument Workhorses)** (Impact: 66.6)
    * *Intent:* # perform a transformation specified using the Pair notation with multiple output columns
  * `fillfirst!` **(Many-Argument Workhorses)** (Impact: 56.5)
    * *Intent:* # Find first value matching condition for each group # Optimized for situations where a matching val...
  * `_combine_process_pair_symbol` **(Many-Argument Workhorses)** (Impact: 45.8)
    * *Intent:* # perform a transformation specified using the Pair notation with a single output column
  * `_combine_prepare` **(Many-Argument Workhorses)** (Impact: 34.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 16 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 155`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 16`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Async & Concurrency `concurrency: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 105`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.719
  * `Betweenness (structural):` 0.007703 | `Closeness (structural):` 0.076818
  * `Imports (Out-Degree: 11):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/dataframe/dataframe.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.78)
- **Top Global Matches:** file_cluster_15: 6.78, file_cluster_12: 8.109, file_cluster_16: 8.78
- **Magnitude:** 703.1 | **LOC:** 1560 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); blast radius 62.768; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (81.6%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (44.9%)
- **Documentation Coverage:** 80.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DataFrame` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* # the inner constructor should not be used directly
  * `insert_single_column!` **(Defensive Guards)** (Impact: 19.1)
    * *Intent:* ############################################################################## ## ## setindex!() ## ...
  * `allcombinations` **(Defensive Guards)** (Impact: 15.7)
  * `disallowmissing!` **(Defensive Guards)** (Impact: 15.1)
  * `deleteat!` **(Defensive Guards)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 28 instances
* *Amplified Cascading Flux:* 16 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 118
* *State Mutation (weighted view):* 68
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 206`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 146`, State Mutation `state_mutation: 36`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Async & Concurrency `concurrency: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 30`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 62.768
  * `Betweenness (structural):` 0.004953 | `Closeness (structural):` 0.290429
  * `Imports (Out-Degree: 6):` None
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `src/groupeddataframe/groupeddataframe.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.2)
- **Top Global Matches:** file_cluster_15: 7.2, file_cluster_10: 8.656, file_cluster_12: 8.721
- **Magnitude:** 546.36 | **LOC:** 1257 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); blast radius 11.112; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (92.5%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (14.6%)
- **Documentation Coverage:** 87.5912% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `groupby` **(Defensive Guards)** (Impact: 27.9)
  * `to_index` **(Compute Cores)** (Impact: 23.9)
    * *Intent:* # Array of (possibly non-standard) indices
  * `getproperty` **(Defensive Guards)** (Impact: 15.2)
  * `DataFrame` **(Compute Cores)** (Impact: 13.1)
  * `haskey` **(Compute Cores)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 18 instances
* *Amplified Cascading Flux:* 2 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 162
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 143`, Calls & Signatures With Arguments `args: 114`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 180`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Async & Concurrency `concurrency: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 26`, Locks & Synchronization `sync_locks: 7`, Immutability (const/readonly/final) `immutability_locks: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.112
  * `Betweenness (structural):` 0.012635 | `Closeness (structural):` 0.117249
  * `Imports (Out-Degree: 9):` None
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `src/join/core.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.719)
- **Top Global Matches:** file_cluster_4: 9.719, file_cluster_12: 10.912, file_cluster_5: 11.21
- **Magnitude:** 499.88 | **LOC:** 853 | **CtrlFlow:** 24.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 9.896; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (77.5%), Guard Balance (formerly Safety Score) (56.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_semijoin_unsorted_int` **(Many-Argument Workhorses)** (Impact: 47.5)
  * `_semijoin_unsorted` **(Many-Argument Workhorses)** (Impact: 26.4)
    * *Intent:* # optimistically assume that shorter table does not have duplicates in on column # if this is not th...
  * `_innerjoin_postprocess_int` **(Many-Argument Workhorses)** (Impact: 26.1)
  * `_innerjoin_unsorted_int` **(Type Conversions)** (Impact: 24.9)
  * `find_inner_rows` **(Defensive Guards)** (Impact: 24.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 60
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 20`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.896
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.159736
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/abstractdataframe/show.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.405)
- **Top Global Matches:** file_cluster_6: 8.405, file_cluster_8: 10.968, file_cluster_4: 15.411
- **Magnitude:** 475.94 | **LOC:** 503 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 5.443; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (83.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (14.1%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Anonymous_Block_[Truncated]` **(Many-Argument Workhorses)** (Impact: 157.1)
  * `_show` **(Many-Argument Workhorses)** (Impact: 153.6)
    * *Intent:* # When PrettyTables v2 is more widely adopted in the ecosystem, we can remove this # function. In th...
  * `_show` **(Many-Argument Workhorses)** (Impact: 65.0)
  * `compacttype` **(Compute Cores)** (Impact: 35.5)
  * `truncatestring` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 39`, State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 8`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.443
  * `Betweenness (structural):` 0.000474 | `Closeness (structural):` 0.029703
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/abstractdataframe/io.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.654)
- **Top Global Matches:** file_cluster_4: 7.654, file_cluster_15: 7.809, file_cluster_16: 9.428
- **Magnitude:** 457.64 | **LOC:** 609 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 4.652; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (10.6%)
- **Documentation Coverage:** 91.3043% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_show` **(Many-Argument Workhorses)** (Impact: 65.4)
  * `_show` **(Many-Argument Workhorses)** (Impact: 59.7)
    * *Intent:* # PrettyTables v2 uses different keyword names from v3.
  * `_show` **(Many-Argument Workhorses)** (Impact: 57.4)
  * `printtable` **(Many-Argument Workhorses)** (Impact: 45.1)
  * `getmaxwidths` **(Many-Argument Workhorses)** (Impact: 43.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 73`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 23`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 47`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.652
  * `Betweenness (structural):` 0.001498 | `Closeness (structural):` 0.019802
  * `Imports (Out-Degree: 5):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/broadcasting.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.578)
- **Top Global Matches:** file_cluster_2: 6.578, file_cluster_10: 7.356, file_cluster_13: 7.412
- **Magnitude:** 456.76 | **LOC:** 1973 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 2.841; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.1%), Complexity Load (formerly Cognitive Load) (14.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `f_identity` **(State Mutators)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 421
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 241`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 345`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 803`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.841
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/insertion.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.344)
- **Top Global Matches:** file_cluster_10: 6.344, file_cluster_2: 6.926, file_cluster_13: 8.138
- **Magnitude:** 426.84 | **LOC:** 1482 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 2.841; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.0%), Complexity Load (formerly Cognitive Load) (18.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 386
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 334`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 598`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.841
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` DataFrames
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/other/index.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.738)
- **Top Global Matches:** file_cluster_12: 6.738, file_cluster_15: 8.976, file_cluster_5: 9.29
- **Magnitude:** 423.64 | **LOC:** 610 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); blast radius 45.974; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rename!` **(Compute Cores)** (Impact: 21.3)
  * `getindex` **(Defensive Guards)** (Impact: 20.4)
    * *Intent:* # catch all method handling cases when type of idx is not narrowest possible, Any in particular
  * `add_names` **(Many-Argument Workhorses)** (Impact: 17.7)
    * *Intent:* # Helpers # return Vector{Symbol} of names from add_ind that do not clash with `ind`. # if `makeuniq...
  * `_norm_eq` **(Many-Argument Workhorses)** (Impact: 15.4)
  * `normalized_match_test` **(Compute Cores)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 9 instances
* *Amplified Cascading Flux:* 23 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 11
* *State Mutation (weighted view):* 78
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 71`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 20`, State Mutation `state_mutation: 32`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.974
  * `Betweenness (structural):` 0.004247 | `Closeness (structural):` 0.201772
  * `Imports (Out-Degree: 8):` None
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/other/metadata.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.969)
- **Top Global Matches:** file_cluster_15: 5.969, file_cluster_16: 8.337, file_cluster_11: 8.712
- **Magnitude:** 377.58 | **LOC:** 827 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); blast radius 59.154; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (96.9%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (16.9%)
- **Documentation Coverage:** 66.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `colmetadata` **(Many-Argument Workhorses)** (Impact: 28.1)
  * `_merge_matching_table_note_metadata!` **(Compute Cores)** (Impact: 20.6)
    * *Intent:* # this is a function used to merge matching table-level metadata that has # :note style and store it...
  * `metadata` **(Compute Cores)** (Impact: 16.3)
  * `colmetadata!` **(Many-Argument Workhorses)** (Impact: 15.7)
  * `_copy_all_all_metadata!` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* # this is a function used to copy all table and column-level metadata # from Tables.jl table src to ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 23 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 148
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 70`, Structural Keywords (return/def/void/export) `structural_boundaries: 130`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 171`, State Mutation `state_mutation: 4`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 59.154
  * `Betweenness (structural):` 0.000658 | `Closeness (structural):` 0.239604
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/abstractdataframe/iteration.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.915)
- **Top Global Matches:** file_cluster_12: 7.915, file_cluster_15: 8.093, file_cluster_16: 9.085
- **Magnitude:** 361.3 | **LOC:** 893 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); blast radius 118.582; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (86.1%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (19.0%)
- **Documentation Coverage:** 77.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_vcat` **(Many-Argument Workhorses)** (Impact: 68.8)
  * `mapcols!` **(Many-Argument Workhorses)** (Impact: 38.6)
  * `reduce` **(Many-Argument Workhorses)** (Impact: 29.6)
  * `mapcols` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `show` **(Many-Argument Workhorses)** (Impact: 7.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 86
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 64`, Calls & Signatures With Arguments `args: 74`, Function Declarations `func_start: 74`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 92`, State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Documentation Blocks `doc: 23`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 118.582
  * `Betweenness (structural):` 0.015778 | `Closeness (structural):` 0.336286
  * `Imports (Out-Degree: 7):` None
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `src/groupeddataframe/utils.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.975)
- **Top Global Matches:** file_cluster_4: 9.975, file_cluster_5: 11.121, file_cluster_12: 11.205
- **Magnitude:** 348.74 | **LOC:** 508 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 21.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (34.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `row_group_slots!_[Truncated]` **(Many-Argument Workhorses)** (Impact: 158.2)
    * *Intent:* # Optimized method for arrays for which DataAPI.refpool is defined and returns an AbstractVector
  * `row_group_slots!` **(Many-Argument Workhorses)** (Impact: 41.6)
    * *Intent:* # Generic fallback method based on open addressing hash table
  * `refpool_and_array` **(Defensive Guards)** (Impact: 24.6)
  * `hashrows_col!` **(Many-Argument Workhorses)** (Impact: 13.5)
    * *Intent:* # should give the same hash as AbstractVector{T}
  * `compute_indices` **(Compute Cores)** (Impact: 10.3)
    * *Intent:* # Return a 3-tuple of a permutation that sorts rows into groups, # and the positions of the first an...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 78`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 24`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Async & Concurrency `concurrency: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.894
  * `Betweenness (structural):` 0.000967 | `Closeness (structural):` 0.19967
  * `Imports (Out-Degree: 6):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/abstractdataframe/sort.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.334)
- **Top Global Matches:** file_cluster_12: 7.334, file_cluster_15: 7.969, file_cluster_13: 9.021
- **Magnitude:** 344.38 | **LOC:** 824 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **1**; blast radius 30.621; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (88.6%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (22.1%)
- **Documentation Coverage:** 86.7925% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_perform_uniqueness_checks` **(Many-Argument Workhorses)** (Impact: 44.3)
    * *Intent:* # Internal function that aids in uniqueness checks # Converts column selectors to indices and checks...
  * `issorted` **(Defensive Guards)** (Impact: 23.8)
  * `ordering` **(Many-Argument Workhorses)** (Impact: 23.1)
    * *Intent:* ###### # Case 3b: cols, lt, by, rev, and order are all arrays ######
  * `ordering` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* ################ ## Case 3: General case: cols is an iterable of a combination of ColumnIndexes and ...
  * `ordering` **(Many-Argument Workhorses)** (Impact: 17.8)
    * *Intent:* ### # Get an Ordering for a single column ###
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 5 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 82
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 73`, Calls & Signatures With Arguments `args: 53`, Function Declarations `func_start: 53`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 83`, State Mutation `state_mutation: 9`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.621
  * `Betweenness (structural):` 0.000231 | `Closeness (structural):` 0.23376
  * `Imports (Out-Degree: 2):` SortingAlgorithms.DataStructures.FasterForward
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/abstractdataframe/reshape.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.675)
- **Top Global Matches:** file_cluster_15: 6.675, file_cluster_16: 8.438, file_cluster_2: 8.49
- **Magnitude:** 310.86 | **LOC:** 917 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 3.847; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (94.4%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (18.4%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_unstack` **(Many-Argument Workhorses)** (Impact: 54.0)
  * `permutedims` **(Many-Argument Workhorses)** (Impact: 38.8)
  * `unstack` **(Many-Argument Workhorses)** (Impact: 29.6)
  * `_stackview` **(Many-Argument Workhorses)** (Impact: 28.5)
  * `stack` **(I/O & Config Routines)** (Impact: 17.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 9 instances
* *Amplified Cascading Flux:* 6 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 145
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 154`, State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.847
  * `Betweenness (structural):` 0.001607 | `Closeness (structural):` 0.019802
  * `Imports (Out-Degree: 9):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/other/utils.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.915)
- **Top Global Matches:** file_cluster_6: 7.915, file_cluster_4: 8.524, file_cluster_12: 14.953
- **Magnitude:** 304.96 | **LOC:** 484 | **CtrlFlow:** 19.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); blast radius 49.057; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (19.7%)
- **Documentation Coverage:** 95.8333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_spawn_for_chunks_helper_[Truncated]` **(Many-Argument Workhorses)** (Impact: 145.8)
  * `_findall` **(Compute Cores)** (Impact: 61.5)
    * *Intent:* # findall returning a range when possible (all true indices are contiguous), and optimized for B::Bi...
  * `make_unique!` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `_findall` **(Defensive Guards)** (Impact: 14.2)
  * `AsTable` **(Defensive Guards)** (Impact: 7.7)
    * *Intent:* # the rules used here are simplified as not all column selectors # that pass through them are valid,...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 9 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 22
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 31`, State Mutation `state_mutation: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Async & Concurrency `concurrency: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 10`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.057
  * `Betweenness (structural):` 0.00138 | `Closeness (structural):` 0.242637
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/groupeddataframe/complextransforms.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.507)
- **Top Global Matches:** file_cluster_12: 7.507, file_cluster_15: 7.64, file_cluster_16: 8.991
- **Magnitude:** 302.76 | **LOC:** 423 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 3.283; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.0%), Mutation Surface (formerly State Flux) (30.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_combine_rows_with_first_task!` **(Many-Argument Workhorses)** (Impact: 48.0)
  * `_combine_rows_with_first!` **(Many-Argument Workhorses)** (Impact: 46.1)
  * `_combine_tables_with_first!` **(Many-Argument Workhorses)** (Impact: 45.9)
  * `_combine_with_first` **(Many-Argument Workhorses)** (Impact: 33.0)
  * `isthreadsafe` **(Compute Cores)** (Impact: 18.6)
    * *Intent:* # CategoricalArray is thread-safe only when input and output levels are equal # since then all value...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 8`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Locks & Synchronization `sync_locks: 3`, Immutability (const/readonly/final) `immutability_locks: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.283
  * `Betweenness (structural):` 0.000169 | `Closeness (structural):` 0.051808
  * `Imports (Out-Degree: 10):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/other/broadcasting.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.097)
- **Top Global Matches:** file_cluster_15: 7.097, file_cluster_4: 8.056, file_cluster_12: 8.397
- **Magnitude:** 279.58 | **LOC:** 389 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); blast radius 38.042; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (86.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copy` **(Compute Cores)** (Impact: 38.9)
  * `copyto!` **(Defensive Guards)** (Impact: 24.5)
  * `_broadcast_unalias_helper` **(Many-Argument Workhorses)** (Impact: 18.4)
  * `copyto!` **(Defensive Guards)** (Impact: 16.7)
  * `dotview` **(Defensive Guards)** (Impact: 14.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 13`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 38.042
  * `Betweenness (structural):` 0.006083 | `Closeness (structural):` 0.23376
  * `Imports (Out-Degree: 8):` None
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/groupeddataframe/show.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.992)
- **Top Global Matches:** file_cluster_8: 5.992, file_cluster_6: 12.739, file_cluster_4: 21.323
- **Magnitude:** 278.6 | **LOC:** 204 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.5%), Debt Markers (formerly Tech Debt) (13.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `show_[Truncated]` **(Many-Argument Workhorses)** (Impact: 155.2)
  * `show` **(Many-Argument Workhorses)** (Impact: 69.9)
  * `show` **(Compute Cores)** (Impact: 28.5)
  * `show` **(Parameter Forwarders)** (Impact: 6.3)
  * `show` **(Parameter Forwarders)** (Impact: 6.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 12`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.841
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/abstractdataframe/selectionfast.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.985)
- **Top Global Matches:** file_cluster_15: 7.985, file_cluster_4: 8.229, file_cluster_12: 9.297
- **Magnitude:** 268.56 | **LOC:** 454 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 3.2; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (87.3%), Mutation Surface (formerly State Flux) (84.2%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 84.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_sum_fast` **(Defensive Guards)** (Impact: 26.5)
  * `_mean_fast` **(Defensive Guards)** (Impact: 26.4)
  * `_mean_skipmissing_fast` **(Defensive Guards)** (Impact: 20.3)
  * `_sum_skipmissing_fast` **(Defensive Guards)** (Impact: 18.7)
  * `default_table_transformation` **(Defensive Guards)** (Impact: 15.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 3 instances
* *Amplified Cascading Flux:* 13 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 51
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 54`, State Mutation `state_mutation: 13`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.2
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.048498
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/groupeddataframe/fastaggregates.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.139)
- **Top Global Matches:** file_cluster_12: 7.139, file_cluster_5: 8.805, file_cluster_4: 9.669
- **Magnitude:** 256.18 | **LOC:** 293 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 3.646; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.9%), Guard Balance (formerly Safety Score) (47.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `groupreduce!` **(Many-Argument Workhorses)** (Impact: 59.5)
  * `groupreduce_init` **(Many-Argument Workhorses)** (Impact: 33.8)
    * *Intent:* # SkipMissing does not support length # Use a strategy similar to reducedim_init from Base to get th...
  * `groupreduce_init` **(Many-Argument Workhorses)** (Impact: 20.7)
  * `groupreduce!` **(I/O & Config Routines)** (Impact: 12.2)
  * `copyto_widen!` **(Generic / Templated Code)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 52`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3`, Commented-Out Code `dead_code: 1`
* *Architecture:* Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.646
  * `Betweenness (structural):` 0.000495 | `Closeness (structural):` 0.058624
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `test/subdataframe_mutation.jl` (JULIA | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.149)
- **Top Global Matches:** file_cluster_2: 5.149, file_cluster_10: 5.776, file_cluster_17: 6.739
- **Magnitude:** 248.5 | **LOC:** 1682 | **CtrlFlow:** 1.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 2.841; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (29.5%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 203
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 171`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 83`, Test Assertions `test: 709`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 2.841
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Test
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `test/show.jl` (JULIA) | Magnitude: 34.32 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1174), Variable Declarations (core_var_decl: 288), snake_case Names (design_snake_case: 278), Test Assertions (test: 140)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `src/groupeddataframe/complextransforms.jl` (JULIA) | Magnitude: 302.76 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 337), Variable Declarations (core_var_decl: 81), Structural Keywords (return/def/void/export) (structural_boundaries: 70), snake_case Names (design_snake_case: 69)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `test/dataframe.jl` (JULIA) | Magnitude: 223.96 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1986), Test Assertions (test: 1100), Variable Declarations (core_var_decl: 519), snake_case Names (design_snake_case: 516)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/abstractdataframe/abstractdataframe.jl` -> **Andreas Noack** (100.0% isolated ownership) | Magnitude: 1023.7
- `src/join/composer.jl` -> **Andreas Noack** (100.0% isolated ownership) | Magnitude: 982.4
- `src/abstractdataframe/selection.jl` -> **Andreas Noack** (100.0% isolated ownership) | Magnitude: 901.88
- `src/dataframe/insertion.jl` -> **Andreas Noack** (100.0% isolated ownership) | Magnitude: 814.42
- `src/groupeddataframe/splitapplycombine.jl` -> **Andreas Noack** (100.0% isolated ownership) | Magnitude: 735.9

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/dataframe/insertion.jl` -> **Severity: 0.753** (Bridge: 0.0076 * Flux: 99.5018%)
- `src/other/broadcasting.jl` -> **Severity: 0.526** (Bridge: 0.0061 * Flux: 86.4303%)
- `src/abstractdataframe/abstractdataframe.jl` -> **Severity: 0.423** (Bridge: 0.0187 * Flux: 22.5481%)
- `src/other/index.jl` -> **Severity: 0.412** (Bridge: 0.0042 * Flux: 96.9427%)
- `src/groupeddataframe/splitapplycombine.jl` -> **Severity: 0.332** (Bridge: 0.0077 * Flux: 43.0572%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/abstractdataframe/abstractdataframe.jl` -> **Severity: 30.758** (Embedded: 0.3249 * Error Risk: 94.6727%)
- `src/abstractdataframe/iteration.jl` -> **Severity: 28.954** (Embedded: 0.3363 * Error Risk: 86.0995%)
- `src/join/composer.jl` -> **Severity: 23.878** (Embedded: 0.2426 * Error Risk: 98.4109%)
- `src/dataframe/dataframe.jl` -> **Severity: 23.693** (Embedded: 0.2904 * Error Risk: 81.5778%)
- `src/other/metadata.jl` -> **Severity: 23.227** (Embedded: 0.2396 * Error Risk: 96.94%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/abstractdataframe/iteration.jl` -> **Severity: 9190.105** (Blast Radius: 118.582 * Doc Risk: 77.5%)
- `src/dataframe/dataframe.jl` -> **Severity: 5056.314** (Blast Radius: 62.768 * Doc Risk: 80.5556%)
- `src/abstractdataframe/abstractdataframe.jl` -> **Severity: 5038.763** (Blast Radius: 94.167 * Doc Risk: 53.5088%)
- `src/other/utils.jl` -> **Severity: 4701.294** (Blast Radius: 49.057 * Doc Risk: 95.8333%)
- `src/other/index.jl` -> **Severity: 4597.4** (Blast Radius: 45.974 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4889 call pairs -- scoped 21.0%, unique 15.2%, ambiguous 24.0%, external 39.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| julia | 4887 | 21.0% | 15.2% | 24.0% | 39.8% |
| shell | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 47 source files by call graph, 0 headers by include count, 55 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/abstractdataframe/iteration.jl` | 31 (+1 possible) | 81 | 101 |
| `src/abstractdataframe/abstractdataframe.jl` | 29 (+2 possible) | 79 | 65 |
| `src/dataframe/dataframe.jl` | 22 | 39 | 62 |
| `src/other/utils.jl` | 14 | 15 | 22 |
| `src/other/metadata.jl` | 13 | 73 | 117 |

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
