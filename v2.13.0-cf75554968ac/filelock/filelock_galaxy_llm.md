# ARCHITECTURAL_BRIEF: filelock
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 25 analyzed artifact(s), 3853 LOC.
- **Load-bearing artifact:** `filelock-3.25.2/src/filelock/__init__.py` -- 11 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `filelock-3.25.2/src/filelock/asyncio.py` -- pulls in 20 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `filelock-3.25.2/tests/test_filelock.py` at magnitude 701.56 (structural weight, not risk).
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
| Total Artifacts | 31 |
| Analyzed Artifacts (Scanned) | 25 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 3853 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 80.6% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2342 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3925 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 16.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.7055 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 24 | 3853 | 96.0% |
| MARKDOWN | 1 | 0 | 4.0% |

## 4.1 SOURCE ENCODINGS
All 25 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 44%, Encapsulated Accessors Files 16%, Declarative / Non-Code 12%, Large Core Modules (3) 12%, Parameter Forwarders Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 24 | 96.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 4.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.toml`: 2x Excluded (Unsupported Extension: '.toml')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 74.1 | 35.5 | 43.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 74.0 | 49.7 | 47.6 | 68.5 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 8.8 | 0.4 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.3 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 3.5 | 61.2 | 19.9 | 12.3 | 3.5 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 37.5 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 41.6 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 21.0 | 1.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 72.7 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 145 | 14 | 15 | `filelock-3.25.2/tests/test_filelock.py` |
| cleanup | 275 | 17 | 39 | `filelock-3.25.2/tests/test_filelock.py` |
| guards | 591 | 23 | 68 | `filelock-3.25.2/tests/test_filelock.py` |
| danger | 126 | 17 | 20 | `filelock-3.25.2/tests/test_filelock.py` |
| concurrency | 546 | 17 | 94 | `filelock-3.25.2/tests/test_async_read_write.py` |
| connectivity | 360 | 24 | 27 | `filelock-3.25.2/tests/test_filelock.py` |
| io | 40 | 9 | 5 | `filelock-3.25.2/tests/test_soft_stale.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 1 | 0 | `filelock-3.25.2/tests/test_read_write.py` |
| time | 12 | 5 | 3 | `filelock-3.25.2/tests/test_read_write.py` |
| serialization | 2 | 1 | 0 | `filelock-3.25.2/tests/test_error.py` |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 590 | 12 | 68 | `filelock-3.25.2/tests/test_filelock.py` |
| docs | 101 | 12 | 17 | `filelock-3.25.2/src/filelock/_api.py` |
| debt | 1 | 1 | 0 | `filelock-3.25.2/src/filelock/_api.py` |
| mutation | 1681 | 24 | 165 | `filelock-3.25.2/tests/test_filelock.py` |
| dead_code | 233 | 13 | 24 | `filelock-3.25.2/tests/test_filelock.py` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.1429**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.8592**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `filelock-3.25.2/tests/test_soft_stale.py` (Hits: 18)
- `filelock-3.25.2/tests/test_filelock.py` (Hits: 7)
- `filelock-3.25.2/src/filelock/_soft.py` (Hits: 5)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`filelock-3.25.2/src/filelock/__init__.py`) — 11 inbound connections
2. **_api.py** (`filelock-3.25.2/src/filelock/_api.py`) — 11 inbound connections
3. **_read_write.py** (`filelock-3.25.2/src/filelock/_read_write.py`) — 7 inbound connections
4. **_soft.py** (`filelock-3.25.2/src/filelock/_soft.py`) — 6 inbound connections
5. **_error.py** (`filelock-3.25.2/src/filelock/_error.py`) — 5 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **asyncio.py** (`filelock-3.25.2/src/filelock/asyncio.py`) — 20 outbound dependencies
2. **_api.py** (`filelock-3.25.2/src/filelock/_api.py`) — 19 outbound dependencies
3. **test_filelock.py** (`filelock-3.25.2/tests/test_filelock.py`) — 19 outbound dependencies
4. **_read_write.py** (`filelock-3.25.2/src/filelock/_read_write.py`) — 14 outbound dependencies
5. **__init__.py** (`filelock-3.25.2/src/filelock/__init__.py`) — 13 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `acquire` **(Many-Argument Workhorses)** (@ `filelock-3.25.2/src/filelock/_api.py`) -> Impact: **50.3** | LOC: 106
- `__call__` **(Many-Argument Workhorses)** (@ `filelock-3.25.2/src/filelock/_api.py`) -> Impact: **36.4** | LOC: 64
- `acquire` **(Many-Argument Workhorses)** (@ `filelock-3.25.2/src/filelock/asyncio.py`) -> Impact: **23.6** | LOC: 80
- `open_permission_then_unlink` **(Compute Cores)** (@ `filelock-3.25.2/tests/test_filelock.py`) -> Impact: **18.3** | LOC: 9
- `_acquire` **(Defensive Guards)** (@ `filelock-3.25.2/src/filelock/_unix.py`) -> Impact: **18.0** | LOC: 48
- `_acquire` **(Stateful Encapsulated Methods)** (@ `filelock-3.25.2/src/filelock/_read_write.py`) -> Impact: **17.3** | LOC: 32
- `test_threaded_lock_different_lock_obj` **(Defensive Guards)** (@ `filelock-3.25.2/tests/test_filelock.py`) -> Impact: **17.1** | LOC: 31
- `__call__` **(Many-Argument Workhorses)** (@ `filelock-3.25.2/src/filelock/_read_write.py`) -> Impact: **16.0** | LOC: 26
- `test_write_non_starvation` **(Defensive Guards)** (@ `filelock-3.25.2/tests/test_read_write.py`) -> Impact: **15.4** | LOC: 54
  * *Intent:* """Test that write locks can eventually be acquired even with continuous read locks. Creates a chain of reader processes where the writer starts after...
- `acquire_lock` **(Many-Argument Workhorses)** (@ `filelock-3.25.2/tests/test_read_write.py`) -> Impact: **15.1** | LOC: 20

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `filelock-3.25.2/tests` | 13 | 2715.84 | 26.51% | 0.0% |
| `filelock-3.25.2/src/filelock` | 11 | 1327.22 | 46.11% | 0.8% |
| `filelock-3.25.2` | 1 | 1.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `filelock-3.25.2/src/filelock/_api.py` -> **8.818%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `filelock-3.25.2/src/filelock/_read_write.py` -> **100.0%** Exposure
- `filelock-3.25.2/src/filelock/_soft.py` -> **100.0%** Exposure
- `filelock-3.25.2/src/filelock/_unix.py` -> **100.0%** Exposure
- `filelock-3.25.2/src/filelock/_windows.py` -> **99.9999%** Exposure
- `filelock-3.25.2/src/filelock/__init__.py` -> **99.9998%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `filelock-3.25.2/tests/test_filelock.py` -> **56** Orphaned Functions | **0** Duplicates
- `filelock-3.25.2/tests/test_read_write_unit.py` -> **46** Orphaned Functions | **0** Duplicates
- `filelock-3.25.2/tests/test_async_read_write.py` -> **24** Orphaned Functions | **0** Duplicates
- `filelock-3.25.2/tests/test_async_filelock.py` -> **17** Orphaned Functions | **0** Duplicates
- `filelock-3.25.2/tests/test_read_write.py` -> **17** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `208` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `filelock-3.25.2/tests/test_filelock.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.487)
- **Top Global Matches:** file_cluster_5: 8.487, file_cluster_12: 8.57, file_cluster_0: 10.246
- **Magnitude:** 701.56 | **LOC:** 1148 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.3%), Guard Balance (formerly Safety Score) (37.9%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 98.7578% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `open_permission_then_unlink` **(Compute Cores)** (Impact: 18.3)
  * `test_threaded_lock_different_lock_obj` **(Defensive Guards)** (Impact: 17.1)
  * `test_sticky_bit_fallback_handles_concurrent_unlink` **(Defensive Guards)** (Impact: 15.0)
  * `test_threaded_shared_lock_obj` **(Defensive Guards)** (Impact: 13.3)
  * `open_enoent_then_succeed` **(Compute Cores)** (Impact: 11.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 34 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 242
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 416`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 82`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 174`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 56`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 83`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 169`, Documentation Blocks `doc: 1`, Test Assertions `test: 170`, Locks & Synchronization `sync_locks: 70`, Resource Cleanup (close/free/dispose) `cleanup: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, collections.abc, concurrent.futures, contextlib, errno, filelock, inspect, logging...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/tests/test_async_read_write.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.445)
- **Top Global Matches:** file_cluster_13: 8.445, file_cluster_15: 10.072, file_cluster_10: 10.245
- **Magnitude:** 587.38 | **LOC:** 271 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (50.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (25.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_clear_singleton_cache` **(Encapsulated Accessors)** (Impact: 3.4)
  * `test_acquire_release_read` **(Defensive Guards)** (Impact: 1.9)
  * `test_reentrant_read` **(Defensive Guards)** (Impact: 1.9)
  * `test_reentrant_write` **(Defensive Guards)** (Impact: 1.9)
  * `test_non_blocking_read` **(Annotated & Test Methods)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 77 instances
* *Amplified Cascading Flux:* 3 instances
* *Api Near Db Sink:* 1 instances
* *Async & Concurrency (weighted view):* 475
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`
* *Risk/State:* State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* Public / Exported Surface `api: 24`, Async & Concurrency `concurrency: 90`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Test Assertions `test: 58`, Locks & Synchronization `sync_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, collections.abc, concurrent.futures, filelock, filelock._read_write, pathlib, pytest, sqlite3...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/tests/test_read_write_unit.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.572)
- **Top Global Matches:** file_cluster_15: 8.572, file_cluster_13: 8.638, file_cluster_0: 8.641
- **Magnitude:** 399.86 | **LOC:** 575 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (91.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.1%), Guard Balance (formerly Safety Score) (42.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_sequential_mode_switch` **(Annotated & Test Methods)** (Impact: 6.4)
  * `test_double_check_wrong_mode_raises` **(Generic / Templated Code)** (Impact: 6.1)
  * `test_operational_error_handling` **(Generic / Templated Code)** (Impact: 5.6)
  * `test_busy_timeout_recomputed_after_journal_mode` **(Annotated & Test Methods)** (Impact: 4.5)
  * `test_reentrant_lock` **(Defensive Guards)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 29 instances
* *Api Near Db Sink:* 1 instances
* *Async & Concurrency (weighted view):* 53
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`
* *Risk/State:* State Mutation `state_mutation: 105`, Unreferenced Definitions `unreferenced_by_name: 46`
* *Architecture:* Public / Exported Surface `api: 53`, Async & Concurrency `concurrency: 13`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 67`, Test Assertions `test: 102`, Locks & Synchronization `sync_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, collections.abc, filelock, filelock._read_write, pathlib, pytest, pytest_mock, sqlite3...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/tests/test_async_filelock.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.981)
- **Top Global Matches:** file_cluster_12: 9.981, file_cluster_5: 10.404, file_cluster_0: 10.409
- **Magnitude:** 380.56 | **LOC:** 322 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (26.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_simple` **(Defensive Guards)** (Impact: 8.6)
  * `test_acquire` **(Defensive Guards)** (Impact: 8.6)
  * `test_attempting_to_release` **(Defensive Guards)** (Impact: 6.6)
  * `test_non_blocking` **(Defensive Guards)** (Impact: 5.2)
    * *Intent:* # raises Timeout error when the lock cannot be acquired lock_path = tmp_path / "a" lock_1, lock_2 = ...
  * `test_wait_message_logged` **(Type Conversions)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 36 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 249
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 38`, Commented-Out Code `dead_code: 6`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 17`, Async & Concurrency `concurrency: 69`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Test Assertions `test: 68`, Locks & Synchronization `sync_locks: 30`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, filelock, logging, pathlib, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/src/filelock/_api.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.186)
- **Top Global Matches:** file_cluster_5: 7.186, file_cluster_12: 8.412, file_cluster_7: 8.959
- **Magnitude:** 317.1 | **LOC:** 579 | **CtrlFlow:** 13.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **19**; blast radius 151.721; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.3%), Connectivity (formerly Api Exposure) (50.0%)
- **Documentation Coverage:** 24.5614% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `acquire` **(Many-Argument Workhorses)** (Impact: 50.3)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `_check_give_up` **(Stateful Encapsulated Methods)** (Impact: 14.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 8.7)
  * `release` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* """ Release the file lock. The lock is only completely released when the lock counter reaches 0. The...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 32 instances
