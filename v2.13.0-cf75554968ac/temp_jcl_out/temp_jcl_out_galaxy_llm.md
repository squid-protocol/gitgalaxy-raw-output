# ARCHITECTURAL_BRIEF: temp_jcl_out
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
- **Scope:** 29 analyzed artifact(s), 24052 LOC.
- **Load-bearing artifact:** none identifiable. No file in this repository is imported by another that GitGalaxy could resolve, so there is no dependency hierarchy to report. That is itself a finding: either this is a collection of independent scripts/documents rather than a coupled system, or the import style is one the engine does not resolve for these languages.
- **Top orchestrator:** `BUILD_BANKDATA.jcl` -- pulls in 2 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `BUILD_BNK1DCS.jcl` at magnitude 38.64 (structural weight, not risk).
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
| Total Artifacts | 29 |
| Analyzed Artifacts (Scanned) | 29 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 0 |
| Total LOC | 24052 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 100.0% |
| Dominant Lang | JCL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | n/a (not computed) | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 0 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JCL | 29 | 24052 | 100.0% |

## 4.1 SOURCE ENCODINGS
All 29 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Interface Declarations Files 100%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 29 | 100.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 0*


## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 8.4 | 0.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 2.3 | 2.3 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 0 | 0 | 0 | - |
| cleanup | 0 | 0 | 0 | - |
| guards | 0 | 0 | 0 | - |
| danger | 0 | 0 | 0 | - |
| concurrency | 30 | 29 | 1 | `BUILD_BANKDATA.jcl` |
| connectivity | 0 | 0 | 0 | - |
| io | 88 | 29 | 3 | `BUILD_BANKDATA.jcl` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 58 | 29 | 2 | `BUILD_ABNDPROC.jcl` |
| tests | 0 | 0 | 0 | - |
| docs | 0 | 0 | 0 | - |
| debt | 1 | 1 | 0 | `BUILD_CRECUST.jcl` |
| mutation | 917 | 29 | 51 | `BUILD_XFRFUN.jcl` |
| dead_code | 0 | 0 | 0 | - |
| credential | 1479 | 29 | 51 | `BUILD_ABNDPROC.jcl` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `BUILD_BANKDATA.jcl` (Hits: 4)
- `BUILD_ABNDPROC.jcl` (Hits: 3)
- `BUILD_BNK1CAC.jcl` (Hits: 3)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
No file in this repository is imported by another file that GitGalaxy could resolve, so there is no blast-radius ranking to report. That is itself a finding: either the codebase genuinely has no internal dependency structure (a collection of scripts, documents or configuration rather than a coupled system), or its import style is one the engine does not resolve for this language. Do not infer that any file is load-bearing from this section.


### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **BUILD_BANKDATA.jcl** (`BUILD_BANKDATA.jcl`) — 2 outbound dependencies
2. **BUILD_ABNDPROC.jcl** (`BUILD_ABNDPROC.jcl`) — 1 outbound dependencies
3. **BUILD_BNK1CAC.jcl** (`BUILD_BNK1CAC.jcl`) — 1 outbound dependencies
4. **BUILD_BNK1CCA.jcl** (`BUILD_BNK1CCA.jcl`) — 1 outbound dependencies
5. **BUILD_BNK1CCS.jcl** (`BUILD_BNK1CCS.jcl`) — 1 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_ABNDPROC.jcl`) -> Impact: **1.5** | LOC: 202
  * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ========================================================== //* PHASE 1: INFRA...
- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_BANKDATA.jcl`) -> Impact: **1.5** | LOC: 1561
  * *Intent:* //* PHASE 1: INFRASTRUCTURE PROVISIONING (IEFBR14) //* ========================================================== //ALLOC EXEC PGM=IEFBR14 //LOADLIB D...
- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_BNK1CAC.jcl`) -> Impact: **1.5** | LOC: 1329
  * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ========================================================== //* PHASE 1: INFRA...
- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_BNK1CCA.jcl`) -> Impact: **1.5** | LOC: 1023
  * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ========================================================== //* PHASE 1: INFRA...
- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_BNK1CCS.jcl`) -> Impact: **1.5** | LOC: 1688
  * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ========================================================== //* PHASE 1: INFRA...
- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_BNK1CRA.jcl`) -> Impact: **1.5** | LOC: 1197
  * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ========================================================== //* PHASE 1: INFRA...
- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_BNK1DAC.jcl`) -> Impact: **1.5** | LOC: 1224
  * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ========================================================== //* PHASE 1: INFRA...
- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_BNK1DCS.jcl`) -> Impact: **1.5** | LOC: 2162
  * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ========================================================== //* PHASE 1: INFRA...
- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_BNK1TFN.jcl`) -> Impact: **1.5** | LOC: 1255
  * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ========================================================== //* PHASE 1: INFRA...
- `COMPILE` **(I/O & Config Routines)** (@ `BUILD_BNK1UAC.jcl`) -> Impact: **1.5** | LOC: 1436
  * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ========================================================== //* PHASE 1: INFRA...

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `__monolith__` | 29 | 559.54 | 0.0% | 0.29% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `BUILD_CRECUST.jcl` -> **8.3513%** Exposure

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `BUILD_ABNDPROC.jcl` -> **100.0%** Exposure
- `BUILD_BANKDATA.jcl` -> **100.0%** Exposure
- `BUILD_BNK1CAC.jcl` -> **100.0%** Exposure
- `BUILD_BNK1CCA.jcl` -> **100.0%** Exposure
- `BUILD_BNK1CCS.jcl` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `30` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `BUILD_BNK1DCS.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.123)
- **Top Global Matches:** file_cluster_2: 6.123, file_cluster_11: 6.431, file_cluster_17: 7.94
- **Magnitude:** 38.64 | **LOC:** 2184 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDBNK1 JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_XFRFUN.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.123)
- **Top Global Matches:** file_cluster_2: 6.123, file_cluster_11: 6.43, file_cluster_17: 7.945
- **Magnitude:** 38.64 | **LOC:** 2179 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDXFRF JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_CRECUST.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.056)
- **Top Global Matches:** file_cluster_2: 6.056, file_cluster_11: 6.366, file_cluster_17: 7.887
- **Magnitude:** 31.42 | **LOC:** 1747 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (8.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDCREC JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_BNK1CCS.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.051)
- **Top Global Matches:** file_cluster_2: 6.051, file_cluster_11: 6.361, file_cluster_17: 7.884
- **Magnitude:** 31.04 | **LOC:** 1710 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDBNK1 JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_BANKDATA.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.021)
- **Top Global Matches:** file_cluster_2: 6.021, file_cluster_11: 6.315, file_cluster_17: 7.852
- **Magnitude:** 29.76 | **LOC:** 1586 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* //* PHASE 1: INFRASTRUCTURE PROVISIONING (IEFBR14) //* =============================================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.4)
    * *Intent:* //BLDBANK JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 4`
* *Defense:* Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.DATA.VSAM, HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_CREACC.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.035)
- **Top Global Matches:** file_cluster_2: 6.035, file_cluster_11: 6.346, file_cluster_17: 7.868
- **Magnitude:** 29.54 | **LOC:** 1609 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDCREA JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_BNK1UAC.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.007)
- **Top Global Matches:** file_cluster_2: 6.007, file_cluster_11: 6.317, file_cluster_17: 7.851
- **Magnitude:** 27.08 | **LOC:** 1458 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDBNK1 JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_BNK1CAC.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.985)
- **Top Global Matches:** file_cluster_2: 5.985, file_cluster_11: 6.296, file_cluster_17: 7.833
- **Magnitude:** 25.32 | **LOC:** 1351 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDBNK1 JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_BNKMENU.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.985)
- **Top Global Matches:** file_cluster_2: 5.985, file_cluster_11: 6.293, file_cluster_17: 7.839
- **Magnitude:** 24.78 | **LOC:** 1364 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDBNKM JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_BNK1TFN.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.969)
- **Top Global Matches:** file_cluster_2: 5.969, file_cluster_11: 6.279, file_cluster_17: 7.82
- **Magnitude:** 24.0 | **LOC:** 1277 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDBNK1 JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_BNK1DAC.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.962)
- **Top Global Matches:** file_cluster_2: 5.962, file_cluster_11: 6.272, file_cluster_17: 7.814
- **Magnitude:** 23.46 | **LOC:** 1246 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDBNK1 JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_BNK1CRA.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.955)
- **Top Global Matches:** file_cluster_2: 5.955, file_cluster_11: 6.264, file_cluster_17: 7.807
- **Magnitude:** 22.84 | **LOC:** 1219 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDBNK1 JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_INQACC.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.934)
- **Top Global Matches:** file_cluster_2: 5.934, file_cluster_11: 6.244, file_cluster_17: 7.789
- **Magnitude:** 21.38 | **LOC:** 1131 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDINQA JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_DELCUS.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.926)
- **Top Global Matches:** file_cluster_2: 5.926, file_cluster_11: 6.237, file_cluster_17: 7.781
- **Magnitude:** 20.9 | **LOC:** 1087 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDDELC JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_DBCRFUN.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.925)
- **Top Global Matches:** file_cluster_2: 5.925, file_cluster_11: 6.234, file_cluster_17: 7.784
- **Magnitude:** 20.82 | **LOC:** 1082 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDDBCR JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_INQACCCU.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.92)
- **Top Global Matches:** file_cluster_2: 5.92, file_cluster_11: 6.229, file_cluster_17: 7.781
- **Magnitude:** 20.4 | **LOC:** 1077 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDINQA JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_BNK1CCA.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.913)
- **Top Global Matches:** file_cluster_2: 5.913, file_cluster_11: 6.221, file_cluster_17: 7.773
- **Magnitude:** 19.92 | **LOC:** 1045 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDBNK1 JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_DELACC.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.882)
- **Top Global Matches:** file_cluster_2: 5.882, file_cluster_11: 6.191, file_cluster_17: 7.747
- **Magnitude:** 18.22 | **LOC:** 916 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDDELA JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_INQCUST.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.853)
- **Top Global Matches:** file_cluster_2: 5.853, file_cluster_11: 6.157, file_cluster_17: 7.724
- **Magnitude:** 16.32 | **LOC:** 829 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDINQC JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_UPDACC.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.755)
- **Top Global Matches:** file_cluster_2: 5.755, file_cluster_11: 6.044, file_cluster_17: 7.646
- **Magnitude:** 11.68 | **LOC:** 533 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDUPDA JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_UPDCUST.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.729)
- **Top Global Matches:** file_cluster_2: 5.729, file_cluster_11: 6.009, file_cluster_17: 7.621
- **Magnitude:** 10.38 | **LOC:** 483 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDUPDC JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_CRDTAGY1.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.673)
- **Top Global Matches:** file_cluster_2: 5.673, file_cluster_11: 5.919, file_cluster_17: 7.577
- **Magnitude:** 7.88 | **LOC:** 330 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDCRDT JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_CRDTAGY2.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.673)
- **Top Global Matches:** file_cluster_2: 5.673, file_cluster_11: 5.919, file_cluster_17: 7.577
- **Magnitude:** 7.88 | **LOC:** 330 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDCRDT JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_CRDTAGY3.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.673)
- **Top Global Matches:** file_cluster_2: 5.673, file_cluster_11: 5.919, file_cluster_17: 7.577
- **Magnitude:** 7.88 | **LOC:** 329 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDCRDT JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `BUILD_CRDTAGY4.jcl` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.674)
- **Top Global Matches:** file_cluster_2: 5.674, file_cluster_11: 5.919, file_cluster_17: 7.578
- **Magnitude:** 7.88 | **LOC:** 332 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 34.483; role: Isolated/Orphan
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `COMPILE` **(I/O & Config Routines)** (Impact: 1.5)
    * *Intent:* // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PASSWORD=CUL8TR //* ===========================...
  * `ALLOC` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* //BLDCRDT JOB (12345),'GITGALAXY COMPILER', // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1), // USER=HERC01,PAS...
