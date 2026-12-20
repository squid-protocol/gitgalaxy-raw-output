# ARCHITECTURAL_BRIEF: Db2-zOS-samples
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/IBM/Db2-zOS-samples.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 10 analyzed artifact(s), 211 LOC.
- **Load-bearing artifact:** `PerformanceValidation_for_Db2-for-z-OS/MAINTAINERS.md` -- 1 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` -- pulls in 23 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` at magnitude 19.28 (structural weight, not risk).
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
| Total Artifacts | 87 |
| Analyzed Artifacts (Scanned) | 10 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 77 |
| Total LOC | 211 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 11.5% |
| Dominant Lang | JCL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.0 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.0 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 0 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| MARKDOWN | 5 | 0 | 50.0% |
| PLAINTEXT | 3 | 0 | 30.0% |
| JCL | 2 | 211 | 20.0% |

## 4.1 SOURCE ENCODINGS
All 10 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 80%, Large Core Modules 10%, State Mutators Files 10%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 2 | 20.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 8 | 80.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 77*

**Composition by Extension & Reason:**
- `.png`: 25x Excluded (Explicitly Denied Extension: '.png')
- `.xmit`: 12x Excluded (Unsupported Extension: '.XMIT')
- `.txt`: 9x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (ignored directory: Docs)
- `.csv`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.html`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.trs`: 5x Excluded (Unsupported Extension: '.TRS')
- `.xml`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.pdf`: 2x Excluded (Explicitly Denied Extension: '.pdf')
- `.docx`: 1x Excluded (Explicitly Denied Extension: '.docx')
- `.parameters`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.md`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.jar`: 1x Excluded (Explicitly Denied Extension: '.jar')
- `.bat`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 53.2 | 26.6 | 26.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 2.4 | 2.4 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 2.8 | 1.4 | 1.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 0 | 0 | 0 | - |
| cleanup | 38 | 2 | 17 | `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` |
| guards | 0 | 0 | 0 | - |
| danger | 1 | 1 | 0 | `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` |
| concurrency | 39 | 2 | 17 | `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` |
| connectivity | 1 | 1 | 0 | `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` |
| io | 66 | 2 | 32 | `PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 4 | 2 | 2 | `PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL` |
| tests | 0 | 0 | 0 | - |
| docs | 0 | 0 | 0 | - |
| debt | 0 | 0 | 0 | - |
| mutation | 174 | 2 | 69 | `PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL` |
| dead_code | 0 | 0 | 0 | - |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL` (Hits: 34)
- `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` (Hits: 32)
- `PerformanceValidation_for_Db2-for-z-OS/CONTRIBUTING.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **MAINTAINERS.md** (`PerformanceValidation_for_Db2-for-z-OS/MAINTAINERS.md`) — 1 inbound connections
2. **CONTRIBUTING.md** (`PerformanceValidation_for_Db2-for-z-OS/CONTRIBUTING.md`) — 0 inbound connections
3. **README.md** (`PerformanceValidation_for_Db2-for-z-OS/Files/README.md`) — 0 inbound connections
4. **README.md** (`PerformanceValidation_for_Db2-for-z-OS/README.md`) — 0 inbound connections
5. **README.md** (`README.md`) — 0 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **UNPAK.JCL** (`PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL`) — 23 outbound dependencies
2. **GLWDEFDS.JCL** (`PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL`) — 17 outbound dependencies
3. **CONTRIBUTING.md** (`PerformanceValidation_for_Db2-for-z-OS/CONTRIBUTING.md`) — 1 outbound dependencies
4. **README.md** (`PerformanceValidation_for_Db2-for-z-OS/Files/README.md`) — 0 outbound dependencies
5. **MAINTAINERS.md** (`PerformanceValidation_for_Db2-for-z-OS/MAINTAINERS.md`) — 0 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `DEFINE` **(I/O & Config Routines)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL`) -> Impact: **4.5** | LOC: 70
  * *Intent:* // UNIT=SYSDA,SPACE=(TRK,0),DISP=(MOD,DELETE,DELETE) //GLWTDPT DD DSN=DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT.TRS, // UNIT=SYSDA,SPACE=(TRK,0),DISP=(MOD,DELE...
- `DELETE` **(I/O & Config Routines)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL`) -> Impact: **2.8** | LOC: 35
  * *Intent:* //************************************************************* //* PROPERTY OF IBM //* (C) COPYRIGHT 2005 IBM CORP. ALL RIGHTS RESERVED. //* //* CHAN...