* *State Mutation (weighted view):* 110
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 34`, Structural Keywords (return/def/void/export) `structural_boundaries: 97`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 46`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 30`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 151.721
  * `Betweenness (structural):` 0.020531 | `Closeness (structural):` 0.557099
  * `Imports (Out-Degree: 2):` ._error, ._read_write, __future__, abc, collections.abc, contextlib, dataclasses, inspect...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/src/filelock/_read_write.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.682)
- **Top Global Matches:** file_cluster_16: 7.682, file_cluster_15: 8.284, file_cluster_12: 8.539
- **Magnitude:** 301.42 | **LOC:** 365 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **14**; blast radius 140.134; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (99.7%), Guard Balance (formerly Safety Score) (74.0%), Complexity Load (formerly Cognitive Load) (54.2%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_acquire` **(Stateful Encapsulated Methods)** (Impact: 17.3)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 16.0)
  * `timeout_for_sqlite` **(Compute Cores)** (Impact: 14.8)
  * `release` **(Stateful Encapsulated Methods)** (Impact: 13.5)
    * *Intent:* """ Release one level of the current lock. When the lock level reaches zero the underlying SQLite tr...
  * `_configure_and_begin` **(Stateful Encapsulated Methods)** (Impact: 11.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 125
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 49`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 9`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 140.134
  * `Betweenness (structural):` 0.012681 | `Closeness (structural):` 0.485215
  * `Imports (Out-Degree: 2):` ._api, ._error, __future__, atexit, collections.abc, contextlib, logging, os...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/tests/test_read_write.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.397)
- **Top Global Matches:** file_cluster_13: 8.397, file_cluster_15: 9.076, file_cluster_12: 9.399
- **Magnitude:** 253.0 | **LOC:** 562 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.2%), Concurrency Surface (formerly Concurrency) (19.9%), Complexity Load (formerly Cognitive Load) (19.5%)
- **Documentation Coverage:** 37.037% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_write_non_starvation` **(Defensive Guards)** (Impact: 15.4)
    * *Intent:* """Test that write locks can eventually be acquired even with continuous read locks. Creates a chain...
  * `acquire_lock` **(Many-Argument Workhorses)** (Impact: 15.1)
  * `chain_reader` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `acquire_write_lock_and_crash` **(Type Conversions)** (Impact: 3.8)
  * `acquire_read_lock_and_crash` **(Type Conversions)** (Impact: 3.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 113
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 83`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 27`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 68`, Documentation Blocks `doc: 17`, Test Assertions `test: 38`, Resource Cleanup (close/free/dispose) `cleanup: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, collections.abc, contextlib, filelock, filelock._read_write, multiprocessing, multiprocessing.sharedctypes, multiprocessing.synchronize...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/src/filelock/asyncio.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.141)
- **Top Global Matches:** file_cluster_5: 7.141, file_cluster_7: 8.277, file_cluster_12: 8.54
- **Magnitude:** 227.1 | **LOC:** 377 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **20**; blast radius 39.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.2%)
- **Documentation Coverage:** 42.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `acquire` **(Many-Argument Workhorses)** (Impact: 23.6)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 12.4)
  * `__init__` **(Many-Argument Workhorses)** (Impact: 10.2)
  * `_run_internal_method` **(Stateful Encapsulated Methods)** (Impact: 9.1)
  * `release` **(Compute Cores)** (Impact: 7.8)
    * *Intent:* """ Release the file lock. The lock is only completely released when the lock counter reaches 0. The...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 65
* *State Mutation (weighted view):* 51
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 79`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 23`
* *Architecture:* Public / Exported Surface `api: 18`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 19`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 39.52
  * `Betweenness (structural):` 0.010568 | `Closeness (structural):` 0.320076
  * `Imports (Out-Degree: 5):` ._api, ._error, ._soft, ._unix, ._windows, __future__, asyncio, collections.abc...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/src/filelock/_async_read_write.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.334)
- **Top Global Matches:** file_cluster_12: 8.334, file_cluster_0: 8.43, file_cluster_13: 8.895
- **Magnitude:** 134.72 | **LOC:** 204 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 27.0; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 24.1379% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `read_lock` **(Defensive Guards)** (Impact: 7.0)
    * *Intent:* """ Async context manager that acquires and releases a shared read lock. Falls back to instance defa...
  * `write_lock` **(Defensive Guards)** (Impact: 7.0)
    * *Intent:* """ Async context manager that acquires and releases an exclusive write lock. Falls back to instance...
  * `_run` **(Encapsulated Accessors)** (Impact: 4.6)
  * `__init__` **(Encapsulated Accessors)** (Impact: 3.5)
  * `acquire_read` **(Parameter Forwarders)** (Impact: 2.9)
    * *Intent:* """ Acquire a shared read lock. See :meth:`ReadWriteLock.acquire_read` for full semantics. :param ti...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 4 instances
