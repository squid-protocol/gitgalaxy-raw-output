# ARCHITECTURAL_BRIEF: functional
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/abitofhelp/functional.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 44 analyzed artifact(s), 5078 LOC.
- **Load-bearing artifact:** `test/common/test_framework.ads` -- 9 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `test/unit/unit_runner.adb` -- pulls in 11 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `test/unit/test_result.adb` at magnitude 218.34 (structural weight, not risk).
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
| Total Artifacts | 67 |
| Analyzed Artifacts (Scanned) | 44 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 23 |
| Total LOC | 5078 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 65.7% |
| Dominant Lang | ADA |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3022 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3938 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.2 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| ADA | 34 | 4628 | 77.3% |
| YAML | 4 | 122 | 9.1% |
| MARKDOWN | 4 | 0 | 9.1% |
| MAKEFILE | 1 | 316 | 2.3% |
| C | 1 | 12 | 2.3% |

## 4.1 SOURCE ENCODINGS
All 44 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 23%, Data / Markup / Trivial 20%, Large Core Modules (3) 14%, Parameter Forwarders Files 14%, Large Core Modules (2) 11%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 40 | 90.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 9.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 23*

**Composition by Extension & Reason:**
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 4x Excluded (ignored directory: docs)
- `.gpr`: 4x Excluded (Unsupported Extension: '.gpr')
- `.pdf`: 3x Excluded (Explicitly Denied Extension: '.pdf')
- `.typ`: 3x Excluded (ignored directory: docs)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.adc`: 1x Excluded (Unsupported Extension: '.adc')
- `.jar`: 1x Excluded (Explicitly Denied Extension: '.jar')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 13.9 | 4.1 | 3.9 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 54.8 | 17.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 20.7 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 9.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 57.7 | 5.2 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 91.7 | 3.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 90.9 | 4.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 65.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 157 | 13 | 7 | `test/spark/spark_instantiations.ads` |
| cleanup | 16 | 3 | 0 | `Makefile` |
| guards | 380 | 32 | 30 | `test/spark/spark_instantiations.adb` |
| danger | 41 | 8 | 3 | `Makefile` |
| concurrency | 1 | 1 | 0 | `Makefile` |
| connectivity | 25 | 16 | 1 | `Makefile` |
| io | 4 | 1 | 0 | `Makefile` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `Makefile` |
| time | 1 | 1 | 0 | `Makefile` |
| serialization | 0 | 0 | 0 | - |
| regex | 1 | 1 | 0 | `Makefile` |
| events | 1 | 1 | 0 | `Makefile` |
| tests | 166 | 9 | 10 | `test/unit/test_result.adb` |
| docs | 57 | 31 | 1 | `Makefile` |
| debt | 494 | 15 | 40 | `Makefile` |
| mutation | 538 | 32 | 42 | `test/unit/test_try.adb` |
| dead_code | 103 | 19 | 6 | `src/functional-result.adb` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 2 | 1 | 0 | `Makefile` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Makefile` (Hits: 4)
- `.clang-format` (Hits: 0)
- `.github/FUNDING.yml` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **test_framework.ads** (`test/common/test_framework.ads`) — 9 inbound connections
2. **functional-option.ads** (`src/functional-option.ads`) — 7 inbound connections
3. **functional-result.ads** (`src/functional-result.ads`) — 6 inbound connections
4. **functional-either.ads** (`src/functional-either.ads`) — 2 inbound connections
5. **CHANGELOG.md** (`CHANGELOG.md`) — 1 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **unit_runner.adb** (`test/unit/unit_runner.adb`) — 11 outbound dependencies
2. **README.md** (`README.md`) — 8 outbound dependencies
3. **test_try.adb** (`test/unit/test_try.adb`) — 8 outbound dependencies
4. **test_either.adb** (`test/unit/test_either.adb`) — 6 outbound dependencies
5. **test_option.adb** (`test/unit/test_option.adb`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `Test_Scoped` **(I/O & Config Routines)** (@ `test/unit/test_scoped.adb`) -> Impact: **26.7** | LOC: 373
- `Add_Ints` **(Compute Cores)** (@ `test/spark/spark_instantiations.ads`) -> Impact: **12.4** | LOC: 5
  * *Intent:* -- ======================================================================== -- RESULT: Zip_With Instantiation -- =====================================...
- `test-all` **(I/O & Config Routines)** (@ `Makefile`) -> Impact: **10.7** | LOC: 33
- `Test_Try_Map_To_Result` **(I/O & Config Routines)** (@ `test/unit/test_try_map_to_result.adb`) -> Impact: **10.5** | LOC: 297
- `Print_Category_Summary` **(Many-Argument Workhorses)** (@ `test/common/test_framework.adb`) -> Impact: **10.2** | LOC: 44
- `test-windows` **(I/O & Config Routines)** (@ `Makefile`) -> Impact: **9.4** | LOC: 28
- `Filter` **(Compute Cores)** (@ `src/functional-option.adb`) -> Impact: **9.2** | LOC: 14
  * *Intent:* -- Filter: keep value only if predicate holds
- `Ensure` **(Compute Cores)** (@ `src/functional-result.adb`) -> Impact: **9.2** | LOC: 14
  * *Intent:* -- Ensure: validate Ok value with predicate
- `Test_Ok_Or` **(I/O & Config Routines)** (@ `test/unit/test_option.adb`) -> Impact: **7.8** | LOC: 56
  * *Intent:* -- ========================================================================== -- Test: Ok_Or and Ok_Or_Else -- =======================================...
- `Find_Error_Kind` **(Compute Cores)** (@ `src/functional-try-map_to_result.adb`) -> Impact: **7.7** | LOC: 15
  * *Intent:* -- ======================================================================== -- Find_Error_Kind - Look up exception in mappings -- ====================...

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `test/unit` | 9 | 884.3 | 4.68% | 0.0% |
| `src` | 19 | 583.3 | 5.21% | 38.56% |
| `__monolith__` | 4 | 134.86 | 0.93% | 2.91% |
| `test/spark` | 2 | 113.54 | 2.12% | 0.0% |
| `test/common` | 2 | 42.06 | 5.22% | 0.0% |
| `test/config` | 2 | 31.48 | 0.0% | 0.0% |
| `.github/workflows` | 2 | 21.38 | 3.01% | 0.0% |
| `.github` | 1 | 10.52 | 0.0% | 0.0% |
| `src/version` | 1 | 3.62 | 0.0% | 81.76% |
| `config` | 1 | 1.54 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/functional-result.adb` -> **100.0%** Exposure
- `src/functional-try.ads` -> **100.0%** Exposure
- `src/functional-either.adb` -> **99.9995%** Exposure
- `src/functional-option.adb` -> **99.986%** Exposure
- `src/functional-try.adb` -> **99.8629%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/functional-scoped.adb` -> **91.6827%** Exposure
- `test/common/test_framework.adb` -> **35.9711%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/functional-result.adb` -> **27** Orphaned Functions | **0** Duplicates
- `test/unit/test_try.adb` -> **0** Orphaned Functions | **20** Duplicates
- `src/functional-option.adb` -> **19** Orphaned Functions | **0** Duplicates
- `src/functional-either.adb` -> **17** Orphaned Functions | **0** Duplicates
- `test/unit/test_either.adb` -> **0** Orphaned Functions | **13** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `78` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `test/unit/test_result.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.411)
- **Top Global Matches:** file_cluster_15: 7.411, file_cluster_11: 7.991, file_cluster_0: 8.375
- **Magnitude:** 218.34 | **LOC:** 957 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 19.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.9%), Connectivity (formerly Api Exposure) (11.5%), Complexity Load (formerly Cognitive Load) (6.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Handle_Error` **(Compute Cores)** (Impact: 7.3)
  * `Test_Tap` **(I/O & Config Routines)** (Impact: 7.0)
    * *Intent:* -- ========================================================================== -- Test: Tap (side eff...
  * `Test_Flatten` **(I/O & Config Routines)** (Impact: 6.8)
    * *Intent:* -- ========================================================================== -- Test: Flatten (Resu...
  * `Test_Zip_With` **(I/O & Config Routines)** (Impact: 6.5)
    * *Intent:* -- ========================================================================== -- Test: Zip_With (com...
  * `Assert` **(Compute Cores)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 211`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 64`
* *Risk/State:* State Mutation `state_mutation: 49`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 54`, Immutability (const/readonly/final) `immutability_locks: 61`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.899
  * `Betweenness (structural):` 0.000249 | `Closeness (structural):` 0.023256
  * `Imports (Out-Degree: 3):` Ada.Command_Line, Ada.Text_IO, Functional.Option, Functional.Result, Test_Framework
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/unit/test_either.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.925)
- **Top Global Matches:** file_cluster_15: 6.925, file_cluster_0: 8.067, file_cluster_11: 8.182
- **Magnitude:** 171.88 | **LOC:** 732 | **CtrlFlow:** 7.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 19.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.0%), Dead Code Surface (formerly Dead Code) (5.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `To_Upper` **(Compute Cores)** (Impact: 7.6)
  * `To_Upper` **(Compute Cores)** (Impact: 7.6)
  * `String_Length` **(Compute Cores)** (Impact: 7.5)
  * `Test_And_Then` **(I/O & Config Routines)** (Impact: 6.2)
    * *Intent:* -- ========================================================================== -- Test: And_Then (Rig...
  * `Assert` **(Compute Cores)** (Impact: 5.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 39`
* *Risk/State:* State Mutation `state_mutation: 27`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 13`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Test Assertions `test: 29`, Immutability (const/readonly/final) `immutability_locks: 43`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.899
  * `Betweenness (structural):` 0.000803 | `Closeness (structural):` 0.023256
  * `Imports (Out-Degree: 4):` Ada.Command_Line, Ada.Text_IO, Functional.Either, Functional.Option, Functional.Result, Test_Framework
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/functional-result.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.625)
- **Top Global Matches:** file_cluster_15: 4.625, file_cluster_11: 7.39, file_cluster_16: 7.467
- **Magnitude:** 163.32 | **LOC:** 307 | **CtrlFlow:** 30.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Ensure` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* -- Ensure: validate Ok value with predicate
  * `Unwrap_Or` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* -- Unwrap with default
  * `Map_Or` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* -- Map_Or: transform Ok value or return default
  * `Fallback` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* -- Fallback: eager alternative on error
  * `With_Context` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* -- With_Context: enrich error with context
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/unit/test_option.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.82)
- **Top Global Matches:** file_cluster_15: 7.82, file_cluster_11: 8.126, file_cluster_0: 8.615
- **Magnitude:** 146.82 | **LOC:** 653 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 19.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.6%), Connectivity (formerly Api Exposure) (12.2%), Complexity Load (formerly Cognitive Load) (7.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Test_Ok_Or` **(I/O & Config Routines)** (Impact: 7.8)
    * *Intent:* -- ========================================================================== -- Test: Ok_Or and Ok_...
  * `Assert` **(Compute Cores)** (Impact: 5.7)
  * `To_None_If_Negative` **(Compute Cores)** (Impact: 4.6)
  * `Test_Xor_Operator` **(I/O & Config Routines)** (Impact: 4.3)
    * *Intent:* -- ========================================================================== -- Test: "xor" operato...
  * `Test_Zip_With` **(I/O & Config Routines)** (Impact: 4.2)
    * *Intent:* -- ========================================================================== -- Test: Zip_With -- =...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 43`
* *Risk/State:* State Mutation `state_mutation: 34`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 51`, Immutability (const/readonly/final) `immutability_locks: 44`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.899
  * `Betweenness (structural):` 0.000803 | `Closeness (structural):` 0.023256
  * `Imports (Out-Degree: 4):` Ada.Command_Line, Ada.Text_IO, Functional.Option, Functional.Result, Test_Framework
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/functional-option.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.462)
- **Top Global Matches:** file_cluster_15: 4.462, file_cluster_11: 6.507, file_cluster_16: 7.485
- **Magnitude:** 120.34 | **LOC:** 232 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 22.41; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (12.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Filter` **(Compute Cores)** (Impact: 9.2)
    * *Intent:* -- Filter: keep value only if predicate holds
  * `Unwrap_Or` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* -- Unwrap with default
  * `Map_Or` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* -- Map_Or: transform Some value or return default
  * `"xor"` **(Compute Cores)** (Impact: 7.4)
    * *Intent:* -- "xor": returns the value if exactly one has a value
  * `Flatten` **(Compute Cores)** (Impact: 6.5)
    * *Intent:* -- Flatten: Option[Option[T]] -> Option[T]
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 136`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 24`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.41
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.031008
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/unit/test_try.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.4)
- **Top Global Matches:** file_cluster_15: 7.4, file_cluster_11: 7.522, file_cluster_0: 8.413
- **Magnitude:** 112.64 | **LOC:** 629 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 19.899; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.2%), Complexity Load (formerly Cognitive Load) (3.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Test_Try` **(I/O & Config Routines)** (Impact: 6.0)
  * `Assert` **(Compute Cores)** (Impact: 5.7)
  * `Test_Try_To_Result_Exception` **(I/O & Config Routines)** (Impact: 2.8)
    * *Intent:* -- ========================================================================== -- Test: Try_To_Result...
  * `Test_Try_Exception` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* -- ========================================================================== -- Test: Try with fail...
  * `Test_Try_Parse_Int` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* -- ========================================================================== -- Test: Try with Inte...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 46`
* *Risk/State:* State Mutation `state_mutation: 6`, Duplicated Logic `duplicate_logic: 20`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 30`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 19.899
  * `Betweenness (structural):` 0.001357 | `Closeness (structural):` 0.023256
  * `Imports (Out-Degree: 5):` Ada.Command_Line, Ada.Exceptions, Ada.Text_IO, Functional.Option, Functional.Result, Functional.Try, Functional.Try.To_Result, Test_Framework
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Makefile` (MAKEFILE | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.502)
- **Top Global Matches:** file_cluster_12: 7.502, file_cluster_7: 8.319, file_cluster_5: 10.335
- **Magnitude:** 103.72 | **LOC:** 475 | **CtrlFlow:** 14.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (11.7%)
- **Documentation Coverage:** 30.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test-all` **(I/O & Config Routines)** (Impact: 10.7)
  * `test-windows` **(I/O & Config Routines)** (Impact: 9.4)
  * `clean-coverage` **(I/O & Config Routines)** (Impact: 7.5)
  * `test-unit` **(I/O & Config Routines)** (Impact: 5.7)
  * `spark-check` **(I/O & Config Routines)** (Impact: 5.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Function Declarations `func_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 22`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/functional-either.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.765)
- **Top Global Matches:** file_cluster_15: 4.765, file_cluster_11: 7.349, file_cluster_2: 7.504
- **Magnitude:** 93.4 | **LOC:** 172 | **CtrlFlow:** 32.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (13.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Map_Left` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* -- Map_Left: transform Left value
  * `Map_Right` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* -- Map_Right: transform Right value
  * `Bimap` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* -- Bimap: transform both Left and Right values simultaneously
  * `Map` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* -- Map: transform Right value (Right-biased convenience)
  * `Swap` **(Compute Cores)** (Impact: 6.2)
    * *Intent:* -- Swap: exchange Left and Right values
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 22`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/spark/spark_instantiations.ads` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.033)
- **Top Global Matches:** file_cluster_0: 8.033, file_cluster_15: 10.38, file_cluster_11: 10.929
- **Magnitude:** 92.38 | **LOC:** 468 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 18.182; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Dead Code Surface (formerly Dead Code) (5.7%), Complexity Load (formerly Cognitive Load) (4.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Add_Ints` **(Compute Cores)** (Impact: 12.4)
    * *Intent:* -- ======================================================================== -- RESULT: Zip_With Inst...
  * `Double` **(Compute Cores)** (Impact: 4.3)
    * *Intent:* -- Integer transformations (overflow-safe: no arithmetic that can overflow)
  * `Increment` **(Compute Cores)** (Impact: 4.3)
  * `Negate` **(Compute Cores)** (Impact: 4.3)
  * `Square` **(Compute Cores)** (Impact: 4.3)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 161`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 34`
* *Risk/State:* Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 18.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Functional.Either, Functional.Option, Functional.Result
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/unit/test_try_map_to_result_with_param.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.483)
- **Top Global Matches:** file_cluster_15: 6.483, file_cluster_0: 8.125, file_cluster_11: 8.173
- **Magnitude:** 67.22 | **LOC:** 315 | **CtrlFlow:** 4.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 19.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.6%), Connectivity (formerly Api Exposure) (13.7%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Test_Try_Map_To_Result_With_Param` **(I/O & Config Routines)** (Impact: 6.0)
  * `Assert` **(Compute Cores)** (Impact: 5.7)
  * `Validate_Positive` **(Parameter Forwarders)** (Impact: 3.2)
  * `Check_Range` **(Parameter Forwarders)** (Impact: 3.2)
  * `Divide_By` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 14`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.899
  * `Betweenness (structural):` 0.000554 | `Closeness (structural):` 0.023256
  * `Imports (Out-Degree: 2):` Ada.Command_Line, Ada.IO_Exceptions, Ada.Text_IO, Functional.Try.Map_To_Result_With_Param, Test_Framework
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/unit/test_try_map_to_result.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.994)
- **Top Global Matches:** file_cluster_15: 6.994, file_cluster_11: 7.025, file_cluster_0: 8.407
- **Magnitude:** 64.18 | **LOC:** 316 | **CtrlFlow:** 3.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 19.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.4%), Connectivity (formerly Api Exposure) (13.7%), Complexity Load (formerly Cognitive Load) (3.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Test_Try_Map_To_Result` **(I/O & Config Routines)** (Impact: 10.5)
  * `Assert` **(Compute Cores)** (Impact: 5.7)
  * `Test_Run_Mapped_Exception` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* -- ========================================================================== -- Test: Run with mapp...
  * `Test_Run_Unmapped_Exception` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* -- ========================================================================== -- Test: Run with mapp...
  * `Test_Run_Second_Mapping_Matches` **(I/O & Config Routines)** (Impact: 2.4)
    * *Intent:* -- ========================================================================== -- Test: Multiple mapp...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 91`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 23`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 10`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.899
  * `Betweenness (structural):` 0.000554 | `Closeness (structural):` 0.023256
  * `Imports (Out-Degree: 2):` Ada.Command_Line, Ada.IO_Exceptions, Ada.Text_IO, Functional.Try.Map_To_Result, Test_Framework
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/unit/test_scoped.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.389)
- **Top Global Matches:** file_cluster_15: 5.389, file_cluster_2: 7.628, file_cluster_16: 7.838
- **Magnitude:** 60.0 | **LOC:** 393 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 19.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%), Connectivity (formerly Api Exposure) (13.2%), Complexity Load (formerly Cognitive Load) (4.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Test_Scoped` **(I/O & Config Routines)** (Impact: 26.7)
  * `Assert` **(Compute Cores)** (Impact: 5.7)
  * `Raising_Release` **(Parameter Forwarders)** (Impact: 1.7)
  * `Always_True` **(Parameter Forwarders)** (Impact: 1.7)
  * `Raising_Condition` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 82`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.899
  * `Betweenness (structural):` 0.000554 | `Closeness (structural):` 0.023256
  * `Imports (Out-Degree: 2):` Ada.Command_Line, Ada.Text_IO, Functional.Scoped, Test_Framework
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/unit/test_try_option.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.162)
- **Top Global Matches:** file_cluster_11: 7.162, file_cluster_0: 7.925, file_cluster_15: 8.028
- **Magnitude:** 33.66 | **LOC:** 164 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 19.899; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (15.5%), Complexity Load (formerly Cognitive Load) (4.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Test_Try_Option` **(I/O & Config Routines)** (Impact: 6.0)
  * `Assert` **(Compute Cores)** (Impact: 5.7)
  * `Test_Try_Parse_Success` **(I/O & Config Routines)** (Impact: 2.1)
    * *Intent:* -- ========================================================================== -- Test: Try with succ...
  * `Test_Try_Exception` **(I/O & Config Routines)** (Impact: 2.0)
    * *Intent:* -- ========================================================================== -- Test: Try with fail...
  * `Test_Try_Parse_Int` **(I/O & Config Routines)** (Impact: 2.0)
    * *Intent:* -- ========================================================================== -- Test: Try with Inte...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 3`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.899
  * `Betweenness (structural):` 0.000664 | `Closeness (structural):` 0.023256
  * `Imports (Out-Degree: 3):` Ada.Command_Line, Ada.Text_IO, Functional.Option, Functional.Try.To_Option, Test_Framework
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `test/common/test_framework.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.969)
- **Top Global Matches:** file_cluster_11: 5.969, file_cluster_15: 6.488, file_cluster_2: 8.001
- **Magnitude:** 25.84 | **LOC:** 92 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 18.182; role: Isolated/Orphan
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (57.7%), Guard Balance (formerly Safety Score) (52.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (36.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Print_Category_Summary` **(Many-Argument Workhorses)** (Impact: 10.2)
  * `Register_Results` **(Parameter Forwarders)** (Impact: 2.0)
  * `Reset` **(Interface Declarations)** (Impact: 1.2)
  * `Grand_Total_Tests` **(Interface Declarations)** (Impact: 1.1)
  * `Grand_Total_Passed` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Ada.Text_IO
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/spark/spark_instantiations.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.675)
- **Top Global Matches:** file_cluster_11: 6.675, file_cluster_2: 8.211, file_cluster_17: 8.306
- **Magnitude:** 21.16 | **LOC:** 226 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Test_Result_Operations` **(I/O & Config Routines)** (Impact: 4.0)
    * *Intent:* -- ======================================================================== -- Comprehensive Test: R...
  * `Test_Option_Operations` **(I/O & Config Routines)** (Impact: 3.8)
    * *Intent:* -- ======================================================================== -- Comprehensive Test: O...
  * `Test_Either_Operations` **(I/O & Config Routines)** (Impact: 3.4)
    * *Intent:* -- ======================================================================== -- Comprehensive Test: E...
  * `Test_Option_Some` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* -- ======================================================================== -- Basic Test Functions ...
  * `Test_Option_None` **(Interface Declarations)** (Impact: 1.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 47`, Function Declarations `func_start: 9`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* None
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 72`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/functional-result.ads` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 4.967)
- **Top Global Matches:** file_cluster_0: 4.967, file_cluster_13: 7.722, file_cluster_2: 8.668
- **Magnitude:** 17.78 | **LOC:** 292 | **CtrlFlow:** 8.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); blast radius 49.976; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (6.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 142`, Calls & Signatures With Arguments `args: 67`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.976
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.142442
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/functional-scoped.ads` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.547)
- **Top Global Matches:** file_cluster_0: 6.547, file_cluster_2: 8.114, file_cluster_13: 8.366
- **Magnitude:** 17.46 | **LOC:** 87 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 26.639; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Dead Code Surface (formerly Dead Code) (36.8%), Connectivity (formerly Api Exposure) (2.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Manual Memory Allocation (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 5`
* *Risk/State:* Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.639
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.031008
  * `Imports (Out-Degree: 0):` Ada.Finalization
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/functional-try.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.988)
- **Top Global Matches:** file_cluster_11: 5.988, file_cluster_15: 6.943, file_cluster_2: 7.241
- **Magnitude:** 17.4 | **LOC:** 105 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Try_To_Result_With_Param` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* -- ======================================================================== -- Try_To_Result_With_Pa...
  * `Try_To_Option_With_Param` **(Defensive Guards)** (Impact: 3.3)
    * *Intent:* -- ======================================================================== -- Try_To_Option_With_Pa...
  * `Try_To_Any_Result_With_Param` **(Defensive Guards)** (Impact: 3.2)
    * *Intent:* -- ======================================================================== -- Try_To_Any_Result_Wit...
  * `Try_To_Result` **(Defensive Guards)** (Impact: 2.4)
    * *Intent:* -- ======================================================================== -- Try_To_Result - Gener...
  * `Try_To_Functional_Option` **(Defensive Guards)** (Impact: 2.4)
    * *Intent:* -- ======================================================================== -- Try_To_Functional_Opt...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 6`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/functional-option.ads` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.007)
- **Top Global Matches:** file_cluster_0: 5.007, file_cluster_13: 7.372, file_cluster_2: 8.373
- **Magnitude:** 17.12 | **LOC:** 236 | **CtrlFlow:** 10.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); blast radius 55.614; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (6.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 44`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 55.614
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.165375
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/functional-either.ads` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.086)
- **Top Global Matches:** file_cluster_0: 5.086, file_cluster_13: 7.487, file_cluster_2: 8.608
- **Magnitude:** 16.92 | **LOC:** 193 | **CtrlFlow:** 5.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 27.562; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (5.2%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 90`, Calls & Signatures With Arguments `args: 42`
* *Risk/State:* None
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.562
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.052326
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/functional-scoped.adb` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.817)
- **Top Global Matches:** file_cluster_15: 6.817, file_cluster_2: 6.858, file_cluster_11: 7.533
- **Magnitude:** 16.74 | **LOC:** 72 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (12.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Finalize` **(Defensive Guards)** (Impact: 6.8)
  * `Finalize` **(Defensive Guards)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/config/functional_tests_config.ads` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 5.809)