**Contextual Mitigations & Amplifications:**
* *Amplified Leaks:* 1 instances
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 34.483
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` HERC01.LOADLIB
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `BUILD_GETSCODE.jcl` (JCL) | Magnitude: 3.9 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Security: Hard-Coded Secrets (sec_hardcoded_secrets: 51), Space Indentation (indent_spaces: 47), Variable Declarations (core_var_decl: 8), UPPER_CASE Names (design_upper_case: 8)
- `BUILD_GETCOMPY.jcl` (JCL) | Magnitude: 3.7 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Security: Hard-Coded Secrets (sec_hardcoded_secrets: 51), Space Indentation (indent_spaces: 37), Variable Declarations (core_var_decl: 8), UPPER_CASE Names (design_upper_case: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `BUILD_ABNDPROC.jcl` -> **Severity: 3448.3** (Blast Radius: 34.483 * Doc Risk: 100.0%)
- `BUILD_BANKDATA.jcl` -> **Severity: 3448.3** (Blast Radius: 34.483 * Doc Risk: 100.0%)
- `BUILD_BNK1CAC.jcl` -> **Severity: 3448.3** (Blast Radius: 34.483 * Doc Risk: 100.0%)
- `BUILD_BNK1CCA.jcl` -> **Severity: 3448.3** (Blast Radius: 34.483 * Doc Risk: 100.0%)
- `BUILD_BNK1CCS.jcl` -> **Severity: 3448.3** (Blast Radius: 34.483 * Doc Risk: 100.0%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `29` files carry mainframe facts -- `29` call sites, `30` dataset bindings, `0` record items.

### `BUILD_BANKDATA.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`, `VSAM→HERC01.DATA.VSAM`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.DATA.VSAM`, `HERC01.LOADLIB`

### `BUILD_ABNDPROC.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_BNK1CAC.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_BNK1CCA.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_BNK1CCS.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_BNK1CRA.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_BNK1DAC.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_BNK1DCS.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_BNK1TFN.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_BNK1UAC.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_BNKMENU.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_CRDTAGY1.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_CRDTAGY2.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_CRDTAGY3.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_CRDTAGY4.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_CRDTAGY5.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_CREACC.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_CRECUST.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_DBCRFUN.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

### `BUILD_DELACC.jcl` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `LOADLIB→HERC01.LOADLIB`
- **Job flow:** `ALLOC=IEFBR14` -> `COMPILE=PROC IGYWCL`; creates `HERC01.LOADLIB`

*(+9 more files with mainframe facts; full detail in `record_data`/`call_site_data`/`dataset_data`.)*

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: scheduler export (CA-7 / Control-M / TWS) (29 gaps).

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 58 call pairs -- scoped 0.0%, unique 0.0%, ambiguous 0.0%, external 100.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| jcl | 58 | 0.0% | 0.0% | 0.0% | 100.0% |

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
