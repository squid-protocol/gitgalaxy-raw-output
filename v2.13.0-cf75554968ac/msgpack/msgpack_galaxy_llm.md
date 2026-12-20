# ARCHITECTURAL_BRIEF: msgpack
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
- **Scope:** 38 analyzed artifact(s), 4026 LOC.
- **Load-bearing artifact:** `msgpack-1.1.2/msgpack/__init__.py` -- 17 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `msgpack-1.1.2/msgpack/fallback.py` -- pulls in 8 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `msgpack-1.1.2/msgpack/fallback.py` at magnitude 1024.76 (structural weight, not risk).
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
| Total Artifacts | 43 |
| Analyzed Artifacts (Scanned) | 38 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 4026 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 88.4% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2237 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0987 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.3889 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 6 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 25 | 2595 | 65.8% |
| CPP | 7 | 1431 | 18.4% |
| PLAINTEXT | 5 | 0 | 13.2% |
| MARKDOWN | 1 | 0 | 2.6% |

## 4.1 SOURCE ENCODINGS
All 38 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 21%, Data / Markup / Trivial 18%, Large Core Modules (3) 16%, Interface Declarations Files 13%, Parameter Forwarders Files 13%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 32 | 84.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 6 | 15.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 2x Unsupported Format (.undeterminable)
- `.c`: 1x Excluded (Machine-Generated Source Code Signature: 25514 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 83.1 | 27.6 | 27.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 76.7 | 46.0 | 48.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.2 | 9.1 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 20.5 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 73.9 | 15.3 | 9.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 37.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 20.2 | 1.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 78.9 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 186 | 21 | 10 | `msgpack-1.1.2/msgpack/sysdep.h` |
| cleanup | 54 | 13 | 4 | `msgpack-1.1.2/test/test_limits.py` |
| guards | 380 | 29 | 31 | `msgpack-1.1.2/msgpack/fallback.py` |
| danger | 124 | 16 | 4 | `msgpack-1.1.2/msgpack/fallback.py` |
| concurrency | 2 | 2 | 0 | `msgpack-1.1.2/msgpack/fallback.py` |
| connectivity | 234 | 26 | 14 | `msgpack-1.1.2/msgpack/fallback.py` |
| io | 66 | 7 | 1 | `msgpack-1.1.2/msgpack/fallback.py` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 15 | 3 | 0 | `msgpack-1.1.2/test/test_timestamp.py` |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 129 | 16 | 9 | `msgpack-1.1.2/test/test_limits.py` |
| docs | 44 | 7 | 4 | `msgpack-1.1.2/msgpack/ext.py` |
| debt | 12 | 6 | 1 | `msgpack-1.1.2/msgpack/fallback.py` |
| mutation | 1380 | 32 | 73 | `msgpack-1.1.2/msgpack/fallback.py` |
| dead_code | 176 | 21 | 13 | `msgpack-1.1.2/msgpack/unpack.h` |
| credential | 0 | 0 | 0 | - |
| threat | 51 | 6 | 4 | `msgpack-1.1.2/test/test_format.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.7685**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `msgpack-1.1.2/msgpack/fallback.py` (Hits: 52)
- `msgpack-1.1.2/test/test_pack.py` (Hits: 6)
- `msgpack-1.1.2/test/test_sequnpack.py` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **__init__.py** (`msgpack-1.1.2/msgpack/__init__.py`) — 17 inbound connections
2. **fallback.py** (`msgpack-1.1.2/msgpack/fallback.py`) — 17 inbound connections
3. **ext.py** (`msgpack-1.1.2/msgpack/ext.py`) — 10 inbound connections
4. **_packer.pyx** (`msgpack-1.1.2/msgpack/_packer.pyx`) — 6 inbound connections
5. **_unpacker.pyx** (`msgpack-1.1.2/msgpack/_unpacker.pyx`) — 6 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **fallback.py** (`msgpack-1.1.2/msgpack/fallback.py`) — 8 outbound dependencies
2. **pack.h** (`msgpack-1.1.2/msgpack/pack.h`) — 7 outbound dependencies
3. **__init__.py** (`msgpack-1.1.2/msgpack/__init__.py`) — 5 outbound dependencies
4. **test_pack.py** (`msgpack-1.1.2/test/test_pack.py`) — 5 outbound dependencies
5. **sysdep.h** (`msgpack-1.1.2/msgpack/sysdep.h`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `unpack_execute` **(Many-Argument Workhorses)** (@ `msgpack-1.1.2/msgpack/unpack_template.h`) -> Impact: **216.3** | LOC: 309
- `_pack` **(Many-Argument Workhorses)** (@ `msgpack-1.1.2/msgpack/fallback.py`) -> Impact: **128.6** | LOC: 123
- `_pack_inner` **(Many-Argument Workhorses)** (@ `msgpack-1.1.2/msgpack/_packer.pyx`) -> Impact: **108.1** | LOC: 105
  * *Intent:* # returns -2 when default should(o) be called
- `__init__` **(Stateful Encapsulated Methods)** (@ `msgpack-1.1.2/msgpack/fallback.py`) -> Impact: **104.8** | LOC: 91
- `_unpack` **(Many-Argument Workhorses)** (@ `msgpack-1.1.2/msgpack/fallback.py`) -> Impact: **62.5** | LOC: 73
- `__init__` **(Many-Argument Workhorses)** (@ `msgpack-1.1.2/msgpack/_unpacker.pyx`) -> Impact: **59.6** | LOC: 59
- `init_ctx` **(Many-Argument Workhorses)** (@ `msgpack-1.1.2/msgpack/_unpacker.pyx`) -> Impact: **58.8** | LOC: 55
- `unpack_container_header` **(Many-Argument Workhorses)** (@ `msgpack-1.1.2/msgpack/unpack_container_header.h`) -> Impact: **58.4** | LOC: 50
- `unpack_callback_ext` **(Many-Argument Workhorses)** (@ `msgpack-1.1.2/msgpack/unpack.h`) -> Impact: **55.9** | LOC: 90
- `unpackb` **(Many-Argument Workhorses)** (@ `msgpack-1.1.2/msgpack/_unpacker.pyx`) -> Impact: **51.4** | LOC: 68

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Stateful Encapsulated Methods**: n/a

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `msgpack-1.1.2/msgpack` | 14 | 3011.16 | 39.9% | 20.83% |
| `msgpack-1.1.2/test` | 17 | 847.44 | 16.77% | 0.0% |
| `msgpack-1.1.2` | 4 | 43.38 | 9.79% | 0.0% |
| `msgpack-1.1.2/msgpack.egg-info` | 3 | 3.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `msgpack-1.1.2/msgpack/_packer.pyx` -> **99.2031%** Exposure
- `msgpack-1.1.2/msgpack/unpack.h` -> **97.6135%** Exposure
- `msgpack-1.1.2/msgpack/_unpacker.pyx` -> **67.3884%** Exposure
- `msgpack-1.1.2/msgpack/unpack_template.h` -> **16.8487%** Exposure
- `msgpack-1.1.2/msgpack/fallback.py` -> **10.6355%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `msgpack-1.1.2/msgpack/_packer.pyx` -> **100.0%** Exposure
- `msgpack-1.1.2/msgpack/_unpacker.pyx` -> **100.0%** Exposure
- `msgpack-1.1.2/msgpack/ext.py` -> **100.0%** Exposure
- `msgpack-1.1.2/msgpack/fallback.py` -> **100.0%** Exposure
- `msgpack-1.1.2/setup.py` -> **99.9999%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `msgpack-1.1.2/msgpack/unpack.h` -> **20** Orphaned Functions | **0** Duplicates
- `msgpack-1.1.2/test/test_pack.py` -> **15** Orphaned Functions | **0** Duplicates
- `msgpack-1.1.2/test/test_case.py` -> **13** Orphaned Functions | **0** Duplicates
- `msgpack-1.1.2/test/test_memoryview.py` -> **13** Orphaned Functions | **0** Duplicates
- `msgpack-1.1.2/msgpack/_packer.pyx` -> **12** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `76` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `msgpack-1.1.2/msgpack/fallback.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.216)
- **Top Global Matches:** file_cluster_4: 6.216, file_cluster_6: 9.537, file_cluster_16: 12.126
- **Magnitude:** 1024.76 | **LOC:** 930 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **8**; blast radius 96.921; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%)
- **Documentation Coverage:** 84.7458% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_pack` **(Many-Argument Workhorses)** (Impact: 128.6)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 104.8)
  * `_unpack` **(Many-Argument Workhorses)** (Impact: 62.5)
  * `_read_header` **(Compute Cores)** (Impact: 50.0)
  * `pack_ext_type` **(Defensive Guards)** (Impact: 27.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 141 instances
* *State Mutation (weighted view):* 457
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 181`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 39`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 175`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 52`, Public / Exported Surface `api: 23`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 24`, Documentation Blocks `doc: 8`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 96.921
  * `Betweenness (structural):` 0.007945 | `Closeness (structural):` 0.460882
  * `Imports (Out-Degree: 2):` .exceptions, .ext, __pypy__, __pypy__.builders, datetime, io, struct, sys
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `msgpack-1.1.2/msgpack/_unpacker.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.309)
- **Top Global Matches:** file_cluster_15: 5.309, file_cluster_16: 7.757, file_cluster_2: 8.291
- **Magnitude:** 462.82 | **LOC:** 548 | **CtrlFlow:** 17.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 32.428; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.0%), Debt Markers (formerly Tech Debt) (67.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 59.6)
  * `init_ctx` **(Many-Argument Workhorses)** (Impact: 58.8)
  * `unpackb` **(Many-Argument Workhorses)** (Impact: 51.4)
  * `_unpack` **(Many-Argument Workhorses)** (Impact: 25.6)
  * `append_buffer` **(Many-Argument Workhorses)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 57 instances
* *State Mutation (weighted view):* 195
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 81`, Commented-Out Code `dead_code: 5`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 9`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 32.428
  * `Betweenness (structural):` 0.00219 | `Closeness (structural):` 0.162162
  * `Imports (Out-Degree: 2):` .exceptions, .ext
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `msgpack-1.1.2/msgpack/_packer.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.254)
- **Top Global Matches:** file_cluster_4: 6.254, file_cluster_15: 7.949, file_cluster_12: 9.347
- **Magnitude:** 334.62 | **LOC:** 359 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 48.547; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (75.1%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_pack_inner` **(Many-Argument Workhorses)** (Impact: 108.1)
    * *Intent:* # returns -2 when default should(o) be called
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 16.8)
  * `_pack` **(Compute Cores)** (Impact: 10.6)
  * `pack_map_pairs` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* """ Pack *pairs* as msgpack map type. *pairs* should be a sequence of pairs. (`len(pairs)` and `for ...
  * `pack` **(Defensive Guards)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 42 instances
* *State Mutation (weighted view):* 133
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 12`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.547
  * `Betweenness (structural):` 0.000688 | `Closeness (structural):` 0.291892
  * `Imports (Out-Degree: 1):` .ext
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `msgpack-1.1.2/msgpack/unpack_template.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.794)
- **Top Global Matches:** file_cluster_6: 6.794, file_cluster_4: 10.621, file_cluster_8: 15.561
- **Magnitude:** 329.94 | **LOC:** 424 | **CtrlFlow:** 24.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 19.463; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unpack_execute` **(Many-Argument Workhorses)** (Impact: 216.3)
  * `unpack_construct` **(Parameter Forwarders)** (Impact: 2.4)
  * `unpack_skip` **(Parameter Forwarders)** (Impact: 2.4)
  * `unpack_init` **(Parameter Forwarders)** (Impact: 2.0)
  * `unpack_data` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 92
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 81`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 44`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.463
  * `Betweenness (structural):` 0.000751 | `Closeness (structural):` 0.027027
  * `Imports (Out-Degree: 1):` unpack_container_header.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `msgpack-1.1.2/msgpack/unpack.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.702)
