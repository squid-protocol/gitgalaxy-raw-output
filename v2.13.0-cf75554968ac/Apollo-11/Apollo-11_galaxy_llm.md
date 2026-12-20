# ARCHITECTURAL_BRIEF: Apollo-11
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/chrislgarry/Apollo-11` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 257 analyzed artifact(s), 80062 LOC.
- **Load-bearing artifact:** `Luminary099/INTER-BANK_COMMUNICATION.agc` -- 51 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `Comanche055/P32-P33_P72-P73.agc` -- pulls in 32 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `Comanche055/PINBALL_GAME_BUTTONS_AND_LIGHTS.agc` at magnitude 1597.82 (structural weight, not risk).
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
| Total Artifacts | 262 |
| Analyzed Artifacts (Scanned) | 257 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 5 |
| Total LOC | 80062 |
| Volatility Index | 0.004 |
| % Scanned of codebase = | 98.1% |
| Dominant Lang | AGC_ASSEMBLY |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.505 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.243 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 40.7% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.3581 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 8 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| AGC_ASSEMBLY | 174 | 80029 | 67.7% |
| MARKDOWN | 79 | 0 | 30.7% |
| YAML | 3 | 33 | 1.2% |
| PLAINTEXT | 1 | 0 | 0.4% |

## 4.1 SOURCE ENCODINGS
All 257 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 35%, Large Core Modules (3) 20%, Large Core Modules 16%, Interface Declarations Files 13%, Declarative / Non-Code 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 177 | 68.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 80 | 31.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 5*

**Composition by Extension & Reason:**
- `no_extension`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.yml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.lockb`: 1x Excluded (Unsupported Extension: '.lockb')
- `.agc`: 1x Zero-Density Threshold (LOC: 89, Signals: 0)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 62.1 | 25.8 | 25.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 72.6 | 52.4 | 57.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 28.0 | 16.8 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 31.3 | 2.4 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 48.7 | 3.0 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 34.0 | 13.8 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 79.5 | 99.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 12.7 | 1.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 50.0 | 36.3 | 43.4 | 50.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2917 | 79 | 7 | `Comanche055/ERASABLE_ASSIGNMENTS.agc` |
| cleanup | 360 | 79 | 3 | `Luminary099/P20-P25.agc` |
| guards | 533 | 77 | 6 | `Luminary099/P20-P25.agc` |
| danger | 347 | 71 | 4 | `Luminary099/P20-P25.agc` |
| concurrency | 1409 | 112 | 15 | `Luminary099/P20-P25.agc` |
| connectivity | 3310 | 173 | 11 | `Comanche055/ERASABLE_ASSIGNMENTS.agc` |
| io | 431 | 78 | 5 | `Luminary099/P51-P53.agc` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 0 | 0 | 0 | - |
| events | 250 | 76 | 3 | `Comanche055/P40-P47.agc` |
| tests | 36 | 16 | 0 | `Comanche055/AGC_BLOCK_TWO_SELF-CHECK.agc` |
| docs | 4679 | 175 | 48 | `Luminary099/P20-P25.agc` |
| debt | 200 | 16 | 0 | `Comanche055/ASSEMBLY_AND_OPERATION_INFORMATION.agc` |
| mutation | 11896 | 167 | 106 | `Luminary099/INTERPRETER.agc` |
| dead_code | 750 | 144 | 9 | `Comanche055/DISPLAY_INTERFACE_ROUTINES.agc` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 3704 | 89 | 41 | `Comanche055/CONIC_SUBROUTINES.agc` |
| ui | 22 | 5 | 0 | `Comanche055/PINBALL_GAME_BUTTONS_AND_LIGHTS.agc` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Luminary099/P51-P53.agc` (Hits: 21)
- `Comanche055/P61-P67.agc` (Hits: 20)
- `Luminary099/EXTENDED_VERBS.agc` (Hits: 19)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **INTER-BANK_COMMUNICATION.agc** (`Luminary099/INTER-BANK_COMMUNICATION.agc`) — 51 inbound connections
2. **INTER-BANK_COMMUNICATION.agc** (`Comanche055/INTER-BANK_COMMUNICATION.agc`) — 46 inbound connections
3. **INTERPRETER.agc** (`Luminary099/INTERPRETER.agc`) — 45 inbound connections
4. **INTERPRETER.agc** (`Comanche055/INTERPRETER.agc`) — 38 inbound connections
5. **EXECUTIVE.agc** (`Luminary099/EXECUTIVE.agc`) — 36 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **P32-P33_P72-P73.agc** (`Comanche055/P32-P33_P72-P73.agc`) — 32 outbound dependencies
2. **PINBALL_GAME_BUTTONS_AND_LIGHTS.agc** (`Comanche055/PINBALL_GAME_BUTTONS_AND_LIGHTS.agc`) — 29 outbound dependencies
3. **PINBALL_GAME_BUTTONS_AND_LIGHTS.agc** (`Luminary099/PINBALL_GAME_BUTTONS_AND_LIGHTS.agc`) — 29 outbound dependencies
4. **CONTROLLED_CONSTANTS.agc** (`Luminary099/CONTROLLED_CONSTANTS.agc`) — 26 outbound dependencies
5. **P20-P25.agc** (`Comanche055/P20-P25.agc`) — 23 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `JETSLECT` **(Many-Argument Workhorses)** (@ `Comanche055/JET_SELECTION_LOGIC.agc`) -> Impact: **122.9** | LOC: 778
  * *Intent:* # EXAMINE CHANNEL 31 FOR TRANSLATION COMMANDS
- `DVOVSUB` **(Many-Argument Workhorses)** (@ `Luminary099/AOSTASK_AND_AOSJOB.agc`) -> Impact: **86.4** | LOC: 565
  * *Intent:* # THE DIVISOR FOR THIS ROUTINE MAY BE IN EITHER FIXED OR ERASABLE STORAGE. SIGN AGREEMENT IS # ASSUMED BETWEEN THE TWO HALVES OF THE DIVIDEND. (THIS I...
- `FINDVAC2` **(Many-Argument Workhorses)** (@ `Luminary099/EXECUTIVE.agc`) -> Impact: **77.5** | LOC: 309
- `FINDVAC2` **(Many-Argument Workhorses)** (@ `Comanche055/EXECUTIVE.agc`) -> Impact: **66.9** | LOC: 299
- `INTLZE` **(Many-Argument Workhorses)** (@ `Luminary099/LANDING_ANALOG_DISPLAYS.agc`) -> Impact: **63.4** | LOC: 348
- `ROLLDAP` **(Many-Argument Workhorses)** (@ `Comanche055/TVCROLLDAP.agc`) -> Impact: **62.9** | LOC: 358
- `MUNGRAV` **(Many-Argument Workhorses)** (@ `Luminary099/SERVICER.agc`) -> Impact: **50.0** | LOC: 319
- `GENSCR` **(Many-Argument Workhorses)** (@ `Comanche055/INTERPRETER.agc`) -> Impact: **46.0** | LOC: 228
  * *Intent:* # Page 1160 # PROCESS SR AND SRR FOR SCALARS.
- `MINRTN` **(Many-Argument Workhorses)** (@ `Luminary099/Q_R-AXIS_RCS_AUTOPILOT.agc`) -> Impact: **43.3** | LOC: 173
- `CHKVISFZ` **(Many-Argument Workhorses)** (@ `Luminary099/P-AXIS_RCS_AUTOPILOT.agc`) -> Impact: **43.0** | LOC: 236
  * *Intent:* # Y-X TRANSLATION # # INPUT: BITS 9-12 OF CH31 (FROM TRANSLATION CONTROLLER) # # OUTPUT: NEXTP # # NEXTP IS THE CHANNEL 6 CODE OF JETS FOR THE DESIRED...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `Luminary099` | 90 | 19211.44 | 26.99% | 27.08% |
| `Comanche055` | 86 | 18189.74 | 24.76% | 29.33% |
| `Translations` | 69 | 219.42 | 0.0% | 0.0% |
| `.github/workflows` | 2 | 31.54 | 0.0% | 0.0% |
| `.github` | 2 | 14.12 | 0.0% | 0.0% |
| `__monolith__` | 4 | 8.58 | 0.0% | 0.0% |
| `.github/ISSUE_TEMPLATE` | 4 | 4.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `Comanche055/ASSEMBLY_AND_OPERATION_INFORMATION.agc` -> **100.0%** Exposure
- `Luminary099/ASSEMBLY_AND_OPERATION_INFORMATION.agc` -> **100.0%** Exposure
- `Comanche055/TVCSTROKETEST.agc` -> **99.9996%** Exposure
- `Comanche055/INTER-BANK_COMMUNICATION.agc` -> **99.9991%** Exposure
- `Luminary099/INTER-BANK_COMMUNICATION.agc` -> **99.9991%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Comanche055/AUTOMATIC_MANEUVERS.agc` -> **100.0%** Exposure
- `Comanche055/CM_ENTRY_DIGITAL_AUTOPILOT.agc` -> **100.0%** Exposure
- `Comanche055/DOWN-TELEMETRY_PROGRAM.agc` -> **100.0%** Exposure
- `Comanche055/EXECUTIVE.agc` -> **100.0%** Exposure
- `Comanche055/INTER-BANK_COMMUNICATION.agc` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Comanche055/DISPLAY_INTERFACE_ROUTINES.agc` -> **22** Orphaned Functions | **0** Duplicates
- `Luminary099/DISPLAY_INTERFACE_ROUTINES.agc` -> **22** Orphaned Functions | **0** Duplicates
- `Comanche055/P20-P25.agc` -> **17** Orphaned Functions | **0** Duplicates
- `Comanche055/IMU_CALIBRATION_AND_ALIGNMENT.agc` -> **16** Orphaned Functions | **0** Duplicates
- `Comanche055/P40-P47.agc` -> **16** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `731` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `Comanche055/PINBALL_GAME_BUTTONS_AND_LIGHTS.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *THE KEYBOARD AND DISPLAY SYSTEM PROGRAM OPERATES UNDER EXECUTIVE CONTROL AND PROCESSES INFORMATION EXCHANGED BETWEEN THE AGC AND THE COMPUTER OPERATOR. THE INPUTS TO THE PROGRAM ARE FROM THE KEYBOARD, FROM INTERNAL PROGRAM, AND FROM THE UPLINK.*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.78)
- **Top Global Matches:** file_cluster_15: 5.78, file_cluster_11: 5.876, file_cluster_12: 7.604
- **Magnitude:** 1597.82 | **LOC:** 3810 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **29**; blast radius 5.532; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (88.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.1%)
- **Documentation Coverage:** 44.4606% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ENTER` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* # END OF STANDARD LEAD INS.
  * `M/SOUT` **(Compute Cores)** (Impact: 8.0)
  * `NUM` **(Compute Cores)** (Impact: 7.2)
  * `ABCLOAD` **(Compute Cores)** (Impact: 6.9)
  * `DSPIN1` **(Defensive Guards)** (Impact: 6.9)
    * *Intent:* # +1 INTO COUNT FOR LEFT (SIGN LEFT ALONE) # +3 INTO COUNT FOR LEFT (TO BLANK SIGN)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 185 instances
* *Async & Concurrency (weighted view):* 160
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 819
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 1801`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 242`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 449`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 35`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 96`, Test Assertions `test: 4`, Locks & Synchronization `sync_locks: 23`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.532
  * `Betweenness (structural):` 0.006539 | `Closeness (structural):` 0.090904
  * `Imports (Out-Degree: 8):` BLANKCON, COUNT, DOPROC, DSP2BIT, ENDALM, ENDBLFF, ENDBSUB1, ENDDPDEC...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `Luminary099/PINBALL_GAME_BUTTONS_AND_LIGHTS.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *THE KEYBOARD AND DISPLAY SYSTEM PROGRAM OPERATES UNDER EXECUTIVE CONTROL AND PROCESSES INFORMATION EXCHANGED BETWEEN THE AGC AND THE COMPUTER OPERATOR. THE INPUTS TO THE PROGRAM ARE FROM THE KEYBOARD, FROM INTERNAL PROGRAM, AND FROM THE UPLINK.*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.822)
- **Top Global Matches:** file_cluster_15: 5.822, file_cluster_11: 5.855, file_cluster_12: 7.626
- **Magnitude:** 1596.7 | **LOC:** 3799 | **CtrlFlow:** 4.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **29**; blast radius 6.181; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (87.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.0%)
- **Documentation Coverage:** 43.913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ENTER` **(Compute Cores)** (Impact: 8.1)
    * *Intent:* # END OF STANDARD LEAD INS.
  * `M/SOUT` **(Compute Cores)** (Impact: 8.0)
  * `NUM` **(Compute Cores)** (Impact: 7.2)
  * `ABCLOAD` **(Compute Cores)** (Impact: 6.9)
  * `DSPIN1` **(Defensive Guards)** (Impact: 6.9)
    * *Intent:* # Page 445 # +1 INTO COUNT FOR LEFT (SIGN LEFT ALONE) # +3 INTO COUNT FOR LEFT (TO BLANK SIGN)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 184 instances
