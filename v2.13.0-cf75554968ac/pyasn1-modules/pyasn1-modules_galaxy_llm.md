# ARCHITECTURAL_BRIEF: pyasn1-modules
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
- **Scope:** 280 analyzed artifact(s), 21939 LOC.
- **Load-bearing artifact:** `pyasn1_modules-0.4.2/pyasn1_modules/rfc5280.py` -- 136 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pyasn1_modules-0.4.2/tests/test_rfc2876.py` -- pulls in 7 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pyasn1_modules-0.4.2/pyasn1_modules/rfc5280.py` at magnitude 419.74 (structural weight, not risk).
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
| Total Artifacts | 286 |
| Analyzed Artifacts (Scanned) | 280 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 6 |
| Total LOC | 21939 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 97.9% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4285 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1833 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6455 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 18 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 271 | 21939 | 96.8% |
| PLAINTEXT | 8 | 0 | 2.9% |
| MARKDOWN | 1 | 0 | 0.4% |

## 4.1 SOURCE ENCODINGS
All 280 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 49%, Parameter Forwarders Files 22%, Large Core Modules 14%, Data / Markup / Trivial 7%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 271 | 96.8% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 9 | 3.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 6*

**Composition by Extension & Reason:**
- `no_extension`: 3x Unsupported Format (.undeterminable)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 37 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 90.2 | 16.2 | 15.1 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 78.8 | 57.6 | 57.1 | 57.8 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 1.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 2.4 | 1.1 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 90.6 | 6.5 | 6.7 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 48.5 | 31.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 52.8 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 2.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 109 | 59 | 1 | `pyasn1_modules-0.4.2/pyasn1_modules/rfc2985.py` |
| cleanup | 0 | 0 | 0 | - |
| guards | 185 | 107 | 2 | `pyasn1_modules-0.4.2/pyasn1_modules/rfc7292.py` |
| danger | 320 | 151 | 2 | `pyasn1_modules-0.4.2/pyasn1_modules/rfc5280.py` |
| concurrency | 0 | 0 | 0 | - |
| connectivity | 2206 | 237 | 16 | `pyasn1_modules-0.4.2/pyasn1_modules/rfc2459.py` |
| io | 20 | 15 | 0 | `pyasn1_modules-0.4.2/tools/ocspclient.py` |
| crypto | 1 | 1 | 0 | `pyasn1_modules-0.4.2/tools/ocspclient.py` |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 0 | 0 | 0 | - |
| tests | 2818 | 124 | 26 | `pyasn1_modules-0.4.2/tests/test_rfc4490.py` |
| docs | 29 | 2 | 0 | `pyasn1_modules-0.4.2/pyasn1_modules/rfc4210.py` |
| debt | 121 | 42 | 2 | `pyasn1_modules-0.4.2/tools/cmcdump.py` |
| mutation | 11857 | 269 | 95 | `pyasn1_modules-0.4.2/pyasn1_modules/rfc2459.py` |
| dead_code | 228 | 96 | 3 | `pyasn1_modules-0.4.2/tools/ocspclient.py` |
| credential | 10 | 7 | 0 | `pyasn1_modules-0.4.2/tools/ocspclient.py` |
| threat | 13 | 10 | 0 | `pyasn1_modules-0.4.2/tests/test_rfc4055.py` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pyasn1_modules-0.4.2/tools/ocspclient.py` (Hits: 5)
- `pyasn1_modules-0.4.2/pyasn1_modules/pem.py` (Hits: 2)
- `pyasn1_modules-0.4.2/tools/cmcdump.py` (Hits: 1)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **rfc5280.py** (`pyasn1_modules-0.4.2/pyasn1_modules/rfc5280.py`) — 136 inbound connections
2. **pem.py** (`pyasn1_modules-0.4.2/pyasn1_modules/pem.py`) — 135 inbound connections
3. **rfc5652.py** (`pyasn1_modules-0.4.2/pyasn1_modules/rfc5652.py`) — 84 inbound connections
4. **rfc5751.py** (`pyasn1_modules-0.4.2/pyasn1_modules/rfc5751.py`) — 16 inbound connections
5. **rfc4055.py** (`pyasn1_modules-0.4.2/pyasn1_modules/rfc4055.py`) — 13 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_rfc2876.py** (`pyasn1_modules-0.4.2/tests/test_rfc2876.py`) — 7 outbound dependencies
2. **ocspclient.py** (`pyasn1_modules-0.4.2/tools/ocspclient.py`) — 7 outbound dependencies
3. **test_rfc2631.py** (`pyasn1_modules-0.4.2/tests/test_rfc2631.py`) — 6 outbound dependencies
4. **test_rfc2985.py** (`pyasn1_modules-0.4.2/tests/test_rfc2985.py`) — 6 outbound dependencies
5. **test_rfc2986.py** (`pyasn1_modules-0.4.2/tests/test_rfc2986.py`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `testDerCodec` **(I/O & Config Routines)** (@ `pyasn1_modules-0.4.2/tests/test_rfc2985.py`) -> Impact: **35.3** | LOC: 113
- `testOpenTypes` **(I/O & Config Routines)** (@ `pyasn1_modules-0.4.2/tests/test_rfc2985.py`) -> Impact: **33.8** | LOC: 82
- `testDerCodec` **(I/O & Config Routines)** (@ `pyasn1_modules-0.4.2/tests/test_rfc3114.py`) -> Impact: **26.6** | LOC: 108
- `readPemBlocksFromFile` **(Compute Cores)** (@ `pyasn1_modules-0.4.2/pyasn1_modules/pem.py`) -> Impact: **20.5** | LOC: 29
  * *Intent:* # The markers parameters is in form ('start1', 'stop1'), ('start2', 'stop2')... # Return is (marker-index, substrate)
- `testDerCodec` **(I/O & Config Routines)** (@ `pyasn1_modules-0.4.2/tests/test_rfc5752.py`) -> Impact: **16.6** | LOC: 77
- `testDerCodec` **(I/O & Config Routines)** (@ `pyasn1_modules-0.4.2/tests/test_rfc7229.py`) -> Impact: **16.3** | LOC: 44
- `testDerCodec` **(I/O & Config Routines)** (@ `pyasn1_modules-0.4.2/tests/test_rfc3852.py`) -> Impact: **13.7** | LOC: 76
- `testDerCodec` **(Callbacks & Closures)** (@ `pyasn1_modules-0.4.2/tests/test_rfc4073.py`) -> Impact: **13.7** | LOC: 48
- `testDerCodec` **(I/O & Config Routines)** (@ `pyasn1_modules-0.4.2/tests/test_rfc5280.py`) -> Impact: **13.7** | LOC: 48
- `testExtensionsMap` **(Compute Cores)** (@ `pyasn1_modules-0.4.2/tests/test_rfc3739.py`) -> Impact: **11.7** | LOC: 37

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **I/O & Config Routines**: dominated by I/O and configuration handling

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pyasn1_modules-0.4.2/pyasn1_modules` | 131 | 7703.16 | 6.0% | 1.74% |
| `pyasn1_modules-0.4.2/tests` | 125 | 5751.64 | 24.22% | 0.0% |
| `pyasn1_modules-0.4.2` | 6 | 23.0 | 0.0% | 0.0% |
| `pyasn1_modules-0.4.2/pyasn1_modules.egg-info` | 4 | 8.7 | 0.0% | 0.0% |
| `pyasn1_modules-0.4.2/tools` | 14 | 0.45 | 40.7% | 7.12% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pyasn1_modules-0.4.2/tools/ocspclient.py` -> **99.6272%** Exposure
- `pyasn1_modules-0.4.2/pyasn1_modules/pem.py` -> **81.7574%** Exposure
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc2437.py` -> **62.2459%** Exposure
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc4210.py` -> **18.7625%** Exposure
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc2251.py` -> **18.445%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pyasn1_modules-0.4.2/pyasn1_modules/pem.py` -> **100.0%** Exposure
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc2985.py` -> **100.0%** Exposure
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc3279.py` -> **100.0%** Exposure
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc3370.py` -> **100.0%** Exposure
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc3560.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pyasn1_modules-0.4.2/tests/test_rfc5280.py` -> **2** Orphaned Functions | **6** Duplicates
- `pyasn1_modules-0.4.2/tests/test_rfc8419.py` -> **1** Orphaned Functions | **5** Duplicates
- `pyasn1_modules-0.4.2/tests/test_rfc3279.py` -> **0** Orphaned Functions | **5** Duplicates
- `pyasn1_modules-0.4.2/tests/test_rfc4055.py` -> **0** Orphaned Functions | **5** Duplicates
- `pyasn1_modules-0.4.2/tests/test_rfc2459.py` -> **0** Orphaned Functions | **4** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `pyasn1_modules-0.4.2/tools/ocspclient.py` -> **100.0%** Exposure
- `pyasn1_modules-0.4.2/tools/pkcs1dump.py` -> **100.0%** Exposure
- `pyasn1_modules-0.4.2/tools/pkcs8dump.py` -> **100.0%** Exposure
- `pyasn1_modules-0.4.2/tools/x509dump-rfc5280.py` -> **100.0%** Exposure
- `pyasn1_modules-0.4.2/tools/x509dump.py` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `925` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc5280.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.085)
- **Top Global Matches:** file_cluster_2: 7.085, file_cluster_16: 7.306, file_cluster_12: 7.876
- **Magnitude:** 419.74 | **LOC:** 1659 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **136** in-repo importer(s); it depends on **1**; blast radius 175.704; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_buildOid` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 267
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 272`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 126`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 255`
* *Architecture:* Public / Exported Surface `api: 126`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 175.704
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.549734
  * `Imports (Out-Degree: 0):` pyasn1.type
  * `Imported By (In-Degree: 136):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc2459.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.433)