* *Async & Concurrency (weighted view):* 53
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 16`, Async & Concurrency `concurrency: 23`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 14`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 27.0
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.272727
  * `Imports (Out-Degree: 1):` ._read_write, __future__, asyncio, collections.abc, concurrent, contextlib, functools, os...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/tests/test_lock_expiry.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.391)
- **Top Global Matches:** file_cluster_13: 8.391, file_cluster_0: 8.847, file_cluster_15: 9.092
- **Magnitude:** 111.68 | **LOC:** 145 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (50.0%), Guard Balance (formerly Safety Score) (42.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_lock_mtime_updated_on_acquire` **(Annotated & Test Methods)** (Impact: 3.8)
  * `test_expired_lock_race_rename_fails` **(Parameter Forwarders)** (Impact: 2.2)
  * `test_expired_lock_becomes_acquirable` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_expired_lock_is_broken` **(Annotated & Test Methods)** (Impact: 2.1)
  * `test_lock_file_missing_during_expiry_check` **(Annotated & Test Methods)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 36
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`
* *Risk/State:* State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Test Assertions `test: 29`, Locks & Synchronization `sync_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` __future__, filelock, os, pathlib, pytest, pytest_mock, time, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/src/filelock/_soft.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.209)
- **Top Global Matches:** file_cluster_12: 7.209, file_cluster_7: 8.043, file_cluster_5: 9.058
- **Magnitude:** 100.0 | **LOC:** 128 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 48.381; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.0%), Complexity Load (formerly Cognitive Load) (65.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_acquire` **(Stateful Encapsulated Methods)** (Impact: 12.5)
  * `_is_process_alive` **(Stateful Encapsulated Methods)** (Impact: 8.0)
  * `_windows_unlink_with_retry` **(Stateful Encapsulated Methods)** (Impact: 7.8)
  * `_try_break_stale_lock` **(Stateful Encapsulated Methods)** (Impact: 6.4)
  * `_release` **(Stateful Encapsulated Methods)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 19`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 4`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 48.381
  * `Betweenness (structural):` 0.01087 | `Closeness (structural):` 0.371212
  * `Imports (Out-Degree: 2):` ._api, ._util, __future__, contextlib, ctypes, errno, os, pathlib...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/src/filelock/_unix.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.967)