* *Async & Concurrency (weighted view):* 160
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 818
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 119`, Structural Keywords (return/def/void/export) `structural_boundaries: 1797`, Calls & Signatures With Arguments `args: 128`, Function Declarations `func_start: 243`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 450`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 35`, Imports & Includes `import: 28`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 95`, Test Assertions `test: 4`, Locks & Synchronization `sync_locks: 25`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.181
  * `Betweenness (structural):` 0.008451 | `Closeness (structural):` 0.102146
  * `Imports (Out-Degree: 8):` BLANKCON, COUNT, DOPROC, DSP2BIT, ENDALM, ENDBLFF, ENDBSUB1, ENDDPDEC...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `Luminary099/P20-P25.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *MOD NO -- 2 BY P. VOLANTE*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.449)
- **Top Global Matches:** file_cluster_15: 6.449, file_cluster_11: 6.906, file_cluster_12: 7.785
- **Magnitude:** 1544.14 | **LOC:** 5183 | **CtrlFlow:** 4.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **18**; blast radius 4.953; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Concurrency Surface (formerly Concurrency) (89.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.0%)
- **Documentation Coverage:** 43.4783% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `R29DODES` **(Many-Argument Workhorses)** (Impact: 28.9)
  * `LSR22.3` **(I/O & Config Routines)** (Impact: 28.0)
  * `DODES` **(Compute Cores)** (Impact: 25.6)
    * *Intent:* # # SUBROUTINES CALLED: # # READCDUS, SMNB, CDULOGIC, MAGSUB, RROUT # Page 548 # # JOBS OR TASKS INI...
  * `LRS24.1` **(Compute Cores)** (Impact: 14.3)
  * `R77CHECK` **(Compute Cores)** (Impact: 13.2)
    * *Intent:* # R77 MUST IGNORE DATA FAILS SO AS NOT TO DISTURB THE ASTRONAUT.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Race Conditions:* 33 instances
* *Amplified Cascading Flux:* 156 instances
* *Async & Concurrency (weighted view):* 244
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 648
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 151`, Structural Keywords (return/def/void/export) `structural_boundaries: 1591`, Calls & Signatures With Arguments `args: 144`, Function Declarations `func_start: 146`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 336`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 79`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 239`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 44`, Resource Cleanup (close/free/dispose) `cleanup: 37`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.953
  * `Betweenness (structural):` 0.006803 | `Closeness (structural):` 0.094929
  * `Imports (Out-Degree: 23):` COUNT, EBANK, F2DPS, FFTAG5, FFTAG6, LRS22, P20S, P20S1...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `Luminary099/INTERPRETER.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *Part of the source code for Luminary 1A build 099. It is part of the source code for the Lunar Module's (LM) Apollo Guidance Computer (AGC), for Apollo 11.*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.142)
- **Top Global Matches:** file_cluster_15: 6.142, file_cluster_11: 6.351, file_cluster_16: 8.007
- **Magnitude:** 1507.94 | **LOC:** 3076 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **45** in-repo importer(s); blast radius 21.088; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.0%), Complexity Load (formerly Cognitive Load) (49.4%)
- **Documentation Coverage:** 33.4694% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DDV/BDDV` **(Many-Argument Workhorses)** (Impact: 34.5)
    * *Intent:* # Page 1057 # SCALAR DIVISION INSTRUCTIONS, DDV AND BDDV, ARE EXECUTED HERE. AT THIS POINT, THE DIVI...
  * `DODLOAD*` **(Compute Cores)** (Impact: 29.4)
    * *Intent:* # Page 1006 # THE FOLLOWING ROUTINE PROCESSES INTERPRETIVE INDEXED ADDRESSES. AN INTERPRETER INDEX R...
  * `ROUND` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `SQRTSUB` **(Many-Argument Workhorses)** (Impact: 25.6)
    * *Intent:* # Page 1079 # DOUBLE PRECISION SQUARE ROOT ROUTINE. TAKE THE SQUARE ROOT OF THE TRIPLE PRECISION (MP...
  * `DANZIG` **(Compute Cores)** (Impact: 16.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 258 instances
* *State Mutation (weighted view):* 1023
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 1386`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 110`
* *Risk/State:* State Mutation `state_mutation: 507`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 102`, Locks & Synchronization `sync_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.088
  * `Betweenness (structural):` 0.002724 | `Closeness (structural):` 0.160247
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 45):` (Excluded from Brief to save tokens)

### `Comanche055/INTERPRETER.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *Part of the source code for Colossus 2A, AKA Comanche 055. It is part of the source code for the Command Module's (CM) Apollo Guidance Computer (AGC), for Apollo 11.*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.484)
- **Top Global Matches:** file_cluster_15: 6.484, file_cluster_11: 6.741, file_cluster_16: 8.242
- **Magnitude:** 1502.9 | **LOC:** 3064 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); blast radius 16.644; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.0%), Complexity Load (formerly Cognitive Load) (49.4%)
- **Documentation Coverage:** 33.2645% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GENSCR` **(Many-Argument Workhorses)** (Impact: 46.0)
    * *Intent:* # Page 1160 # PROCESS SR AND SRR FOR SCALARS.
  * `DODLOAD*` **(Compute Cores)** (Impact: 29.4)
    * *Intent:* # Page 1111 # THE FOLLOWING ROUTINE PROCESSES INTERPRETIVE INDEXED ADDRESSES. AN INTERPRETER INDEX R...
  * `ROUND` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `SQRTSUB` **(Many-Argument Workhorses)** (Impact: 25.5)
    * *Intent:* # Page 1184 # DOUBLE PRECISION SQUARE ROOT ROUTINE. TAKE THE SQUARE ROOT OF THE TRIPLE PRECISION (MP...
  * `DANZIG` **(Compute Cores)** (Impact: 16.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 257 instances
* *State Mutation (weighted view):* 1020
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 1385`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 107`
* *Risk/State:* State Mutation `state_mutation: 506`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 102`, Locks & Synchronization `sync_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.644
  * `Betweenness (structural):` 0.001914 | `Closeness (structural):` 0.141091
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `Comanche055/ERASABLE_ASSIGNMENTS.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *Part of the source code for Colossus 2A, AKA Comanche 055. It is part of the source code for the Command Module's (CM) Apollo Guidance Computer (AGC), for Apollo 11. AND CANNOT BE SHARED. TMP MEANS THAT THE REGISTER IS USED TEMPORARILY OR IS A SCRATCH REGISTER FOR THE ROUTINE TO WHICH IT IS ASSIGNED. THAT IS, IT NEED NOT BE SET PRIOR TO INVOCATION OF THE ROUTINE NOR DOES IT CONTAIN USEFUL OUTPUT TO ANOTHER ROUTINE. THUS Page 38 IT MAY BE SHARED WITH ANY OTHER ROUTINE WHICH IS NOT ACTIVE IN PARALLEL IN MEANS INPUT TO THE ROUTINE AND IT IS PROBABLY TEMPORARY FOR A HIGHER-LEVEL ROUTINE/PROGRAM. OUT MEANS OUTPUT FROM THE ROUTINE, PROBABLY TEMPORARY FOR A HIGHER-LEVEL ROUTINE/PROGRAM. Page 39 SPECIAL REGISTERS. L AND Q ARE BOTH CHANNELS AND REGISTERS ADJACENT TO FBANK AND BBANK FOR DXCH Z (DTCB...*
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.851)
- **Top Global Matches:** file_cluster_2: 5.851, file_cluster_17: 6.829, file_cluster_13: 7.542
- **Magnitude:** 1059.86 | **LOC:** 3786 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 376`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 1006`
* *Defense:* Documentation Blocks `doc: 96`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Luminary099/ERASABLE_ASSIGNMENTS.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *Part of the source code for Luminary 1A build 099. It is part of the source code for the Lunar Module's (LM) Apollo Guidance Computer (AGC), for Apollo 11. AND CANNOT BE SHARED. TMP MEANS THAT THE REGISTER IS USED TEMPORARILY OR IS A SCRATCH REGISTER FOR THE ROUTINE TO WHICH IT IS ASSIGNED. THAT IS, IT NEED NOT BE SET PRIOR TO INVOCATION OF THE ROUTINE NOR DOES IT CONTAIN USEFUL OUTPUT TO ANOTHER ROUTINE. THUS Page 91 IT MAY BE SHARED WITHANY OTHER ROUTINE WHICH IS NOT ACTIVE IN PARALLEL IN MEANS INPUT TO THE ROUTINE AND IT IS PROBABLY TEMPORARY FOR A HIGHER-LEVEL ROUTINE/PROGRAM. OUT MEANS OUTPUT FROM THE ROUTINE, PROBABLY TEMPORARY FOR A HIGHER-LEVEL ROUTINE/PROGRAM. Page 92 SPECIAL REGISTERS. L AND Q ARE BOTH CHANNELS AND REGISTERS ADJACENT TO FBANK AND BBANK FOR DXCH Z (DTCB) AND DXCH ...*
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.115)
- **Top Global Matches:** file_cluster_2: 6.115, file_cluster_17: 6.969, file_cluster_13: 7.66
- **Magnitude:** 873.44 | **LOC:** 2636 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (17.1%), Dead Code Surface (formerly Dead Code) (5.1%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 463`
* *Risk/State:* Commented-Out Code `dead_code: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 827`
* *Defense:* Documentation Blocks `doc: 68`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.626
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Comanche055/P20-P25.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *MOD NO -- 1 MOD BY -- N. BRODEUR*
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.369)
- **Top Global Matches:** file_cluster_11: 6.369, file_cluster_15: 6.587, file_cluster_2: 7.807
- **Magnitude:** 824.36 | **LOC:** 3530 | **CtrlFlow:** 2.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **23**; blast radius 2.108; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.7%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (72.6%), Guard Balance (formerly Safety Score) (55.5%)
- **Documentation Coverage:** 44.0625% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `R22` **(I/O & Config Routines)** (Impact: 20.5)
  * `S22.1` **(I/O & Config Routines)** (Impact: 19.3)
  * `P23.152` **(I/O & Config Routines)** (Impact: 12.9)
  * `S22BOX12` **(I/O & Config Routines)** (Impact: 10.5)
  * `9DWTO6DW` **(I/O & Config Routines)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 19 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 121
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 356
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 839`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 85`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 250`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 26`, Imports & Includes `import: 20`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 121`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.108
  * `Betweenness (structural):` 0.002615 | `Closeness (structural):` 0.059147
  * `Imports (Out-Degree: 22):` COUNT, DP1MIN, EBANK, ENDPINS1, FFTAG2, LDPLANET, LOWMEMRY, P20S...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Comanche055/P40-P47.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *IS THIS AN EXTERNAL DELTA V BURN NO CSTEER = ECSTEER YES CSTEER = ZERO SET UP THRUST FOR P40 20,000 LBS P41 ENTERS HERE ORIGINAL TIG MAY BE SLIPPED BY P40S/SV SET ORIGINAL TIME OF IGNITION FOR S40.9 IMU STATUS CHECK COMPUTE VGTIG,UT COMPUTE PREFERRED ATTITUDE NARROW DEADBAND FOR MANEUVER (EBANK6) ATTITUDE MANEUVER FOR UPDATEVG ALLOW CLOCKTASK P41 INITIALIZE FOR CLOCKTASK WHICH IS CALLED Page 685 BELOW FOR R2 SET FOR UPDATEVG AND TEST FOR STEERING AFTER AVERAGE G (4.1 PROTECTION) V34 V33 SET MRKRTEMP FOR GIMBAL TRIM (-1) ENTRY FROM TST,TRIM SET CNTR +0 FOR RESTART LOGIC IN S40.6 +0 SAYS NORMAL ENTRY +1 (PRE40.6) SAYS RESTART ENTRY TEST TO FIND TIME TO WAIT FOR GIMBAL TEST PLUS, DELAY FOR 18 SECONDS HOLE DELAY FOR TRIM ONLY TASK 6.2 = PRE40.6(-0CS), CLOKTASK(100CS) 4.23 = P40S/SV (PRIO12) P4...*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.913)