- **Top Global Matches:** file_cluster_2: 3.433, file_cluster_17: 4.957, file_cluster_13: 5.703
- **Magnitude:** 411.94 | **LOC:** 1340 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **1**; blast radius 27.218; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (90.6%), Guard Balance (formerly Safety Score) (63.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Class / Struct Declarations `class_start: 130`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 249`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 130`, Imports & Includes `import: 8`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 27.218
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.078648
  * `Imports (Out-Degree: 0):` pyasn1.type
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc3280.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.624)
- **Top Global Matches:** file_cluster_2: 6.624, file_cluster_16: 6.996, file_cluster_15: 7.536
- **Magnitude:** 407.9 | **LOC:** 1544 | **CtrlFlow:** 0.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 33.618; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (63.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (30.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_OID` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 256
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 277`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 127`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 244`
* *Architecture:* Public / Exported Surface `api: 127`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 33.618
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.131849
  * `Imports (Out-Degree: 0):` pyasn1.type
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc7906.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.045)
- **Top Global Matches:** file_cluster_2: 3.045, file_cluster_17: 4.579, file_cluster_13: 5.344
- **Magnitude:** 223.18 | **LOC:** 737 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.925; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 100`, Class / Struct Declarations `class_start: 34`
* *Risk/State:* State Mutation `state_mutation: 166`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 13`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.925
  * `Betweenness (structural):` 6.4e-05 | `Closeness (structural):` 0.003584
  * `Imports (Out-Degree: 7):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc2985.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.684)
- **Top Global Matches:** file_cluster_2: 6.684, file_cluster_16: 6.777, file_cluster_15: 7.428
- **Magnitude:** 207.56 | **LOC:** 589 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 3.702; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.5%), Complexity Load (formerly Cognitive Load) (51.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_OID` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 180
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 170`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.702
  * `Betweenness (structural):` 0.000387 | `Closeness (structural):` 0.021953
  * `Imports (Out-Degree: 4):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc5934.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.442)