- **Top Global Matches:** file_cluster_12: 7.967, file_cluster_7: 8.061, file_cluster_5: 9.258
- **Magnitude:** 73.68 | **LOC:** 117 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **13**; blast radius 33.719; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (91.7%), Complexity Load (formerly Cognitive Load) (74.1%), Guard Balance (formerly Safety Score) (64.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_acquire` **(Defensive Guards)** (Impact: 18.0)
  * `_fallback_to_soft_lock` **(Encapsulated Accessors)** (Impact: 3.2)
  * `_release` **(Encapsulated Accessors)** (Impact: 1.8)
  * `_acquire` **(Encapsulated Accessors)** (Impact: 1.5)
  * `_release` **(Encapsulated Accessors)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 11 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 37
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 15`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 33.719
  * `Betweenness (structural):` 0.009058 | `Closeness (structural):` 0.306159
  * `Imports (Out-Degree: 4):` ._api, ._soft, ._util, .asyncio, __future__, contextlib, errno, fcntl...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/tests/test_self_deadlock.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.971)
- **Top Global Matches:** file_cluster_0: 8.971, file_cluster_13: 9.249, file_cluster_12: 9.978
- **Magnitude:** 71.52 | **LOC:** 140 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (44.1%), Complexity Load (formerly Cognitive Load) (21.5%), Connectivity (formerly Api Exposure) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_different_threads_no_false_positive` **(Defensive Guards)** (Impact: 2.8)
  * `test_force_release_cleans_registry` **(Defensive Guards)** (Impact: 2.3)
  * `test_symlink_same_canonical_path` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_cleanup_on_release` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_same_thread_different_instances_raises` **(Annotated & Test Methods)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 34
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 11`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Test Assertions `test: 26`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, filelock, pathlib, pytest, sys, threading, typing
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/tests/test_default_mode.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 8.871)
- **Top Global Matches:** file_cluster_13: 8.871, file_cluster_0: 8.974, file_cluster_15: 10.664
- **Magnitude:** 70.68 | **LOC:** 140 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (34.9%), Complexity Load (formerly Cognitive Load) (16.6%), Connectivity (formerly Api Exposure) (10.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_default_mode_respects_umask` **(Defensive Guards)** (Impact: 2.5)
  * `test_default_mode_skips_fchmod` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_explicit_mode_calls_fchmod` **(Defensive Guards)** (Impact: 2.2)
  * `test_explicit_mode_overrides_umask` **(Defensive Guards)** (Impact: 2.2)
  * `test_default_mode_property_returns_0o644` **(Annotated & Test Methods)** (Impact: 1.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 28`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 29`, Locks & Synchronization `sync_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, filelock, filelock._api, os, pathlib, pytest, stat, sys...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/tests/test_soft_stale.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.189)
- **Top Global Matches:** file_cluster_13: 7.189, file_cluster_2: 9.3, file_cluster_15: 9.329
- **Magnitude:** 64.08 | **LOC:** 143 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.6%), Complexity Load (formerly Cognitive Load) (17.5%), Connectivity (formerly Api Exposure) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_stale_lock_rename_race` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_stale_lock_broken_when_process_dead` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_stale_lock_not_broken_when_eperm` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_stale_lock_unexpected_kill_error_suppressed` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_stale_detection_errors_suppressed` **(Annotated & Test Methods)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 44`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 11`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 29`, Locks & Synchronization `sync_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, errno, filelock, os, pathlib, pytest, pytest_mock, socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/src/filelock/_windows.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.39)
- **Top Global Matches:** file_cluster_12: 7.39, file_cluster_7: 8.17, file_cluster_5: 9.094
- **Magnitude:** 53.88 | **LOC:** 112 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 29.435; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (36.2%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_acquire` **(Stateful Encapsulated Methods)** (Impact: 9.9)
  * `_is_reparse_point` **(Stateful Encapsulated Methods)** (Impact: 6.8)
    * *Intent:* """ Check if a path is a reparse point (symlink, junction, etc.) on Windows. :param path: Path to ch...
  * `_release` **(Encapsulated Accessors)** (Impact: 1.8)
  * `_acquire` **(Encapsulated Accessors)** (Impact: 1.5)
  * `_release` **(Encapsulated Accessors)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 29.435
  * `Betweenness (structural):` 0.005435 | `Closeness (structural):` 0.314103
  * `Imports (Out-Degree: 2):` ._api, ._util, __future__, contextlib, ctypes, errno, msvcrt, os...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/tests/test_unix_fallback.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.274)
- **Top Global Matches:** file_cluster_13: 7.274, file_cluster_16: 8.786, file_cluster_11: 9.566
- **Magnitude:** 49.86 | **LOC:** 114 | **CtrlFlow:** 2.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (39.5%), Complexity Load (formerly Cognitive Load) (23.9%), Connectivity (formerly Api Exposure) (6.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_release_suppresses_eio_on_close` **(Stateful Encapsulated Methods)** (Impact: 4.2)
  * `_close_eio` **(Encapsulated Accessors)** (Impact: 3.0)
  * `test_fallback_subsequent_acquire_skips_flock` **(Annotated & Test Methods)** (Impact: 2.3)
  * `test_fallback_release_unlinks_file` **(Annotated & Test Methods)** (Impact: 2.2)
  * `test_fallback_reentrant_locking` **(Annotated & Test Methods)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 15`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 7`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 23`, Locks & Synchronization `sync_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` __future__, errno, filelock, os, pathlib, pytest, pytest_mock, socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/src/filelock/__init__.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 7.343)
- **Top Global Matches:** file_cluster_5: 7.343, file_cluster_7: 8.308, file_cluster_12: 9.424
- **Magnitude:** 47.24 | **LOC:** 83 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **13**; blast radius 80.445; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (97.1%), Complexity Load (formerly Cognitive Load) (69.9%), Guard Balance (formerly Safety Score) (68.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 7 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 80.445
  * `Betweenness (structural):` 0.139191 | `Closeness (structural):` 0.458333
  * `Imports (Out-Degree: 9):` ._api, ._async_read_write, ._error, ._read_write, ._soft, ._unix, ._windows, .asyncio...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/src/filelock/version.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 5.02)
- **Top Global Matches:** file_cluster_0: 5.02, file_cluster_2: 5.716, file_cluster_17: 6.941
- **Magnitude:** 35.52 | **LOC:** 35 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 22.717; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.2%), Complexity Load (formerly Cognitive Load) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.717
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.26087
  * `Imports (Out-Degree: 0):` typing
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/src/filelock/_util.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.819)
- **Top Global Matches:** file_cluster_7: 8.819, file_cluster_12: 9.418, file_cluster_5: 10.841
- **Magnitude:** 19.2 | **LOC:** 54 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 55.358; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (44.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `raise_on_not_writable_file` **(Defensive Guards)** (Impact: 9.9)
    * *Intent:* """ Raise an exception if attempting to open the file for writing would fail. This is done so files ...
  * `ensure_directory_exists` **(Parameter Forwarders)** (Impact: 1.8)
    * *Intent:* """ Ensure the directory containing the file exists (create it if necessary). :param filename: file....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 55.358
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.296296
  * `Imports (Out-Degree: 0):` __future__, errno, os, pathlib, stat, sys
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/src/filelock/_error.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.673)
- **Top Global Matches:** file_cluster_5: 8.673, file_cluster_7: 9.343, file_cluster_14: 9.705
- **Magnitude:** 17.36 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 159.9; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (61.2%), Guard Balance (formerly Safety Score) (60.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (31.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Encapsulated Accessors)** (Impact: 1.9)
  * `lock_file` **(Annotated & Test Methods)** (Impact: 1.6)
    * *Intent:* """:returns: The path of the file lock."""
  * `__reduce__` **(Generic / Templated Code)** (Impact: 1.5)
  * `__str__` **(Parameter Forwarders)** (Impact: 1.5)
  * `__repr__` **(Parameter Forwarders)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 159.9
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.47619
  * `Imports (Out-Degree: 0):` __future__, typing
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `filelock-3.25.2/tests/test_error.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.014)
- **Top Global Matches:** file_cluster_7: 9.014, file_cluster_12: 10.83, file_cluster_14: 11.248
- **Magnitude:** 14.08 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.0%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_timeout_pickle` **(Type Conversions)** (Impact: 1.4)
  * `test_timeout_str` **(Type Conversions)** (Impact: 1.1)
  * `test_timeout_repr` **(Defensive Guards)** (Impact: 1.1)
  * `test_timeout_lock_file` **(Defensive Guards)** (Impact: 1.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 5`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` __future__, filelock, pickle
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/tests/conftest.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.861)
- **Top Global Matches:** file_cluster_7: 6.861, file_cluster_12: 7.867, file_cluster_5: 9.467
- **Magnitude:** 8.82 | **LOC:** 21 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 15.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.6%), Complexity Load (formerly Cognitive Load) (4.6%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pytest_sessionfinish` **(Defensive Guards)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` __future__, filelock._read_write, gc, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/tests/test_virtualenv.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.244)
- **Top Global Matches:** file_cluster_13: 6.244, file_cluster_2: 8.19, file_cluster_11: 8.434
- **Magnitude:** 2.76 | **LOC:** 19 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 15.119; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%), Complexity Load (formerly Cognitive Load) (2.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_virtualenv` **(Annotated & Test Methods)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` __future__, pathlib, pytest, sys, typing, virtualenv
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `filelock-3.25.2/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 10 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 15.119
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `filelock-3.25.2/src/filelock/_unix.py` (PYTHON) | Magnitude: 73.68 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 15), Branches & Conditionals (branch: 13)
- `filelock-3.25.2/src/filelock/_async_read_write.py` (PYTHON) | Magnitude: 134.72 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 80), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Async & Concurrency (concurrency: 23), Variable Declarations (core_var_decl: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `filelock-3.25.2/tests/test_default_mode.py` (PYTHON) | Magnitude: 70.68 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 30)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `filelock-3.25.2/tests/test_read_write_unit.py` (PYTHON) | Magnitude: 399.86 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 369), Structural Keywords (return/def/void/export) (structural_boundaries: 176), Variable Declarations (core_var_decl: 123), snake_case Names (design_snake_case: 122)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `filelock-3.25.2/tests/test_filelock.py` (PYTHON) | Magnitude: 701.56 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 684), Structural Keywords (return/def/void/export) (structural_boundaries: 416), Variable Declarations (core_var_decl: 212), snake_case Names (design_snake_case: 208)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `filelock-3.25.2/src/filelock/__init__.py` -> **Severity: 13.919** (Bridge: 0.1392 * Flux: 99.9998%)
- `filelock-3.25.2/src/filelock/_api.py` -> **Severity: 2.053** (Bridge: 0.0205 * Flux: 99.9994%)
- `filelock-3.25.2/src/filelock/_read_write.py` -> **Severity: 1.268** (Bridge: 0.0127 * Flux: 100.0%)
- `filelock-3.25.2/src/filelock/_soft.py` -> **Severity: 1.087** (Bridge: 0.0109 * Flux: 100.0%)
- `filelock-3.25.2/src/filelock/asyncio.py` -> **Severity: 1.056** (Bridge: 0.0106 * Flux: 99.9334%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `filelock-3.25.2/src/filelock/_api.py` -> **Severity: 40.285** (Embedded: 0.5571 * Error Risk: 72.3122%)
- `filelock-3.25.2/src/filelock/_read_write.py` -> **Severity: 35.906** (Embedded: 0.4852 * Error Risk: 74.0009%)
- `filelock-3.25.2/src/filelock/__init__.py` -> **Severity: 31.384** (Embedded: 0.4583 * Error Risk: 68.4733%)
- `filelock-3.25.2/src/filelock/_error.py` -> **Severity: 28.571** (Embedded: 0.4762 * Error Risk: 60.0%)
- `filelock-3.25.2/src/filelock/_soft.py` -> **Severity: 25.98** (Embedded: 0.3712 * Error Risk: 69.9867%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `filelock-3.25.2/src/filelock/_error.py` -> **Severity: 12792.0** (Blast Radius: 159.9 * Doc Risk: 80.0%)
- `filelock-3.25.2/src/filelock/_read_write.py` -> **Severity: 8007.663** (Blast Radius: 140.134 * Doc Risk: 57.1429%)
- `filelock-3.25.2/src/filelock/_soft.py` -> **Severity: 4838.1** (Blast Radius: 48.381 * Doc Risk: 100.0%)
- `filelock-3.25.2/src/filelock/_api.py` -> **Severity: 3726.48** (Blast Radius: 151.721 * Doc Risk: 24.5614%)
- `filelock-3.25.2/src/filelock/_unix.py` -> **Severity: 3371.9** (Blast Radius: 33.719 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1296 call pairs -- scoped 27.6%, unique 0.0%, ambiguous 10.6%, external 61.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 1296 | 27.6% | 0.0% | 10.6% | 61.8% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 22 source files by call graph, 0 headers by include count, 3 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `filelock-3.25.2/src/filelock/_api.py` | 6 (+8 possible) | 9 | 1 |
| `filelock-3.25.2/src/filelock/_read_write.py` | 5 | 64 | 24 |
| `filelock-3.25.2/src/filelock/_error.py` | 4 | 8 | 1 |
| `filelock-3.25.2/src/filelock/_util.py` | 3 | 3 | 0 |
| `filelock-3.25.2/src/filelock/_async_read_write.py` | 1 (+1 possible) | 23 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 11 | 11 | 0 |
| pytest_mock | 5 | 5 | 0 |
| typing_extensions | 2 | 2 | 0 |
| virtualenv | 1 | 1 | 0 |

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