- **Top Global Matches:** file_cluster_15: 6.913, file_cluster_12: 7.278, file_cluster_11: 7.701
- **Magnitude:** 781.24 | **LOC:** 2430 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **17**; blast radius 3.368; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (97.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.4%)
- **Documentation Coverage:** 41.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `S41.2` **(Compute Cores)** (Impact: 20.5)
  * `S40.8` **(Compute Cores)** (Impact: 14.5)
  * `S40.13` **(Many-Argument Workhorses)** (Impact: 10.0)
  * `CLOKTASK` **(Compute Cores)** (Impact: 9.2)
  * `S40.6` **(Compute Cores)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 38 instances
* *Amplified Cascading Flux:* 48 instances
* *Async & Concurrency (weighted view):* 246
* *State Mutation (weighted view):* 271
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 764`, Calls & Signatures With Arguments `args: 98`, Function Declarations `func_start: 68`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 175`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 12`, Async & Concurrency `concurrency: 56`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 82`, Locks & Synchronization `sync_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.368
  * `Betweenness (structural):` 0.011402 | `Closeness (structural):` 0.084129
  * `Imports (Out-Degree: 20):` COUNT, DAPFIG, DAPS3, DAPS6, DAPS7, DEC409, EBANK, EXTVBS...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Luminary099/SERVICER.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *SUBROUTINE TO READ PIPA COUNTERS, TRYING TO BE VERY CAREFUL SO THAT WILL BE RESTARTABLE. PIPA READINGS ARE STORED IN THE VECTOR DELV. THE HIGH ORDER PART OF EACH COMPONENT CONTAINS THE PIPA READING, RESTARTS BEGIN AT REREADAC.*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.736)
- **Top Global Matches:** file_cluster_15: 6.736, file_cluster_11: 7.658, file_cluster_4: 8.139
- **Magnitude:** 700.66 | **LOC:** 1716 | **CtrlFlow:** 5.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **11**; blast radius 20.44; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (96.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.6%)
- **Documentation Coverage:** 43.4426% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MUNGRAV` **(Many-Argument Workhorses)** (Impact: 50.0)
  * `MUNRETRN` **(Many-Argument Workhorses)** (Impact: 30.6)
    * *Intent:* # Page 874 # MUNRETRN IS THE RETURN LOC FROM SPECIAL AVE G ROUTINE (MUNRVG)
  * `GETABVAL` **(Many-Argument Workhorses)** (Impact: 30.1)
  * `QUIKFAZ5` **(Compute Cores)** (Impact: 12.8)
  * `REREADAC` **(Compute Cores)** (Impact: 10.5)
    * *Intent:* # Page 871
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 78 instances
* *Async & Concurrency (weighted view):* 99
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 347
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 671`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 191`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 24`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 47`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 20.44
  * `Betweenness (structural):` 0.015917 | `Closeness (structural):` 0.111254
  * `Imports (Out-Degree: 17):` COUNT, EBANK, NORMLIZ, R10, R12STUFF, SERV, SERV1, SERV2...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `Comanche055/CM_ENTRY_DIGITAL_AUTOPILOT.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *Part of the source code for Colossus 2A, AKA Comanche 055. It is part of the source code for the Command Module's (CM) Apollo Guidance Computer (AGC), for Apollo 11.*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.018)
- **Top Global Matches:** file_cluster_15: 6.018, file_cluster_11: 6.63, file_cluster_12: 6.733
- **Magnitude:** 623.24 | **LOC:** 1274 | **CtrlFlow:** 6.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.868; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (81.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.4%)
- **Documentation Coverage:** 44.186% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GETON2` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `CM/RCS` **(Many-Argument Workhorses)** (Impact: 29.2)
    * *Intent:* # CLEAR JETAG BEFORE TIMETST. SET TO +0 TO SHOW # ROLL DAP CALLED. IN EVENT OF RESTART, BODYRATE # M...
  * `EXDAP1` **(Compute Cores)** (Impact: 13.6)
  * `2D/SDZ` **(Compute Cores)** (Impact: 11.6)
  * `ATTRATES` **(Compute Cores)** (Impact: 9.3)
    * *Intent:* # Page 1073 # CALCULATE BODY ATTITUDE RATES AND INTEGRATE TO OBTAIN ATTITUDE ANGLES. # # CB PHIDOT T...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 111 instances