- `DELETE` **(I/O & Config Routines)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL`) -> Impact: **2.7** | LOC: 34
  * *Intent:* //SYSPRINT DD SYSOUT=* //INFILE DD DISP=SHR,DSN=&DS..TRS //OUTFILE DD DISP=(OLD,CATLG),DSN=&DS // PEND //* // EXEC TERSE,DS=DB2DRDA.SGLWDATA.GLWLD5K.G...
- `RECEIVE` **(I/O & Config Routines)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL`) -> Impact: **2.5** | LOC: 29
  * *Intent:* //GLWINST JOB (99999),'GLWRECVE',NOTIFY=NDDAO, // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1),REGION=0M //******************************************************...
- `DEFINE` **(I/O & Config Routines)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL`) -> Impact: **2.2** | LOC: 23
  * *Intent:* //************************************************************* //DELETE EXEC PGM=IEFBR14 //GLWTDPT DD DSN=DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT, // UNIT=S...
- `PACK` **(Parameter Forwarders)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL`) -> Impact: **1.7** | LOC: 5
  * *Intent:* // DCB=(DSORG=PS,LRECL=111,BLKSIZE=27998,RECFM=VB), // UNIT=SYSDA,SPACE=(CYL,(54,1)),DISP=(NEW,CATLG,DELETE) //GLWTPJA DD DSN=DB2DRDA.SGLWDATA.GLWLD5K...
- `DELETE` **(Interface Declarations)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL`) -> Impact: **1.6** | LOC: 11
  * *Intent:* //************************************************************* //* DELETE AND DEFINE THE DB2 LOAD FILES //*******************************************...
- `Unknown_Block` **(State Mutators)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL`) -> Impact: **1.1** | LOC: 1
  * *Intent:* // DCB=(DSORG=PS,LRECL=1144,BLKSIZE=27998,RECFM=VB), // UNIT=SYSDA,SPACE=(CYL,(11,1)),DISP=(NEW,CATLG,DELETE) //**************************************...
- `Unknown_Block` **(State Mutators)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL`) -> Impact: **1.1** | LOC: 1
  * *Intent:* // UNIT=SYSDA,SPACE=(CYL,(11,1)),DISP=(NEW,CATLG,DELETE) //************************************************************* //* UNPACK THE .TRS FILES INT...
- `Unknown_Block` **(State Mutators)** (@ `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL`) -> Impact: **1.1** | LOC: 1
  * *Intent:* //************************************************************* //* UNPACK THE .TRS FILES INTO THE DB2 LOAD FILES //* NOTE THAT THE TRS FILES HAVE THE...

*Function archetypes referenced above:*
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Interface Declarations**: signature/entry function exposing API with minimal logic
  * **Parameter Forwarders**: thin, many-argument glue that forwards to other code
  * **State Mutators**: general-purpose function that reassigns or mutates state

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `PerformanceValidation_for_Db2-for-z-OS/Files` | 6 | 33.74 | 0.0% | 0.0% |
| `PerformanceValidation_for_Db2-for-z-OS` | 3 | 5.7 | 0.0% | 0.0% |
| `__monolith__` | 1 | 1.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `41` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 8.035)
- **Top Global Matches:** file_cluster_11: 8.035, file_cluster_2: 8.388, file_cluster_15: 8.436
- **Magnitude:** 19.28 | **LOC:** 131 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **23**; blast radius 92.166; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (2.8%), Test Surface (formerly Verification) (2.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DELETE` **(I/O & Config Routines)** (Impact: 2.7)
    * *Intent:* //SYSPRINT DD SYSOUT=* //INFILE DD DISP=SHR,DSN=&DS..TRS //OUTFILE DD DISP=(OLD,CATLG),DSN=&DS // PE...
  * `RECEIVE` **(I/O & Config Routines)** (Impact: 2.5)
    * *Intent:* //GLWINST JOB (99999),'GLWRECVE',NOTIFY=NDDAO, // CLASS=A,MSGCLASS=A,MSGLEVEL=(1,1),REGION=0M //****...
  * `DEFINE` **(I/O & Config Routines)** (Impact: 2.2)
    * *Intent:* //************************************************************* //DELETE EXEC PGM=IEFBR14 //GLWTDPT ...
  * `PACK` **(Parameter Forwarders)** (Impact: 1.7)
    * *Intent:* // DCB=(DSORG=PS,LRECL=111,BLKSIZE=27998,RECFM=VB), // UNIT=SYSDA,SPACE=(CYL,(54,1)),DISP=(NEW,CATLG...
  * `DELETE` **(Interface Declarations)** (Impact: 1.6)
    * *Intent:* //************************************************************* //* DELETE AND DEFINE THE DB2 LOAD F...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 1`