- **Top Global Matches:** file_cluster_15: 6.702, file_cluster_4: 7.052, file_cluster_16: 8.623
- **Magnitude:** 313.94 | **LOC:** 392 | **CtrlFlow:** 19.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unpack_callback_ext` **(Many-Argument Workhorses)** (Impact: 55.9)
  * `unpack_callback_map_item` **(Many-Argument Workhorses)** (Impact: 23.3)
  * `unpack_callback_raw` **(Many-Argument Workhorses)** (Impact: 13.2)
  * `unpack_timestamp` **(Type Conversions)** (Impact: 13.2)
    * *Intent:* /* * Unpack ext buffer to a timestamp. Pulled from msgpack-c timestamp.h. */
  * `unpack_callback_map` **(Compute Cores)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 34 instances
* *State Mutation (weighted view):* 105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 37`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` datetime.h, unpack_define.h, unpack_template.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/msgpack/pack_template.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.114)
- **Top Global Matches:** file_cluster_15: 6.114, file_cluster_16: 8.046, file_cluster_17: 8.191
- **Magnitude:** 246.34 | **LOC:** 597 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 19.463; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `msgpack_pack_ext` **(Many-Argument Workhorses)** (Impact: 32.6)
    * *Intent:* /* * Ext */
  * `msgpack_pack_raw` **(Type Conversions)** (Impact: 14.8)
    * *Intent:* /* * Raw */
  * `msgpack_pack_timestamp` **(Many-Argument Workhorses)** (Impact: 11.5)
    * *Intent:* /* * Pack Timestamp extension type. Follows msgpack-c pack_template.h. */
  * `msgpack_pack_bin` **(Type Conversions)** (Impact: 11.3)
    * *Intent:* /* * bin */
  * `msgpack_pack_short` **(Compute Cores)** (Impact: 10.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 14`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.463
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.027027
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `msgpack-1.1.2/test/test_pack.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.535)
- **Top Global Matches:** file_cluster_11: 6.535, file_cluster_15: 7.26, file_cluster_2: 8.182
- **Magnitude:** 125.98 | **LOC:** 182 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.7%), Connectivity (formerly Api Exposure) (11.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testMapSize` **(Defensive Guards)** (Impact: 7.7)
  * `test_manualreset` **(Type Conversions)** (Impact: 6.4)
  * `testArraySize` **(Defensive Guards)** (Impact: 6.3)
  * `testPack` **(I/O & Config Routines)** (Impact: 3.5)
  * `testPackUnicode` **(Defensive Guards)** (Impact: 2.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 32`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 17`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 16`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` collections, io, msgpack, pytest, struct
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/msgpack/ext.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.346)
- **Top Global Matches:** file_cluster_15: 6.346, file_cluster_13: 7.796, file_cluster_11: 8.451
- **Magnitude:** 111.78 | **LOC:** 171 | **CtrlFlow:** 20.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **3**; blast radius 148.657; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (73.2%), Guard Balance (formerly Safety Score) (64.3%)
- **Documentation Coverage:** 20.6897% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Defensive Guards)** (Impact: 9.1)
    * *Intent:* """Initialize a Timestamp object. :param int seconds: Number of seconds since the UNIX epoch (00:00:...
  * `__new__` **(Defensive Guards)** (Impact: 8.4)
  * `from_bytes` **(Compute Cores)** (Impact: 8.3)
    * *Intent:* """Unpack bytes into a `Timestamp` object. Used for pure-Python msgpack unpacking. :param b: Payload...
  * `to_bytes` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* """Pack this Timestamp object into bytes. Used for pure-Python msgpack packing. :returns data: Paylo...
  * `__eq__` **(Compute Cores)** (Impact: 5.4)
    * *Intent:* """Check for equality with another Timestamp object"""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 16`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 148.657
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.372466
  * `Imports (Out-Degree: 0):` collections, datetime, struct
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `msgpack-1.1.2/test/test_timestamp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.099)
- **Top Global Matches:** file_cluster_12: 8.099, file_cluster_10: 8.502, file_cluster_15: 8.889
- **Magnitude:** 82.66 | **LOC:** 172 | **CtrlFlow:** 3.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.2%), Guard Balance (formerly Safety Score) (34.1%), Connectivity (formerly Api Exposure) (9.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_timestamp` **(Defensive Guards)** (Impact: 6.8)
    * *Intent:* # timestamp32 ts = Timestamp(2**32 - 1) assert ts.to_bytes() == b"\xff\xff\xff\xff" packed = msgpack...
  * `test_unpack_timestamp` **(Annotated & Test Methods)** (Impact: 2.2)
    * *Intent:* # timestamp 32 assert msgpack.unpackb(b"\xd6\xff\x00\x00\x00\x00") == Timestamp(0) # timestamp 64 as...
  * `test_pack_datetime` **(Defensive Guards)** (Impact: 2.1)
  * `test_timestamp_datetime` **(Defensive Guards)** (Impact: 2.0)
  * `test_pack_datetime_without_tzinfo` **(Callbacks & Closures)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 49`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Test Assertions `test: 19`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` datetime, msgpack, msgpack.ext, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/msgpack/unpack_container_header.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_1` (Centroid distance: 5.347)
- **Top Global Matches:** file_cluster_1: 5.347, file_cluster_3: 48.187, file_cluster_8: 70.029
- **Magnitude:** 75.36 | **LOC:** 52 | **CtrlFlow:** 50.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 30.203; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.1%), Guard Balance (formerly Safety Score) (59.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unpack_container_header` **(Many-Argument Workhorses)** (Impact: 58.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 5`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 30.203
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.036036
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `msgpack-1.1.2/test/test_sequnpack.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.714)
- **Top Global Matches:** file_cluster_12: 7.714, file_cluster_11: 8.303, file_cluster_15: 8.503
- **Magnitude:** 71.96 | **LOC:** 149 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (37.7%), Complexity Load (formerly Cognitive Load) (36.7%), Connectivity (formerly Api Exposure) (8.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_unpack_tell` **(Type Conversions)** (Impact: 8.1)
  * `test_foobar` **(Defensive Guards)** (Impact: 3.0)
  * `test_readbytes` **(Defensive Guards)** (Impact: 2.2)
  * `test_partialdata` **(Interface Declarations)** (Impact: 2.0)
  * `test_foobar_skip` **(Defensive Guards)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 20`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` io, msgpack, msgpack.exceptions, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_unpack.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.208)
- **Top Global Matches:** file_cluster_12: 7.208, file_cluster_15: 8.766, file_cluster_13: 9.126
- **Magnitude:** 63.06 | **LOC:** 90 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.6%), Complexity Load (formerly Cognitive Load) (27.9%), Connectivity (formerly Api Exposure) (8.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_hook` **(Encapsulated Accessors)** (Impact: 6.2)
  * `test_unpacker_ext_hook` **(C Struct Operations)** (Impact: 3.9)
  * `test_unpacker_tell_read_bytes` **(Defensive Guards)** (Impact: 2.5)
  * `test_unpacker_tell` **(Defensive Guards)** (Impact: 2.4)
  * `test_unpacker_hook_refcnt` **(Annotated & Test Methods)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 33
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 17`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` io, msgpack, pytest, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_stricttype.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.982)
- **Top Global Matches:** file_cluster_15: 7.982, file_cluster_11: 8.619, file_cluster_13: 8.848
- **Magnitude:** 60.08 | **LOC:** 60 | **CtrlFlow:** 12.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (57.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.9%), Connectivity (formerly Api Exposure) (10.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_tuple_ext` **(Defensive Guards)** (Impact: 4.1)
  * `test_tuple` **(Type Conversions)** (Impact: 3.9)
  * `convert` **(Type Conversions)** (Impact: 3.7)
  * `default` **(Defensive Guards)** (Impact: 3.1)
  * `default` **(Type Conversions)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` collections, msgpack
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_extension.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.009)
- **Top Global Matches:** file_cluster_11: 7.009, file_cluster_15: 7.441, file_cluster_13: 8.409
- **Magnitude:** 56.86 | **LOC:** 79 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.5%), Complexity Load (formerly Cognitive Load) (27.4%), Connectivity (formerly Api Exposure) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `default` **(Defensive Guards)** (Impact: 4.5)
  * `test_overriding_hooks` **(Defensive Guards)** (Impact: 3.7)
  * `default` **(Defensive Guards)** (Impact: 3.3)
  * `test_extension_type` **(Defensive Guards)** (Impact: 3.2)
  * `ext_hook` **(Defensive Guards)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`
* *Risk/State:* State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` array, msgpack
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_limits.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.865)
- **Top Global Matches:** file_cluster_11: 5.865, file_cluster_15: 7.922, file_cluster_2: 8.082
- **Magnitude:** 54.74 | **LOC:** 166 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.7%), Dead Code Surface (formerly Dead Code) (20.2%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_max_str_len` **(Interface Declarations)** (Impact: 1.6)
  * `test_max_bin_len` **(Interface Declarations)** (Impact: 1.6)
  * `test_max_array_len` **(Interface Declarations)** (Impact: 1.6)
  * `test_max_map_len` **(Interface Declarations)** (Impact: 1.6)
  * `test_max_ext_len` **(Interface Declarations)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 28`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Test Assertions `test: 24`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` msgpack, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_case.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.499)
- **Top Global Matches:** file_cluster_11: 5.499, file_cluster_15: 6.408, file_cluster_2: 7.997
- **Magnitude:** 53.82 | **LOC:** 137 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.4%), Connectivity (formerly Api Exposure) (11.7%), Complexity Load (formerly Cognitive Load) (4.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_match` **(I/O & Config Routines)** (Impact: 5.8)
  * `test_1` **(I/O & Config Routines)** (Impact: 2.7)
  * `test_9` **(I/O & Config Routines)** (Impact: 2.6)
  * `check` **(Defensive Guards)** (Impact: 2.2)
  * `test_2` **(Interface Declarations)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` msgpack
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_obj.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.455)
- **Top Global Matches:** file_cluster_10: 7.455, file_cluster_11: 8.177, file_cluster_15: 8.641
- **Magnitude:** 48.28 | **LOC:** 83 | **CtrlFlow:** 7.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.0%), Complexity Load (formerly Cognitive Load) (20.9%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_decode_complex` **(Encapsulated Accessors)** (Impact: 3.0)
  * `_encode_complex` **(Encapsulated Accessors)** (Impact: 3.0)
  * `_arr_to_str` **(Encapsulated Accessors)** (Impact: 2.9)
  * `test_decode_pairs_hook` **(Callbacks & Closures)** (Impact: 2.5)
  * `bad_complex_decoder` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 12`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 9`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` msgpack, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_memoryview.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.41)
- **Top Global Matches:** file_cluster_11: 5.41, file_cluster_15: 7.176, file_cluster_13: 8.07
- **Magnitude:** 45.04 | **LOC:** 100 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.4%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_runtest` **(Stateful Encapsulated Methods)** (Impact: 3.5)
    * *Intent:* # create a new array original_array = array(format) original_array.fromlist([255] * (nbytes // origi...
  * `make_array` **(Parameter Forwarders)** (Impact: 1.9)
  * `test_multidim_memoryview` **(Type Conversions)** (Impact: 1.3)
    * *Intent:* # See https://github.com/msgpack/msgpack-python/issues/526 view = memoryview(b"\00" * 6) data = view...
  * `test_fixstr_from_byte` **(Interface Declarations)** (Impact: 1.1)
  * `test_fixstr_from_float` **(Interface Declarations)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` array, msgpack
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/setup.py` (PYTHON | Tier 1)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.381)
- **Top Global Matches:** file_cluster_7: 4.381, file_cluster_14: 7.556, file_cluster_12: 9.009
- **Magnitude:** 36.52 | **LOC:** 33 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.658; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (69.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (39.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 7`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` os, setuptools, sys
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_seq.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.277)
- **Top Global Matches:** file_cluster_12: 7.277, file_cluster_7: 7.917, file_cluster_5: 9.59
- **Magnitude:** 36.34 | **LOC:** 42 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (65.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.0%), Connectivity (formerly Api Exposure) (5.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_exceeding_unpacker_read_size` **(Defensive Guards)** (Impact: 4.4)
  * `gen_binary_data` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` io, msgpack
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_newspec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.496)
- **Top Global Matches:** file_cluster_11: 6.496, file_cluster_15: 7.508, file_cluster_2: 7.839
- **Magnitude:** 36.2 | **LOC:** 91 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (22.0%), Connectivity (formerly Api Exposure) (8.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_str8` **(Defensive Guards)** (Impact: 1.9)
  * `test_bin16` **(Defensive Guards)** (Impact: 1.9)
  * `test_ext` **(Interface Declarations)** (Impact: 1.9)
  * `check` **(Defensive Guards)** (Impact: 1.9)
  * `test_bin8` **(Defensive Guards)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 18`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Test Assertions `test: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` msgpack
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_buffer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.121)
- **Top Global Matches:** file_cluster_11: 7.121, file_cluster_15: 8.02, file_cluster_13: 8.706
- **Magnitude:** 34.72 | **LOC:** 50 | **CtrlFlow:** 8.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.1%), Complexity Load (formerly Cognitive Load) (28.0%), Connectivity (formerly Api Exposure) (8.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_packer_getbuffer` **(Defensive Guards)** (Impact: 2.9)
  * `test_unpack_memoryview` **(Defensive Guards)** (Impact: 2.4)
  * `test_unpack_bytearray` **(Defensive Guards)** (Impact: 2.3)
  * `test_unpack_buffer` **(Interface Declarations)** (Impact: 1.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 11`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 5`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` array, msgpack, pytest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_format.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 4.054)
- **Top Global Matches:** file_cluster_11: 4.054, file_cluster_2: 6.492, file_cluster_15: 6.579
- **Magnitude:** 27.8 | **LOC:** 89 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check` **(Defensive Guards)** (Impact: 2.3)
  * `testMap` **(I/O & Config Routines)** (Impact: 1.9)
  * `testRaw` **(Interface Declarations)** (Impact: 1.6)
  * `testUnsignedInt` **(Interface Declarations)** (Impact: 1.4)
  * `testSignedInt` **(Interface Declarations)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` msgpack
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/msgpack/pack.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.077)
- **Top Global Matches:** file_cluster_17: 6.077, file_cluster_15: 6.75, file_cluster_2: 7.01
- **Magnitude:** 23.94 | **LOC:** 70 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (45.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `msgpack_pack_write` **(Many-Argument Workhorses)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` limits.h, pack_template.h, stdbool.h, stddef.h, stdlib.h, string.h, sysdep.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `msgpack-1.1.2/test/test_read_size.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.568)
- **Top Global Matches:** file_cluster_15: 7.568, file_cluster_2: 7.661, file_cluster_11: 7.801
- **Magnitude:** 22.94 | **LOC:** 73 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 13.658; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (16.9%), Connectivity (formerly Api Exposure) (9.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_read_array_header` **(Defensive Guards)** (Impact: 1.6)
  * `test_read_map_header` **(Defensive Guards)** (Impact: 1.6)
  * `test_incorrect_type_array` **(Defensive Guards)** (Impact: 1.4)
  * `test_incorrect_type_map` **(Defensive Guards)** (Impact: 1.4)
  * `test_correct_type_nested_array` **(Defensive Guards)** (Impact: 1.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 7`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 1`, Test Assertions `test: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 13.658
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` msgpack
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `msgpack-1.1.2/test/test_read_size.py` (PYTHON) | Magnitude: 22.94 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Defensive Checks (assert/try/guards) (safety: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 27), State Mutation (state_mutation: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `msgpack-1.1.2/test/test_subtype.py` (PYTHON) | Magnitude: 6.48 | Delta: **0.145** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 4), Class / Struct Declarations (class_start: 3)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `msgpack-1.1.2/msgpack/__init__.py` -> **Severity: 1.919** (Bridge: 0.0192 * Flux: 99.9254%)
- `msgpack-1.1.2/msgpack/fallback.py` -> **Severity: 0.795** (Bridge: 0.0079 * Flux: 100.0%)
- `msgpack-1.1.2/msgpack/_unpacker.pyx` -> **Severity: 0.219** (Bridge: 0.0022 * Flux: 100.0%)
- `msgpack-1.1.2/msgpack/unpack_template.h` -> **Severity: 0.075** (Bridge: 0.0008 * Flux: 99.9651%)
- `msgpack-1.1.2/msgpack/_packer.pyx` -> **Severity: 0.069** (Bridge: 0.0007 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `msgpack-1.1.2/msgpack/fallback.py` -> **Severity: 35.363** (Embedded: 0.4609 * Error Risk: 76.729%)
- `msgpack-1.1.2/msgpack/__init__.py` -> **Severity: 28.259** (Embedded: 0.4595 * Error Risk: 61.5046%)
- `msgpack-1.1.2/msgpack/ext.py` -> **Severity: 23.962** (Embedded: 0.3725 * Error Risk: 64.3342%)
- `msgpack-1.1.2/msgpack/_packer.pyx` -> **Severity: 20.7** (Embedded: 0.2919 * Error Risk: 70.9159%)
- `msgpack-1.1.2/msgpack/exceptions.py` -> **Severity: 16.128** (Embedded: 0.3003 * Error Risk: 53.7075%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `msgpack-1.1.2/msgpack/exceptions.py` -> **Severity: 9055.9** (Blast Radius: 90.559 * Doc Risk: 100.0%)
- `msgpack-1.1.2/msgpack/fallback.py` -> **Severity: 8213.648** (Blast Radius: 96.921 * Doc Risk: 84.7458%)
- `msgpack-1.1.2/msgpack/_packer.pyx` -> **Severity: 3360.948** (Blast Radius: 48.547 * Doc Risk: 69.2308%)
- `msgpack-1.1.2/msgpack/ext.py` -> **Severity: 3075.669** (Blast Radius: 148.657 * Doc Risk: 20.6897%)
- `msgpack-1.1.2/msgpack/unpack_container_header.h` -> **Severity: 3020.3** (Blast Radius: 30.203 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 971 call pairs -- scoped 43.5%, unique 0.0%, ambiguous 1.0%, external 55.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 815 | 50.6% | 0.0% | 1.2% | 48.2% |
| cpp | 156 | 6.4% | 0.0% | 0.0% | 93.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 23 source files by call graph, 7 headers by include count, 8 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `msgpack-1.1.2/msgpack/__init__.py` | 15 | 61 | 13 |
| `msgpack-1.1.2/msgpack/ext.py` | 7 | 16 | 5 |
| `msgpack-1.1.2/msgpack/fallback.py` | 4 (+13 possible) | 10 | 9 |
| `msgpack-1.1.2/msgpack/exceptions.py` | 2 | 2 | 0 |

| Header | Files that include it |
|---|---|
| `msgpack-1.1.2/msgpack/sysdep.h` | 2 |
| `msgpack-1.1.2/msgpack/pack_template.h` | 1 |
| `msgpack-1.1.2/msgpack/unpack_container_header.h` | 1 |
| `msgpack-1.1.2/msgpack/unpack_define.h` | 1 |
| `msgpack-1.1.2/msgpack/unpack_template.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 8 | 8 | 0 |
| __pypy__ | 1 | 2 | 0 |
| setuptools | 1 | 1 | 0 |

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