* *Async & Concurrency (weighted view):* 42
* *State Mutation (weighted view):* 390
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 545`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 168`, Commented-Out Code `dead_code: 8`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 35`, Locks & Synchronization `sync_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.868
  * `Betweenness (structural):` 0.000922 | `Closeness (structural):` 0.053117
  * `Imports (Out-Degree: 7):` COUNT, DAPS1, ETRYDAP, RATEAVG
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `Luminary099/P51-P53.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *ALIGNS THE IMU TO ONE OF THREE ORIENTATIONS SELECTED BY THE ASTRONAUT. THE PRESENT IMU ORIENTATION IS KNOWN AND IS STORED IN REFSMMAT. THE THREE POSSIBLE ORIENTATIONS MAY BE:*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.285)
- **Top Global Matches:** file_cluster_15: 6.285, file_cluster_11: 6.651, file_cluster_2: 8.051
- **Magnitude:** 593.2 | **LOC:** 2342 | **CtrlFlow:** 2.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 1.738; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (96.3%), Mutation Surface (formerly State Flux) (95.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.8%)
- **Documentation Coverage:** 30.0847% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `R52` **(Many-Argument Workhorses)** (Impact: 34.8)
  * `PLANET` **(Many-Argument Workhorses)** (Impact: 16.8)
  * `SURFLINE` **(Compute Cores)** (Impact: 14.5)
    * *Intent:* # Page 971 # DO FINE OR COARSE ALIGNMENT OF IMU
  * `P57D` **(Compute Cores)** (Impact: 11.0)
  * `REFMF` **(Compute Cores)** (Impact: 10.3)
    * *Intent:* # Page 979 # COMPUTE LM ATTITUDE IN MOON FIXED COORDINATES USING REFSMMAT AND # STORE IN YNBSAV AND ...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 47 instances
* *Async & Concurrency (weighted view):* 116
* *State Mutation (weighted view):* 235
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 628`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 45`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 141`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 21`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 31`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 85`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.738
  * `Betweenness (structural):` 0.001142 | `Closeness (structural):` 0.054755
  * `Imports (Out-Degree: 20):` AOTMARK2, COUNT, EBANK, P50S, P50S1
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Luminary099/AOSTASK_AND_AOSJOB.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *1/ACCS PROVIDES THE INTERFACE BETWEEN THE GUIDANCE PROGRAMS AND THE DIGITAL AUTOPILOT. WHENEVER THERE IS A CHANGE IN THE MASS OF THE VEHICLE, IN THE DEADBAND SELECTED, IN THE VEHICLE CONFIGURATION (ASCENT-DESCENT- DOCKED), AND DURING A FRESH START OR A RESTART, 1/ACCS IS CALLED TO COMMUNICATE THE DATA CHANGES TO THE DAP.*
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.94)
- **Top Global Matches:** file_cluster_8: 8.94, file_cluster_6: 10.27, file_cluster_4: 18.022
- **Magnitude:** 579.4 | **LOC:** 1070 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 6.552; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.5%), Complexity Load (formerly Cognitive Load) (55.4%)
- **Documentation Coverage:** 19.5652% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DVOVSUB` **(Many-Argument Workhorses)** (Impact: 86.4)
    * *Intent:* # THE DIVISOR FOR THIS ROUTINE MAY BE IN EITHER FIXED OR ERASABLE STORAGE. SIGN AGREEMENT IS # ASSUM...
  * `1/ACCS` **(Compute Cores)** (Impact: 42.2)
  * `DO1/NET+` **(Compute Cores)** (Impact: 6.8)
    * *Intent:* # THE FOLLOWING CODING IS VALID FOR BOTH POS OR NEG # VALUES OF AOS
  * `1/ANET-` **(Interface Declarations)** (Impact: 2.3)
  * `INVERT` **(Interface Declarations)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 103 instances