* *Defense:* Locks & Synchronization `sync_locks: 22`, Resource Cleanup (close/free/dispose) `cleanup: 21`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 92.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` &DS, &DS..TRS, DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT, DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT.TRS, DB2DRDA.SGLWDATA.GLWLD5K.GLWTEMP, DB2DRDA.SGLWDATA.GLWLD5K.GLWTEMP.TRS, DB2DRDA.SGLWDATA.GLWLD5K.GLWTEPA, DB2DRDA.SGLWDATA.GLWLD5K.GLWTEPA.TRS...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL` (JCL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 7.111)
- **Top Global Matches:** file_cluster_2: 7.111, file_cluster_17: 8.526, file_cluster_15: 8.583
- **Magnitude:** 9.44 | **LOC:** 125 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 92.166; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DEFINE` **(I/O & Config Routines)** (Impact: 4.5)
    * *Intent:* // UNIT=SYSDA,SPACE=(TRK,0),DISP=(MOD,DELETE,DELETE) //GLWTDPT DD DSN=DB2DRDA.SGLWDATA.GLWLD5K.GLWTD...
  * `DELETE` **(I/O & Config Routines)** (Impact: 2.8)
    * *Intent:* //************************************************************* //* PROPERTY OF IBM //* (C) COPYRIGH...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 34`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 34`
* *Defense:* Locks & Synchronization `sync_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 92.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` DB2DRDA.SGLWCFG.XMIT, DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT.TRS, DB2DRDA.SGLWDATA.GLWLD5K.GLWTEMP.TRS, DB2DRDA.SGLWDATA.GLWLD5K.GLWTEPA.TRS, DB2DRDA.SGLWDATA.GLWLD5K.GLWTPJA.TRS, DB2DRDA.SGLWDATA.GLWLD5K.GLWTPRJ.TRS, DB2DRDA.SGLWDBRM.XMIT, DB2DRDA.SGLWEXEC.XMIT...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `PerformanceValidation_for_Db2-for-z-OS/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 3.0 | **LOC:** 150 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 92.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `PerformanceValidation_for_Db2-for-z-OS/Files/README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 2.02 | **LOC:** 101 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 92.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `PerformanceValidation_for_Db2-for-z-OS/CONTRIBUTING.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.7 | **LOC:** 85 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 92.166; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 92.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` MAINTAINERS.md
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `PerformanceValidation_for_Db2-for-z-OS/MAINTAINERS.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 4 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 170.507; role: Pure Producer (Foundation)
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 170.507
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.111111
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `README.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 12 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 92.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `PerformanceValidation_for_Db2-for-z-OS/Files/DEFINE.TXT` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 8 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 92.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `PerformanceValidation_for_Db2-for-z-OS/Files/UNPACK.TXT` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 9 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 92.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `PerformanceValidation_for_Db2-for-z-OS/Files/UPLOAD.TXT` (PLAINTEXT | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 1.0 | **LOC:** 27 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 92.166
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL` -> **Severity: 4608.3** (Blast Radius: 92.166 * Doc Risk: 50.0%)
- `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` -> **Severity: 4608.3** (Blast Radius: 92.166 * Doc Risk: 50.0%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `2` files carry mainframe facts -- `7` call sites, `62` dataset bindings, `0` record items.

### `PerformanceValidation_for_Db2-for-z-OS/Files/UNPAK.JCL` (JCL)
- **Calls:** `EXEC PGM IKJEFT01`, `EXEC PGM IEFBR14`, `EXEC PGM TRSMAIN`
- **Datasets:** `GLWTDPT→DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT`, `GLWTEMP→DB2DRDA.SGLWDATA.GLWLD5K.GLWTEMP`, `GLWTEPA→DB2DRDA.SGLWDATA.GLWLD5K.GLWTEPA`, `GLWTPJA→DB2DRDA.SGLWDATA.GLWLD5K.GLWTPJA`, `GLWTPRJ→DB2DRDA.SGLWDATA.GLWLD5K.GLWTPRJ`, `GLWTDPT→DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT`, `GLWTEMP→DB2DRDA.SGLWDATA.GLWLD5K.GLWTEMP`, `GLWTEPA→DB2DRDA.SGLWDATA.GLWLD5K.GLWTEPA`, `GLWTPJA→DB2DRDA.SGLWDATA.GLWLD5K.GLWTPJA`, `GLWTPRJ→DB2DRDA.SGLWDATA.GLWLD5K.GLWTPRJ`, `INFILE→&DS..TRS`, `OUTFILE→&DS` … (+16)
- **Job flow:** `RECEIVE=IKJEFT01` -> `DELETE=IEFBR14` -> `DEFINE=IEFBR14` -> `?=PROC TERSE` -> `?=PROC TERSE` -> `?=PROC TERSE` -> `?=PROC TERSE` -> `?=PROC TERSE` -> `DELETE=IEFBR14`; creates `DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT.TRS`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTEMP`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTEMP.TRS`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTEPA`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTEPA.TRS`

### `PerformanceValidation_for_Db2-for-z-OS/Files/GLWDEFDS.JCL` (JCL)
- **Calls:** `EXEC PGM IEFBR14`
- **Datasets:** `GLWCFG→DB2DRDA.SGLWCFG.XMIT`, `GLWSAMP→DB2DRDA.SGLWSAMP.XMIT`, `GLWPRTD→DB2DRDA.SGLWPRTD.XMIT`, `GLWDBRM→DB2DRDA.SGLWDBRM.XMIT`, `GLWEXEC→DB2DRDA.SGLWEXEC.XMIT`, `GLWLOAD→DB2DRDA.SGLWLOAD.XMIT`, `GLWMLIB→DB2DRDA.SGLWMLIB.XMIT`, `GLWPLIB→DB2DRDA.SGLWPLIB.XMIT`, `GLWSLIB→DB2DRDA.SGLWSLIB.XMIT`, `GLWSRCC→DB2DRDA.SGLWSRCC.XMIT`, `GLWSRCN→DB2DRDA.SGLWSRCN.XMIT`, `GLWTABD→DB2DRDA.SGLWTABD.XMIT` … (+22)
- **Job flow:** `DELETE=IEFBR14` -> `DEFINE=IEFBR14`; creates `DB2DRDA.SGLWCFG.XMIT`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTDPT.TRS`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTEMP.TRS`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTEPA.TRS`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTPJA.TRS`, `DB2DRDA.SGLWDATA.GLWLD5K.GLWTPRJ.TRS`

- **Mainframe skeleton completeness:** 0% (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: scheduler export (CA-7 / Control-M / TWS) (2 gaps); application programs (source or load-module list) (1 gaps).

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 12 call pairs -- scoped 0.0%, unique 0.0%, ambiguous 0.0%, external 100.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| jcl | 12 | 0.0% | 0.0% | 0.0% | 100.0% |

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