- **Top Global Matches:** file_cluster_2: 6.442, file_cluster_16: 6.736, file_cluster_15: 7.372
- **Magnitude:** 196.24 | **LOC:** 787 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 2.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (29.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_OID` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 134
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 122`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.111
  * `Betweenness (structural):` 8.4e-05 | `Closeness (structural):` 0.003584
  * `Imports (Out-Degree: 4):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc5652.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.061)
- **Top Global Matches:** file_cluster_12: 7.061, file_cluster_16: 8.078, file_cluster_2: 8.082
- **Magnitude:** 180.52 | **LOC:** 762 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **84** in-repo importer(s); it depends on **2**; blast radius 68.418; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Guard Balance (formerly Safety Score) (61.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (20.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_buildOid` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 167`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 70`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 81`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 68.418
  * `Betweenness (structural):` 0.003119 | `Closeness (structural):` 0.31362
  * `Imports (Out-Degree: 2):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 84):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc5126.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.365)
- **Top Global Matches:** file_cluster_2: 5.365, file_cluster_12: 5.838, file_cluster_17: 6.266
- **Magnitude:** 173.34 | **LOC:** 578 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.995; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Class / Struct Declarations `class_start: 46`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 106`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 13`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.995
  * `Betweenness (structural):` 0.000146 | `Closeness (structural):` 0.003584
  * `Imports (Out-Degree: 6):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc3852.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.665)
- **Top Global Matches:** file_cluster_2: 6.665, file_cluster_16: 6.9, file_cluster_15: 7.462
- **Magnitude:** 163.8 | **LOC:** 707 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 3.734; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Guard Balance (formerly Safety Score) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (18.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_buildOid` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 79
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 164`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 70`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 71`
* *Architecture:* Public / Exported Surface `api: 70`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.734
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.016063
  * `Imports (Out-Degree: 2):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc6402.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.53)