* *State Mutation (weighted view):* 378
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 497`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 172`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 42`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 32`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.552
  * `Betweenness (structural):` 0.005017 | `Closeness (structural):` 0.088665
  * `Imports (Out-Degree: 5):` COUNT, DAPS3, EBANK
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Comanche055/IMU_CALIBRATION_AND_ALIGNMENT.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *POSITIONING ROUTINES FOR THE IMU PERFORMANCE TESTS AS WELL AS SOME OF THE TESTS THEMSELVES. FOR A DESCRIPTION OF THESE SUBROUTINES AND THE OPERATING PROCEDURES (TYPICALLY) SEE STG MEMO 685.THEORETICAL REF.E-1973 TAKE CARE OF DRIFT FLAG CALCULATE -COS LATITUDE AND SIN LATITUDE GYROCOMPASS COMES IN HERE Page 424 SEE IF IN OPTICAL VERIFICATION NO YES IF GLOKFAIL SET, GIMBAL LOCK +1 IF IN GIMBAL LOCK,OTHERWISE 0 RESET GIMBAL LOCK FLAG BIT 14 FLAG 3 IF ONE GO AND DO A PIPA TEST ONLY ALIGN AND MEASURE VERTICAL PIPA RATE Page 425 PIPA TEST PIP PULSE CATCHING ROUTINE Page 426 DEC585 HAS BEEN REDEFINED FOR LEM TAKE PLATFORM OUT OF GIMBAL LOCK ABOUT 1 HOUR VERTICAL DRIFT TEST 0 IF POSN 4 OFFSET PLATFORM ALLOW ONLY SOUTH GYRO EARTH RATE COMPENS Page 427 IMU NOT IN USE BIT 8 FLAG 0 Page 428 COARSE ALI...*
- **Global Archetype:** `file_cluster_11` (Centroid distance: 5.935)
- **Top Global Matches:** file_cluster_11: 5.935, file_cluster_15: 6.237, file_cluster_12: 7.345
- **Magnitude:** 566.18 | **LOC:** 1407 | **CtrlFlow:** 3.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **8**; blast radius 2.608; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (93.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.0%)
- **Documentation Coverage:** 41.2621% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `NORMLOP` **(I/O & Config Routines)** (Impact: 14.7)
  * `POSN17C` **(I/O & Config Routines)** (Impact: 8.2)
  * `PIPJOBB` **(I/O & Config Routines)** (Impact: 8.1)
  * `TARGDRVE` **(Compute Cores)** (Impact: 7.9)
  * `CHKCOMED` **(Defensive Guards)** (Impact: 7.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 63 instances
* *Async & Concurrency (weighted view):* 85
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 294
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 493`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 56`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 168`, Unreferenced Definitions `unreferenced_by_name: 16`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 39`, Locks & Synchronization `sync_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.608
  * `Betweenness (structural):` 0.005179 | `Closeness (structural):` 0.078749
  * `Imports (Out-Degree: 17):` COUNT, EARTHR, EBANK, ERTHRVSE, ESTIMS, IMUCAL, IMUCAL1, IMUCAL3
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Comanche055/FRESH_START_AND_RESTART.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *SUNDISK REV 120 FUNCTIONAL DESCRIPTION SLAP1 MAN INITIATED FRESH START 1. EXECUTE STARTSUB 2. TURN OFF DSKY DISCRETE-LAMPS 3. CLEAR FAIL REGISTERS,SELF-CHECK ERROR COUNTER AND RESTART COUNTER 4. EXECUTE DOFSTART DOFSTART MACHINE INITIATED FRESH START 1. CLEAR SELF-CHECK REGISTERS, MODE REGISTER AND CDUZ REGISTER 2. CLEAR PHASE TABLE 3. INITIALIZE IMU FLAGS 4. INITIALIZE FLAGWORDS 5. TRANSFER CONTROL TO IDLE LOOP IN DUMMYJOB GOPROG HARDWARE RESTART 0. EXECUTE STARTSUB 1. TRANSFER CONTROL TO DOFSTART IF ANY OF THE FOLLOWING CONDITIONS EXIST. A. RESTART OCCURED DURING EXECUTION OF ERASCHK B. BOTH OSCILLATOR FAIL AND AGC WARNING ARE ON C. MARK REJECT AND EITHER NAV OR MAIN DSKY ERROR LIGHT RESET ARE ON. 2. SCHEDULE A T5RUPT PROGRAM FOR THE DAP 3. SET FLAGWRD5 BITS FOR INTWAKE ROUTINE 4. EXTING...*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.951)
- **Top Global Matches:** file_cluster_15: 5.951, file_cluster_11: 6.776, file_cluster_16: 7.775
- **Magnitude:** 536.08 | **LOC:** 1481 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **11**; blast radius 18.302; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.6%), Complexity Load (formerly Cognitive Load) (51.7%)
- **Documentation Coverage:** 36.25% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GOPROG` **(Many-Argument Workhorses)** (Impact: 21.1)
    * *Intent:* # Page 186 # COMES HERE FROM LOCATION 4000, GOJAM, RESTART ANY PROGRAMS WHICH MAY HAVE BEEN RUNNING ...
  * `DUMMYAD` **(Many-Argument Workhorses)** (Impact: 20.9)
  * `V37` **(Many-Argument Workhorses)** (Impact: 20.1)
  * `ENEMA` **(Many-Argument Workhorses)** (Impact: 19.5)
  * `SLAP1` **(Compute Cores)** (Impact: 8.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 75 instances
* *Async & Concurrency (weighted view):* 38
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 333
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 551`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 20`
* *Risk/State:* State Mutation `state_mutation: 183`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 10`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 41`, Locks & Synchronization `sync_locks: 12`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.302
  * `Betweenness (structural):` 0.017962 | `Closeness (structural):` 0.11012
  * `Imports (Out-Degree: 16):` COUNT, EBANK, FFTAG10, FRANDRES, INTINIT, NEG7, NOV37MM, PREMM1...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `Luminary099/P-AXIS_RCS_AUTOPILOT.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *Part of the source code for Luminary 1A build 099. It is part of the source code for the Lunar Module's (LM) Apollo Guidance Computer (AGC), for Apollo 11.*
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.865)
- **Top Global Matches:** file_cluster_4: 5.865, file_cluster_15: 8.954, file_cluster_16: 10.261
- **Magnitude:** 530.4 | **LOC:** 1057 | **CtrlFlow:** 6.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 1.882; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.2%), Complexity Load (formerly Cognitive Load) (44.2%)
- **Documentation Coverage:** 47.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CHKVISFZ` **(Many-Argument Workhorses)** (Impact: 43.0)
    * *Intent:* # Y-X TRANSLATION # # INPUT: BITS 9-12 OF CH31 (FROM TRANSLATION CONTROLLER) # # OUTPUT: NEXTP # # N...
  * `BACKP` **(Many-Argument Workhorses)** (Impact: 30.5)
  * `PEGI` **(Many-Argument Workhorses)** (Impact: 23.2)
  * `ZEROENBL` **(Compute Cores)** (Impact: 13.4)
  * `PURGENCY` **(I/O & Config Routines)** (Impact: 8.0)
    * *Intent:* # P-AXIS URGENCY FUNCTION CALCULATION.
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 97 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 353
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 55`, Structural Keywords (return/def/void/export) `structural_boundaries: 484`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 159`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 23`, Locks & Synchronization `sync_locks: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.882
  * `Betweenness (structural):` 0.00029 | `Closeness (structural):` 0.003891
  * `Imports (Out-Degree: 9):` DAPS1, EBANK
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Comanche055/T4RUPT_PROGRAM.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *CHANNEL 30 AND CALLS THE APPROPRIATE SUBROUTINES. THE BITS PROCESSED AND THEIR RELEVANT SUBROUTINES ARE:*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.63)
- **Top Global Matches:** file_cluster_15: 5.63, file_cluster_11: 5.873, file_cluster_12: 7.404
- **Magnitude:** 506.1 | **LOC:** 1468 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 2.226; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (66.7%), Guard Balance (formerly Safety Score) (61.0%)
- **Documentation Coverage:** 39.3939% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `OPTDRIVE` **(Compute Cores)** (Impact: 17.8)
    * *Intent:* # SHAFT STOP MONITOR-ZONE UPDATE
  * `GLOCKMON` **(Compute Cores)** (Impact: 16.8)
    * *Intent:* # JOBS OR TASKS INITIATED: NONE. # # SUBROUTINES CALLED: 1) SETCOARS WHEN ABS(MGA) GREATER THEN 85 D...
  * `STORCMD` **(Compute Cores)** (Impact: 15.8)
  * `HANG20` **(Many-Argument Workhorses)** (Impact: 12.8)
  * `LAMPTEST` **(Compute Cores)** (Impact: 11.5)
    * *Intent:* # SUBROUTINE TO SKIP IF LAMP TEST NOT IN PROGRESS.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 9 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 61 instances
* *Async & Concurrency (weighted view):* 30
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 206
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 562`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 52`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 84`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 84`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.226
  * `Betweenness (structural):` 0.00019 | `Closeness (structural):` 0.074422
  * `Imports (Out-Degree: 6):` COUNT, FFTAG12, OPTDRV, RELTAB, T4RUP
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `Luminary099/FRESH_START_AND_RESTART.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *FLASH V 37 ON DSKY MM CHANGE REQUEST*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.015)
- **Top Global Matches:** file_cluster_15: 6.015, file_cluster_11: 7.074, file_cluster_16: 7.809
- **Magnitude:** 472.2 | **LOC:** 1243 | **CtrlFlow:** 4.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **6**; blast radius 21.124; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.0%), Complexity Load (formerly Cognitive Load) (50.3%)
- **Documentation Coverage:** 37.931% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DUMMYAD` **(Many-Argument Workhorses)** (Impact: 30.0)
  * `V37` **(Compute Cores)** (Impact: 15.8)
    * *Intent:* # D. DEBRIS # MMNUMBER, MPAC +1, MINDEX, BASETEMP +C(MINDEX), FLAGWRD0, FLAGWRD1, FLAGWRD2, MODREG, ...
  * `GOPROG` **(Many-Argument Workhorses)** (Impact: 14.1)
  * `GOPROG2` **(Compute Cores)** (Impact: 13.2)
  * `STARTSB2` **(Compute Cores)** (Impact: 11.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 53 instances
* *Async & Concurrency (weighted view):* 25
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 298
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 38`, Structural Keywords (return/def/void/export) `structural_boundaries: 550`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 192`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 36`, Locks & Synchronization `sync_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 21.124
  * `Betweenness (structural):` 0.01403 | `Closeness (structural):` 0.126572
  * `Imports (Out-Degree: 12):` COUNT, EBANK, FFTAG5, FRANDRES, INTINIT, VERB37
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `Luminary099/EXTENDED_VERBS.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *Part of the source code for Luminary 1A build 099. It is part of the source code for the Lunar Module's (LM) Apollo Guidance Computer (AGC), for Apollo 11.*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.541)
- **Top Global Matches:** file_cluster_15: 5.541, file_cluster_11: 5.819, file_cluster_16: 7.828
- **Magnitude:** 465.86 | **LOC:** 1682 | **CtrlFlow:** 4.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 2.925; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.6%), Concurrency Surface (formerly Concurrency) (83.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.0%)
- **Documentation Coverage:** 43.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `R04` **(Many-Argument Workhorses)** (Impact: 20.3)
  * `STIKLOAD` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `DAPDATA1` **(Compute Cores)** (Impact: 15.7)
  * `RDRUSECK` **(Compute Cores)** (Impact: 12.8)
    * *Intent:* # Page 280
  * `RRLOSDSP` **(Compute Cores)** (Impact: 8.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 42 instances
* *Async & Concurrency (weighted view):* 79
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 153
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 47`, Structural Keywords (return/def/void/export) `structural_boundaries: 739`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 71`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 69`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 41`, Locks & Synchronization `sync_locks: 20`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.925
  * `Betweenness (structural):` 0.011723 | `Closeness (structural):` 0.075614
  * `Imports (Out-Degree: 27):` COUNT, EBANK, EXTVB1, EXTVERBS, LOADDAP, LOADDAP1, PINBALL1, PINBALL3...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `Luminary099/LUNAR_LANDING_GUIDANCE_EQUATIONS.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *Part of the source code for Luminary 1A build 099. It is part of the source code for the Lunar Module's (LM) Apollo Guidance Computer (AGC), for Apollo 11.*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.031)
- **Top Global Matches:** file_cluster_15: 6.031, file_cluster_11: 6.439, file_cluster_12: 7.886
- **Magnitude:** 446.86 | **LOC:** 1475 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 2.706; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.6%), Complexity Load (formerly Cognitive Load) (52.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `REDESMON` **(Compute Cores)** (Impact: 17.9)
  * `LUNLAND` **(Compute Cores)** (Impact: 16.4)
    * *Intent:* # NORMAL ENTRY: CONTROL COMES HERE FROM SERVOUT
  * `ROOTPSRS` **(Compute Cores)** (Impact: 13.4)
    * *Intent:* # PRECAUTION: ROOTPSRS MAKES NO CHECKS FOR OVERFLOW OR FOR IMPROPER USAGE. IMPROPER USAGE COULD # PR...
  * `TTF/8CL` **(Compute Cores)** (Impact: 11.6)
    * *Intent:* # ************************************************************************** # TTF/8 COMPUTATION # *...
  * `CGCALC` **(Many-Argument Workhorses)** (Impact: 11.4)
    * *Intent:* # *********************************************************************** # ERECT GUIDANCE-STABLE ME...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 52 instances
* *Async & Concurrency (weighted view):* 24
* *State Mutation (weighted view):* 250
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 475`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 146`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 10`, Async & Concurrency `concurrency: 9`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 33`, Locks & Synchronization `sync_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.706
  * `Betweenness (structural):` 0.001092 | `Closeness (structural):` 0.055451
  * `Imports (Out-Degree: 14):` COUNT, F2DPS, LANDCNST, P66LOC, RODTRAP
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Luminary099/Q_R-AXIS_RCS_AUTOPILOT.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *Part of the source code for Luminary 1A build 099. It is part of the source code for the Lunar Module's (LM) Apollo Guidance Computer (AGC), for Apollo 11.*
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.859)
- **Top Global Matches:** file_cluster_6: 5.859, file_cluster_4: 11.499, file_cluster_8: 13.662
- **Magnitude:** 433.14 | **LOC:** 861 | **CtrlFlow:** 9.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **4**; blast radius 3.173; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.5%), Complexity Load (formerly Cognitive Load) (54.0%)
- **Documentation Coverage:** 38.6364% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MINRTN` **(Many-Argument Workhorses)** (Impact: 43.3)
  * `CALLQERR` **(Compute Cores)** (Impact: 35.5)
  * `TJLAW` **(Many-Argument Workhorses)** (Impact: 35.3)
    * *Intent:* # PREPARES CALL TO TJETLAW (OR SPSRCS(DOCKED)) # PREFORMS SKIP LOGIC ON U OR Y AXIS IF NEEDED.
  * `BACKHAND` **(Many-Argument Workhorses)** (Impact: 14.0)
    * *Intent:* # Page 1449
  * `SELCTSUB` **(Compute Cores)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 79 instances
* *State Mutation (weighted view):* 268
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 405`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 110`, Commented-Out Code `dead_code: 3`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 21`, Locks & Synchronization `sync_locks: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.173
  * `Betweenness (structural):` 0.003505 | `Closeness (structural):` 0.06744
  * `Imports (Out-Degree: 7):` COUNT, DAPS2, EBANK, FFTAG6
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `Comanche055/RCS-CSM_DIGITAL_AUTOPILOT.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *THIS SUBROUTINE IS USED TO DISPLAY ATTITUDE ERRORS ON THE FDAI VIA THE DIGITAL TO ANALOG CONVERTERS (DACS) IN THE CDUS. CARE IS TAKEN TO METER OUT THE APPROPRIATE NUMBER OF PULSES TO THE IMU ERROR COUNTERS AND PREVENT OVERFLOW, TO CONTROL THE RELAY SEQUENCING, AND TO AVOID INTERFERENCE WITH THE COARSE ALIGN LOOP WHICH ALSO USES THE DACS. CALLING SEQUENCE: DURING THE INITIALIZATION SECTION OF THE USER'S PROGRAM, BIT3 OF RCSFLAGS SHOULD BE SET TO INITIATE THE TURN-ON SEQUENCE WITHIN THE NEEDLES PROGRAM: CS RCSFLAGS # IN EBANK6 MASK BIT3 ADS RCSFLAGS THEREAFTER, THE ATTITUDE ERRORS GENERATED BY THE USER SHOULD BE TRANSFERED TO THE FOLLOWING LOCATIONS IN EBANK6: AK SCALED 180 DEGREES NOTE: THESE LOCATIONS ARE SUBJECT AK1 SCALED 180 DEGREES TO CHANGE AK2 SCALED 180 DEGREES FULL SCALED DEFLECTIO...*
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.78)
- **Top Global Matches:** file_cluster_15: 6.78, file_cluster_11: 6.81, file_cluster_16: 7.69
- **Magnitude:** 423.88 | **LOC:** 976 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **2**; blast radius 3.681; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.6%), Complexity Load (formerly Cognitive Load) (44.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `RCSATT` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `ZEROJET` **(Many-Argument Workhorses)** (Impact: 36.4)
  * `REINIT` **(Many-Argument Workhorses)** (Impact: 10.0)
  * `STICKCHK` **(I/O & Config Routines)** (Impact: 7.7)
  * `NEEDLES` **(Compute Cores)** (Impact: 6.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 80 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 285
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 375`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 125`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.681
  * `Betweenness (structural):` 0.004392 | `Closeness (structural):` 0.070546
  * `Imports (Out-Degree: 6):` COUNT, DAPS3
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `Luminary099/BURN_BABY_BURN--MASTER_IGNITION_ROUTINE.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *KILLTASK IS USED TO REMOVE A TASK FROM THE WAITLIST BY SUBSTITUTING A NULL TASK CALLED `NULLTASK' (OF COURSE), WHICH MERELY DOES A TC TASKOVER. IF THE SAME TASK IS SCHEDULED MORE THAN ONCE, ONLY THE ONE WHICH WILL OCCUR FIRST IS REMOVED. IF THE TASK IS NOT SCHEDULED, KILLTASK TAKES NO ACTION AND RETURNS WITH NO ALARM. KILLTASK LEAVES INTERRUPTS INHIBITED SO CALLER MUST RELINT*
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.927)
- **Top Global Matches:** file_cluster_12: 5.927, file_cluster_15: 8.084, file_cluster_11: 8.552
- **Magnitude:** 423.68 | **LOC:** 1060 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **7**; blast radius 3.562; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.2%)
- **Documentation Coverage:** 45.3704% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `IGNITION` **(Many-Argument Workhorses)** (Impact: 11.9)
  * `KILLTSK2` **(Compute Cores)** (Impact: 9.2)
  * `NULLCLOK` **(Many-Argument Workhorses)** (Impact: 8.7)
  * `P40AUTO` **(Compute Cores)** (Impact: 6.8)
  * `CLOKJOB` **(Compute Cores)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 153
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 17`, Structural Keywords (return/def/void/export) `structural_boundaries: 456`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 82`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 38`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 31`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 13`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.562
  * `Betweenness (structural):` 0.007074 | `Closeness (structural):` 0.089117
  * `Imports (Out-Degree: 17):` COUNT, EBANK, FFTAG6, P40S, P40S1, P40S2, P40S3
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `Luminary099/IMU_MODE_SWITCHING_ROUTINES.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *LOG SECTION IMU MODE SWITCHING MOD BY- R.MELANSON TO ADD DOCUMENTATION ASSEMBLY SUNDISK REV. 82*
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.812)
- **Top Global Matches:** file_cluster_12: 5.812, file_cluster_15: 7.153, file_cluster_11: 7.384
- **Magnitude:** 420.0 | **LOC:** 1068 | **CtrlFlow:** 5.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **6**; blast radius 9.483; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (73.9%), Guard Balance (formerly Safety Score) (64.2%)
- **Documentation Coverage:** 33.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GSELECT` **(Many-Argument Workhorses)** (Impact: 16.2)
  * `NEXTCDU` **(Compute Cores)** (Impact: 10.4)
  * `8192AUG` **(Compute Cores)** (Impact: 10.3)
  * `IMUZERO` **(Defensive Guards)** (Impact: 7.5)
  * `IMUPULSE` **(Compute Cores)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 58 instances
* *Async & Concurrency (weighted view):* 45
* *State Mutation (weighted view):* 210
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 436`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 94`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 48`, Locks & Synchronization `sync_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.483
  * `Betweenness (structural):` 0.007863 | `Closeness (structural):` 0.116446
  * `Imports (Out-Degree: 12):` COUNT, EBANK, FFTAG3, MODESW, P05P06, R02
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `Comanche055/IMU_MODE_SWITCHING_ROUTINES.agc` (AGC_ASSEMBLY | Tier 2)
> **System Purpose:** *LOG SECTION IMU MODE SWITCHING MOD BY- R.MELANSON TO ADD DOCUMENTATION ASSEMBLY SUNDISK REV. 82 FUNCTIONAL DESCRIPTION- TO DELAY FURTHER EXECUTION OF THE CALLING ROUTINE UNTIL ITS SELECTED I/O FUNCTION IS COMPLETE. THE FOLLOWING CHECKS ON THE CALLING ROUTINES MODECADR ARE MADE AND ACTED UPON. 1) +0 INDICATES INCOMPLETE I/O OPERATION.CALLING ROUTINE IS PUT TO SLEEP. 2) -1 INDICATES COMPLETED I/O OPERATION. STALL BYPASSES JOBSLEEP CALL AND RETURNS TO CALLING ROUTINE AT L+3 3) -0 INDICATES COMPLETED I/O WITH FAILURE. STALL CLEARS MODECADR AND RETURNS TO CALLING ROUTINE AT L+2. 4) VALUE GREATER THAN 0 INDICATES TWO ROUTINES CALLING FOR USE OF SAME DEVICE. STALL EXITS TO ABORT WHICH EXECUTES A PROGRAM RESTART WHICH IN TURN CLEARS ALL MODECADR REGISTERS. CALLING SEQUENCE- L TC BANKCALL L+1 CADR ...*
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.835)
- **Top Global Matches:** file_cluster_12: 5.835, file_cluster_15: 7.184, file_cluster_11: 7.413
- **Magnitude:** 416.54 | **LOC:** 1067 | **CtrlFlow:** 5.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **6**; blast radius 8.467; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (74.2%), Guard Balance (formerly Safety Score) (64.1%)
- **Documentation Coverage:** 32.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `GSELECT` **(Many-Argument Workhorses)** (Impact: 16.2)
  * `NEXTCDU` **(Compute Cores)** (Impact: 10.5)
  * `8192AUG` **(Compute Cores)** (Impact: 10.3)
  * `IMUZERO` **(Defensive Guards)** (Impact: 7.5)
  * `IMUPULSE` **(Compute Cores)** (Impact: 7.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 57 instances
* *Async & Concurrency (weighted view):* 45
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 435`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 44`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 93`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 10`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 48`, Locks & Synchronization `sync_locks: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.467
  * `Betweenness (structural):` 0.009056 | `Closeness (structural):` 0.109232
  * `Imports (Out-Degree: 12):` COUNT, EBANK, FFTAG3, MODESW, P05P06, R02
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `Luminary099/P70-P71.agc` (AGC_ASSEMBLY) | Magnitude: 151.38 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 267), Structural Keywords (return/def/void/export) (structural_boundaries: 161), State Mutation (state_mutation: 38), Calls & Signatures With Arguments (args: 19)
- `Comanche055/P30-P37.agc` (AGC_ASSEMBLY) | Magnitude: 101.38 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 320), Structural Keywords (return/def/void/export) (structural_boundaries: 159), Documentation Blocks (doc: 37), State Mutation (state_mutation: 31)
- `Comanche055/REENTRY_CONTROL.agc` (AGC_ASSEMBLY) | Magnitude: 306.48 | Delta: **0.066** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 994), Structural Keywords (return/def/void/export) (structural_boundaries: 249), Math & Scientific Calls (scientific: 197), State Mutation (state_mutation: 71)
- `Comanche055/P37_P70.agc` (AGC_ASSEMBLY) | Magnitude: 389.68 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1150), Structural Keywords (return/def/void/export) (structural_boundaries: 239), Math & Scientific Calls (scientific: 165), State Mutation (state_mutation: 94)
- `Luminary099/P34-35_P74-75.agc` (AGC_ASSEMBLY) | Magnitude: 300.66 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 968), Structural Keywords (return/def/void/export) (structural_boundaries: 188), Math & Scientific Calls (scientific: 127), State Mutation (state_mutation: 96)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `Comanche055/RCS-CSM_DIGITAL_AUTOPILOT.agc` (AGC_ASSEMBLY) | Magnitude: 423.88 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 546), Structural Keywords (return/def/void/export) (structural_boundaries: 375), State Mutation (state_mutation: 125), Pointers & Addressing (pointers: 40)
- `Luminary099/PINBALL_GAME_BUTTONS_AND_LIGHTS.agc` (AGC_ASSEMBLY) | Magnitude: 1596.7 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 2056), Structural Keywords (return/def/void/export) (structural_boundaries: 1797), State Mutation (state_mutation: 450), Function Declarations (func_start: 243)
- `Luminary099/R31.agc` (AGC_ASSEMBLY) | Magnitude: 56.04 | Delta: **0.081** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 197), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Math & Scientific Calls (scientific: 14), State Mutation (state_mutation: 11)
- `Comanche055/P51-P53.agc` (AGC_ASSEMBLY) | Magnitude: 416.04 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1274), Structural Keywords (return/def/void/export) (structural_boundaries: 535), State Mutation (state_mutation: 104), Math & Scientific Calls (scientific: 87)
- `Comanche055/PINBALL_GAME_BUTTONS_AND_LIGHTS.agc` (AGC_ASSEMBLY) | Magnitude: 1597.82 | Delta: **0.096** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 2057), Structural Keywords (return/def/void/export) (structural_boundaries: 1801), State Mutation (state_mutation: 449), Function Declarations (func_start: 242)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `Luminary099/ALARM_AND_ABORT.agc` -> **Severity: 2.297** (Bridge: 0.023 * Flux: 99.9531%)
- `Comanche055/FRESH_START_AND_RESTART.agc` -> **Severity: 1.796** (Bridge: 0.018 * Flux: 99.9987%)
- `Luminary099/SERVICER.agc` -> **Severity: 1.591** (Bridge: 0.0159 * Flux: 99.9806%)
- `Luminary099/FRESH_START_AND_RESTART.agc` -> **Severity: 1.403** (Bridge: 0.014 * Flux: 99.9984%)
- `Luminary099/EXTENDED_VERBS.agc` -> **Severity: 1.133** (Bridge: 0.0117 * Flux: 96.6343%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `Luminary099/INTER-BANK_COMMUNICATION.agc` -> **Severity: 13.283** (Embedded: 0.2081 * Error Risk: 63.8151%)
- `Luminary099/EXECUTIVE.agc` -> **Severity: 11.849** (Embedded: 0.1632 * Error Risk: 72.5862%)
- `Luminary099/INTERPRETER.agc` -> **Severity: 11.543** (Embedded: 0.1602 * Error Risk: 72.0308%)
- `Comanche055/INTER-BANK_COMMUNICATION.agc` -> **Severity: 11.477** (Embedded: 0.1796 * Error Risk: 63.9093%)
- `Comanche055/EXECUTIVE.agc` -> **Severity: 10.351** (Embedded: 0.1426 * Error Risk: 72.5965%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `Luminary099/ALARM_AND_ABORT.agc` -> **Severity: 2587.35** (Blast Radius: 59.509 * Doc Risk: 43.4783%)
- `Comanche055/ALARM_AND_ABORT.agc` -> **Severity: 2494.0** (Blast Radius: 49.88 * Doc Risk: 50.0%)
- `Luminary099/INTER-BANK_COMMUNICATION.agc` -> **Severity: 2100.553** (Blast Radius: 53.214 * Doc Risk: 39.4737%)
- `Comanche055/INTER-BANK_COMMUNICATION.agc` -> **Severity: 1885.433** (Blast Radius: 44.779 * Doc Risk: 42.1053%)
- `Comanche055/EXECUTIVE.agc` -> **Severity: 1329.811** (Blast Radius: 28.116 * Doc Risk: 47.2973%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7216 call pairs -- scoped 40.1%, unique 54.9%, ambiguous 0.0%, external 5.0%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| agc_assembly | 7216 | 40.1% | 54.9% | 0.0% | 5.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 154 source files by call graph, 0 headers by include count, 103 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `Luminary099/INTER-BANK_COMMUNICATION.agc` | 51 | 308 | 291 |
| `Comanche055/INTER-BANK_COMMUNICATION.agc` | 46 | 262 | 308 |
| `Luminary099/INTERPRETER.agc` | 45 | 193 | 214 |
| `Comanche055/INTERPRETER.agc` | 38 | 221 | 218 |
| `Luminary099/EXECUTIVE.agc` | 36 | 164 | 194 |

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