- **Top Global Matches:** file_cluster_17: 5.809, file_cluster_2: 6.089, file_cluster_15: 7.3
- **Magnitude:** 16.24 | **LOC:** 21 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 18.182
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `test/common/test_framework.ads` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.767)
- **Top Global Matches:** file_cluster_2: 3.767, file_cluster_17: 4.592, file_cluster_13: 5.292
- **Magnitude:** 16.22 | **LOC:** 36 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); blast radius 68.386; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (25.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 68.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.209302
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `src/functional-try-map_to_result_with_param.ads` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.505)
- **Top Global Matches:** file_cluster_0: 6.505, file_cluster_17: 7.1, file_cluster_2: 7.134
- **Magnitude:** 15.44 | **LOC:** 110 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 26.639; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Dead Code Surface (formerly Dead Code) (90.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 4`
* *Risk/State:* Commented-Out Code `dead_code: 6`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.639
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.031008
  * `Imports (Out-Degree: 0):` Ada.Exceptions
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/functional-try-map_to_result.ads` (ADA | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.706)
- **Top Global Matches:** file_cluster_0: 5.706, file_cluster_2: 6.384, file_cluster_17: 6.418
- **Magnitude:** 15.42 | **LOC:** 107 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 26.639; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Dead Code Surface (formerly Dead Code) (14.6%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 2`
* *Risk/State:* Commented-Out Code `dead_code: 1`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 26.639
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.031008
  * `Imports (Out-Degree: 0):` Ada.Exceptions
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `test/unit/test_try_map_to_result.adb` (ADA) | Magnitude: 64.18 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 225), Structural Keywords (return/def/void/export) (structural_boundaries: 91), Variable Declarations (core_var_decl: 31), Function Declarations (func_start: 23)
- `src/functional-scoped.adb` (ADA) | Magnitude: 16.74 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Defensive Checks (assert/try/guards) (safety: 6), Branches & Conditionals (branch: 4)
- `test/unit/test_try.adb` (ADA) | Magnitude: 112.64 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 459), Structural Keywords (return/def/void/export) (structural_boundaries: 204), Variable Declarations (core_var_decl: 71), Function Declarations (func_start: 46)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `test/unit/test_result.adb` -> **Michael Gardner** (100.0% isolated ownership) | Magnitude: 218.34
- `test/unit/test_either.adb` -> **Michael Gardner** (100.0% isolated ownership) | Magnitude: 171.88
- `src/functional-result.adb` -> **Michael Gardner** (100.0% isolated ownership) | Magnitude: 163.32
- `test/unit/test_option.adb` -> **Michael Gardner** (100.0% isolated ownership) | Magnitude: 146.82
- `src/functional-option.adb` -> **Michael Gardner** (100.0% isolated ownership) | Magnitude: 120.34

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `test/unit/test_try_option.adb` -> **Severity: 1.187** (Embedded: 0.0233 * Error Risk: 51.0525%)
- `test/unit/test_either.adb` -> **Severity: 1.18** (Embedded: 0.0233 * Error Risk: 50.7235%)
- `test/unit/test_try.adb` -> **Severity: 1.179** (Embedded: 0.0233 * Error Risk: 50.691%)
- `test/unit/test_result.adb` -> **Severity: 1.161** (Embedded: 0.0233 * Error Risk: 49.9133%)
- `test/unit/test_try_map_to_result.adb` -> **Severity: 1.148** (Embedded: 0.0233 * Error Risk: 49.3701%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/functional-option.adb` -> **Severity: 2241.0** (Blast Radius: 22.41 * Doc Risk: 100.0%)
- `src/functional-try-to_result.ads` -> **Severity: 2156.5** (Blast Radius: 21.565 * Doc Risk: 100.0%)
- `src/functional-try.ads` -> **Severity: 2156.5** (Blast Radius: 21.565 * Doc Risk: 100.0%)
- `test/unit/test_either.adb` -> **Severity: 1989.9** (Blast Radius: 19.899 * Doc Risk: 100.0%)
- `test/unit/test_option.adb` -> **Severity: 1989.9** (Blast Radius: 19.899 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1086 call pairs -- scoped 25.2%, unique 1.9%, ambiguous 4.8%, external 68.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| ada | 1086 | 25.2% | 1.9% | 4.8% | 68.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 27 source files by call graph, 1 headers by include count, 16 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/functional-option.adb` | 1 | 11 | 1 |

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