- **Top Global Matches:** file_cluster_2: 6.53, file_cluster_16: 6.739, file_cluster_15: 7.371
- **Magnitude:** 154.12 | **LOC:** 629 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **2**; blast radius 5.203; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (28.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_buildOid` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 102
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 38`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 92`
* *Architecture:* Public / Exported Surface `api: 38`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.203
  * `Betweenness (structural):` 0.000344 | `Closeness (structural):` 0.028674
  * `Imports (Out-Degree: 3):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc4357.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.907)
- **Top Global Matches:** file_cluster_2: 2.907, file_cluster_17: 4.599, file_cluster_13: 5.371
- **Magnitude:** 147.7 | **LOC:** 478 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 5.138; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (66.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 67`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* State Mutation `state_mutation: 102`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.138
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.017921
  * `Imports (Out-Degree: 1):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc4055.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.644)
- **Top Global Matches:** file_cluster_2: 6.644, file_cluster_16: 6.899, file_cluster_15: 7.54
- **Magnitude:** 135.6 | **LOC:** 259 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **2**; blast radius 9.571; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (51.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_OID` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 121
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 111`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.571
  * `Betweenness (structural):` 2.8e-05 | `Closeness (structural):` 0.062212
  * `Imports (Out-Degree: 1):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc6031.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.784)
- **Top Global Matches:** file_cluster_2: 6.784, file_cluster_16: 6.858, file_cluster_15: 7.486
- **Magnitude:** 127.96 | **LOC:** 470 | **CtrlFlow:** 1.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 2.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (61.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (26.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_OID` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 71
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 45`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.111
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.003584
  * `Imports (Out-Degree: 2):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/tests/test_rfc2985.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 16.146)
- **Top Global Matches:** file_cluster_3: 16.146, file_cluster_1: 34.027, file_cluster_8: 37.017
- **Magnitude:** 126.72 | **LOC:** 320 | **CtrlFlow:** 26.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.645; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.1%), Complexity Load (formerly Cognitive Load) (31.9%), Connectivity (formerly Api Exposure) (5.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 35.3)
  * `testOpenTypes` **(I/O & Config Routines)** (Impact: 33.8)
  * `setUp` **(Parameter Forwarders)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 49
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 25`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 27`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Test Assertions `test: 52`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.645
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` pyasn1.codec.der.decoder, pyasn1.codec.der.encoder, pyasn1.type, pyasn1_modules, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc3125.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.982)
- **Top Global Matches:** file_cluster_2: 2.982, file_cluster_17: 4.592, file_cluster_13: 5.408
- **Magnitude:** 124.72 | **LOC:** 470 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 2.111; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.4%), Guard Balance (formerly Safety Score) (57.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Class / Struct Declarations `class_start: 48`
* *Risk/State:* State Mutation `state_mutation: 55`
* *Architecture:* Public / Exported Surface `api: 48`, Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.111
  * `Betweenness (structural):` 6e-06 | `Closeness (structural):` 0.003584
  * `Imports (Out-Degree: 1):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc2251.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.834)
- **Top Global Matches:** file_cluster_2: 2.834, file_cluster_17: 4.608, file_cluster_13: 5.479
- **Magnitude:** 123.88 | **LOC:** 564 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 3.136; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (90.0%), Guard Balance (formerly Safety Score) (55.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (18.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 74`, Class / Struct Declarations `class_start: 49`
* *Risk/State:* State Mutation `state_mutation: 51`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 3.136
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.008193
  * `Imports (Out-Degree: 0):` pyasn1.type
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/tests/test_rfc7191.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.28)
- **Top Global Matches:** file_cluster_15: 6.28, file_cluster_2: 7.011, file_cluster_11: 7.364
- **Magnitude:** 121.26 | **LOC:** 314 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.645; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (27.8%), Connectivity (formerly Api Exposure) (8.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testOpenTypes` **(I/O & Config Routines)** (Impact: 6.0)
  * `testOpenTypes` **(I/O & Config Routines)** (Impact: 6.0)
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 5.6)
  * `testOpenTypes` **(I/O & Config Routines)** (Impact: 5.2)
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 73
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 51`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 66`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.645
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pyasn1.codec.der.decoder, pyasn1.codec.der.encoder, pyasn1_modules, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc7292.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.717)
- **Top Global Matches:** file_cluster_12: 6.717, file_cluster_7: 8.118, file_cluster_16: 8.997
- **Magnitude:** 113.04 | **LOC:** 358 | **CtrlFlow:** 1.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 3.177; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.3%), Complexity Load (formerly Cognitive Load) (51.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_OID` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 74`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.177
  * `Betweenness (structural):` 0.000245 | `Closeness (structural):` 0.018145
  * `Imports (Out-Degree: 4):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/tests/test_rfc5280.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.377)
- **Top Global Matches:** file_cluster_15: 6.377, file_cluster_13: 7.71, file_cluster_11: 7.785
- **Magnitude:** 112.66 | **LOC:** 254 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.645; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.0%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 13.7)
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 8.7)
  * `testExtensionsMap` **(I/O & Config Routines)** (Impact: 5.3)
  * `testDecodeOpenTypes` **(Annotated & Test Methods)** (Impact: 2.1)
  * `testDerCodec` **(Parameter Forwarders)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 53
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 31`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 37`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 7`
* *Defense:* Test Assertions `test: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.645
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` pyasn1.codec.der.decoder, pyasn1.codec.der.encoder, pyasn1.type, pyasn1_modules, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc4210.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.792)
- **Top Global Matches:** file_cluster_2: 2.792, file_cluster_17: 4.517, file_cluster_13: 5.385
- **Magnitude:** 111.7 | **LOC:** 804 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 3.788; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (85.0%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (18.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 76`, Class / Struct Declarations `class_start: 43`
* *Risk/State:* State Mutation `state_mutation: 45`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.788
  * `Betweenness (structural):` 0.000297 | `Closeness (structural):` 0.012903
  * `Imports (Out-Degree: 3):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc3279.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.909)
- **Top Global Matches:** file_cluster_2: 6.909, file_cluster_16: 6.959, file_cluster_15: 7.633
- **Magnitude:** 111.5 | **LOC:** 261 | **CtrlFlow:** 1.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 6.463; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (70.6%), Complexity Load (formerly Cognitive Load) (51.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_OID` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 82
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 40`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 72`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.463
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.03497
  * `Imports (Out-Degree: 1):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/tests/test_rfc3279.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.028)
- **Top Global Matches:** file_cluster_15: 7.028, file_cluster_13: 7.42, file_cluster_2: 7.428
- **Magnitude:** 110.58 | **LOC:** 386 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.645; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.7%), Complexity Load (formerly Cognitive Load) (17.9%), Connectivity (formerly Api Exposure) (10.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 2.9)
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 2.9)
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 2.6)
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 2.5)
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 2.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 55
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 37`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* State Mutation `state_mutation: 53`, Duplicated Logic `duplicate_logic: 5`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 8`
* *Defense:* Test Assertions `test: 89`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.645
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` pyasn1.codec.der.decoder, pyasn1.codec.der.encoder, pyasn1.type, pyasn1_modules, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc5755.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.232)
- **Top Global Matches:** file_cluster_2: 3.232, file_cluster_17: 4.773, file_cluster_13: 5.506
- **Magnitude:** 104.24 | **LOC:** 399 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **2**; blast radius 6.367; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (9.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 10`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.367
  * `Betweenness (structural):` 0.000206 | `Closeness (structural):` 0.029869
  * `Imports (Out-Degree: 2):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/pyasn1_modules/rfc5990.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.182)
- **Top Global Matches:** file_cluster_16: 7.182, file_cluster_2: 7.296, file_cluster_12: 7.433
- **Magnitude:** 102.52 | **LOC:** 238 | **CtrlFlow:** 2.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 2.384; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_OID` **(Stateful Encapsulated Methods)** (Impact: 6.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 83
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 73`
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.384
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.008065
  * `Imports (Out-Degree: 1):` pyasn1.type, pyasn1_modules
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pyasn1_modules-0.4.2/tests/test_rfc4490.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.61)
- **Top Global Matches:** file_cluster_15: 6.61, file_cluster_2: 6.945, file_cluster_11: 7.453
- **Magnitude:** 98.9 | **LOC:** 275 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.645; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.5%), Complexity Load (formerly Cognitive Load) (19.6%), Connectivity (formerly Api Exposure) (9.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 2.9)
  * `testOpenTypes` **(I/O & Config Routines)** (Impact: 2.9)
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 2.9)
  * `testDerCodec` **(I/O & Config Routines)** (Impact: 2.7)
  * `testOpenTypes` **(I/O & Config Routines)** (Impact: 2.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 58`, Duplicated Logic `duplicate_logic: 3`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 10`
* *Defense:* Test Assertions `test: 98`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.645
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` pyasn1.codec.der.decoder, pyasn1.codec.der.encoder, pyasn1.type, pyasn1_modules, sys, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `pyasn1_modules-0.4.2/tests/test_rfc6482.py` (PYTHON) | Magnitude: 36.1 | Delta: **0.15** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Variable Declarations (core_var_decl: 19), Test Assertions (test: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 17)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pyasn1_modules-0.4.2/tests/test_rfc3565.py` (PYTHON) | Magnitude: 30.66 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Test Assertions (test: 19), State Mutation (state_mutation: 12)
- `pyasn1_modules-0.4.2/tests/test_rfc4055.py` (PYTHON) | Magnitude: 87.8 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 115), Test Assertions (test: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 37), Variable Declarations (core_var_decl: 37)
- `pyasn1_modules-0.4.2/tests/test_rfc6019.py` (PYTHON) | Magnitude: 23.3 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 14), Variable Declarations (core_var_decl: 11)
- `pyasn1_modules-0.4.2/tests/test_rfc8649.py` (PYTHON) | Magnitude: 23.32 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Test Assertions (test: 15), State Mutation (state_mutation: 9)
- `pyasn1_modules-0.4.2/tests/test_rfc8018.py` (PYTHON) | Magnitude: 21.24 | Delta: **0.085** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 12), State Mutation (state_mutation: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pyasn1_modules-0.4.2/tests/test_rfc8419.py` (PYTHON) | Magnitude: 66.08 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 75), Test Assertions (test: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 30), State Mutation (state_mutation: 25)
- `pyasn1_modules-0.4.2/tests/test_rfc3560.py` (PYTHON) | Magnitude: 37.78 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Test Assertions (test: 18), State Mutation (state_mutation: 14)
- `pyasn1_modules-0.4.2/tests/test_rfc3280.py` (PYTHON) | Magnitude: 27.2 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 11), State Mutation (state_mutation: 10)
- `pyasn1_modules-0.4.2/tests/test_rfc5649.py` (PYTHON) | Magnitude: 27.48 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 13), State Mutation (state_mutation: 10)
- `pyasn1_modules-0.4.2/tests/test_rfc3161.py` (PYTHON) | Magnitude: 27.2 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Test Assertions (test: 11), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc8018.py` (PYTHON) | Magnitude: 78.78 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), State Mutation (state_mutation: 50), Variable Declarations (core_var_decl: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 34)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc5990.py` (PYTHON) | Magnitude: 102.52 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 73), Variable Declarations (core_var_decl: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Space Indentation (indent_spaces: 32)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc3279.py` (PYTHON) | Magnitude: 111.5 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 88), State Mutation (state_mutation: 72), Variable Declarations (core_var_decl: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 40)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc6031.py` (PYTHON) | Magnitude: 127.96 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 161), Structural Keywords (return/def/void/export) (structural_boundaries: 120), State Mutation (state_mutation: 61), Variable Declarations (core_var_decl: 53)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc2985.py` (PYTHON) | Magnitude: 207.56 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: State Mutation (state_mutation: 170), Variable Declarations (core_var_decl: 109), Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 66)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pyasn1_modules-0.4.2/pyasn1_modules/rfc5652.py` -> **Severity: 0.311** (Bridge: 0.0031 * Flux: 99.6557%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc3281.py` -> **Severity: 0.129** (Bridge: 0.0013 * Flux: 99.9195%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc5751.py` -> **Severity: 0.064** (Bridge: 0.0006 * Flux: 100.0%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc2985.py` -> **Severity: 0.039** (Bridge: 0.0004 * Flux: 100.0%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc6402.py` -> **Severity: 0.034** (Bridge: 0.0003 * Flux: 99.958%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pyasn1_modules-0.4.2/pyasn1_modules/pem.py` -> **Severity: 38.14** (Embedded: 0.4839 * Error Risk: 78.8229%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc5280.py` -> **Severity: 34.781** (Embedded: 0.5497 * Error Risk: 63.2679%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc5652.py` -> **Severity: 19.258** (Embedded: 0.3136 * Error Risk: 61.4048%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc3281.py` -> **Severity: 11.099** (Embedded: 0.1822 * Error Risk: 60.9088%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc3280.py` -> **Severity: 8.316** (Embedded: 0.1318 * Error Risk: 63.0746%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pyasn1_modules-0.4.2/pyasn1_modules/rfc5280.py` -> **Severity: 17570.4** (Blast Radius: 175.704 * Doc Risk: 100.0%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc5652.py` -> **Severity: 6841.8** (Blast Radius: 68.418 * Doc Risk: 100.0%)
- `pyasn1_modules-0.4.2/pyasn1_modules/pem.py` -> **Severity: 6690.0** (Blast Radius: 66.9 * Doc Risk: 100.0%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc3280.py` -> **Severity: 3361.8** (Blast Radius: 33.618 * Doc Risk: 100.0%)
- `pyasn1_modules-0.4.2/pyasn1_modules/rfc3281.py` -> **Severity: 3300.6** (Blast Radius: 33.006 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 6372 call pairs -- scoped 35.5%, unique 0.0%, ambiguous 0.0%, external 64.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 6372 | 35.5% | 0.0% | 0.0% | 64.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 143 source files by call graph, 0 headers by include count, 137 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pyasn1_modules-0.4.2/pyasn1_modules/pem.py` | 135 | 282 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pyasn1 | 258 | 406 | 0 |
| setuptools | 1 | 1 | 0 |
| unittest2 | 1 | 1 | 0 |
| urllib2 | 1 | 1 | 0 |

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
