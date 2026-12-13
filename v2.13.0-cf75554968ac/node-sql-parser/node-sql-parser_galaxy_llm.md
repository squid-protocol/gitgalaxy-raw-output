# ARCHITECTURAL_BRIEF: node-sql-parser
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
- **Scope:** 57 analyzed artifact(s), 4492 LOC.
- **Load-bearing artifact:** `package/lib/util.js` -- 34 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/lib/expr.js` -- pulls in 19 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/lib/util.js` at magnitude 388.8 (structural weight, not risk).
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
| Total Artifacts | 92 |
| Analyzed Artifacts (Scanned) | 57 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 35 |
| Total LOC | 4492 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 62.0% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.2607 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4777 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 63.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3692 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 38 | 3974 | 66.7% |
| TYPESCRIPT | 17 | 518 | 29.8% |
| MARKDOWN | 1 | 0 | 1.8% |
| PLAINTEXT | 1 | 0 | 1.8% |

## 4.1 SOURCE ENCODINGS
All 57 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Compute Cores Files 33%, Data / Markup / Trivial 32%, Parameter Forwarders Files 19%, Large Core Modules (2) 7%, Large Core Modules (3) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 55 | 96.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 3.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 35*

**Composition by Extension & Reason:**
- `.js`: 16x Excluded (Saturation: Line 1 exceeds 500 chars), 1x Excluded (Saturation: Line 5 exceeds 500 chars)
- `.map`: 16x Excluded (Saturation: Line 1 exceeds 500 chars)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ts`: 1x Excluded (Machine-Generated Source Code Signature: 2114 LOC)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 89.8 | 37.8 | 33.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 72.9 | 42.9 | 55.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.6 | 2.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 15.1 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 23.2 | 1.7 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 67.3 | 96.1 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 22.4 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 64.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 0 | 0 | 0 | - |
| cleanup | 0 | 0 | 0 | - |
| guards | 20 | 15 | 1 | `package/lib/binary.js` |
| danger | 38 | 8 | 1 | `package/types.d.ts` |
| concurrency | 2 | 2 | 0 | `package/types.d.ts` |
| connectivity | 91 | 18 | 1 | `package/types.d.ts` |
| io | 2 | 1 | 0 | `package/lib/limit.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 0 | 0 | 0 | - |
| serialization | 2 | 1 | 0 | `package/lib/util.js` |
| regex | 4 | 2 | 0 | `package/lib/column.js` |
| events | 0 | 0 | 0 | - |
| tests | 0 | 0 | 0 | - |
| docs | 11 | 9 | 1 | `package/lib/util.js` |
| debt | 0 | 0 | 0 | - |
| mutation | 1076 | 39 | 58 | `package/lib/create.js` |
| dead_code | 20 | 3 | 0 | `package/lib/parser.js` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/lib/limit.js` (Hits: 2)
- `package/README.md` (Hits: 0)
- `package/index.d.ts` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **util.js** (`package/lib/util.js`) — 34 inbound connections
2. **expr.js** (`package/lib/expr.js`) — 29 inbound connections
3. **column.js** (`package/lib/column.js`) — 17 inbound connections
4. **types.d.ts** (`package/types.d.ts`) — 15 inbound connections
5. **tables.js** (`package/lib/tables.js`) — 13 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **expr.js** (`package/lib/expr.js`) — 19 outbound dependencies
2. **union.js** (`package/lib/union.js`) — 18 outbound dependencies
3. **create.js** (`package/lib/create.js`) — 11 outbound dependencies
4. **alter.js** (`package/lib/alter.js`) — 7 outbound dependencies
5. **command.js** (`package/lib/command.js`) — 7 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `literalToSQL` **(Compute Cores)** (@ `package/lib/util.js`) -> Impact: **53.7** | LOC: 84
- `identifierToSql` **(Compute Cores)** (@ `package/lib/util.js`) -> Impact: **41.5** | LOC: 29
- `alterExprToSQL` **(Compute Cores)** (@ `package/lib/alter.js`) -> Impact: **34.1** | LOC: 59
- `createToSQL` **(Compute Cores)** (@ `package/lib/create.js`) -> Impact: **26.4** | LOC: 48
- `commonCmdToSQL` **(Compute Cores)** (@ `package/lib/command.js`) -> Impact: **25.8** | LOC: 36
- `tableToSQL` **(Compute Cores)** (@ `package/lib/tables.js`) -> Impact: **25.5** | LOC: 58
- `columnIdentifierToSql` **(Compute Cores)** (@ `package/lib/util.js`) -> Impact: **25.2** | LOC: 24
- `funcToSQL` **(Compute Cores)** (@ `package/lib/func.js`) -> Impact: **25.0** | LOC: 48
- `binaryToSQL` **(Defensive Guards)** (@ `package/lib/binary.js`) -> Impact: **22.7** | LOC: 30
- `castToSQL` **(Compute Cores)** (@ `package/lib/func.js`) -> Impact: **22.3** | LOC: 51

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/lib` | 38 | 2934.58 | 54.37% | 2.62% |
| `package` | 4 | 16.1 | 2.6% | 5.33% |
| `package/umd` | 15 | 8.7 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/lib/parser.js` -> **99.6112%** Exposure
- `package/types.d.ts` -> **21.3362%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/lib/aggregation.js` -> **100.0%** Exposure
- `package/lib/binary.js` -> **100.0%** Exposure
- `package/lib/case.js` -> **100.0%** Exposure
- `package/lib/constrain.js` -> **100.0%** Exposure
- `package/lib/index-definition.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/lib/parser.js` -> **7** Orphaned Functions | **0** Duplicates
- `package/types.d.ts` -> **6** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `3` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/lib/util.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.842)
- **Top Global Matches:** file_cluster_4: 6.842, file_cluster_6: 8.01, file_cluster_15: 13.494
- **Magnitude:** 388.8 | **LOC:** 461 | **CtrlFlow:** 30.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **2**; blast radius 155.834; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.1%), Guard Balance (formerly Safety Score) (65.1%)
- **Documentation Coverage:** 88.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `literalToSQL` **(Compute Cores)** (Impact: 53.7)
  * `identifierToSql` **(Compute Cores)** (Impact: 41.5)
  * `columnIdentifierToSql` **(Compute Cores)** (Impact: 25.2)
  * `createValueExpr` **(Compute Cores)** (Impact: 12.8)
    * *Intent:* /** */
  * `autoIncrementToSQL` **(Compute Cores)** (Impact: 12.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 114`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 63`, Commented-Out Code `dead_code: 7`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 155.834
  * `Betweenness (structural):` 0.01974 | `Closeness (structural):` 0.609023
  * `Imports (Out-Degree: 2):` collate, column
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `package/lib/create.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.398)
- **Top Global Matches:** file_cluster_4: 7.398, file_cluster_9: 8.551, file_cluster_15: 8.641
- **Magnitude:** 360.1 | **LOC:** 496 | **CtrlFlow:** 19.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **11**; blast radius 6.394; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.6%), Complexity Load (formerly Cognitive Load) (63.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createToSQL` **(Compute Cores)** (Impact: 26.4)
  * `createTableToSQL` **(Compute Cores)** (Impact: 15.0)
  * `createIndexToSQL` **(Compute Cores)** (Impact: 13.2)
  * `createTriggerToSQL` **(Compute Cores)** (Impact: 13.1)
  * `createDomainToSQL` **(Compute Cores)** (Impact: 12.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 168
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 21`
* *Risk/State:* State Mutation `state_mutation: 58`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.394
  * `Betweenness (structural):` 0.005259 | `Closeness (structural):` 0.220408
  * `Imports (Out-Degree: 11):` alter, column, command, constrain, expr, func, index-definition, tables...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/tables.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.089)
- **Top Global Matches:** file_cluster_4: 7.089, file_cluster_9: 10.57, file_cluster_6: 11.115
- **Magnitude:** 241.76 | **LOC:** 279 | **CtrlFlow:** 25.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **6**; blast radius 40.855; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.3%), Guard Balance (formerly Safety Score) (68.6%)
- **Documentation Coverage:** 84.6154% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `tableToSQL` **(Compute Cores)** (Impact: 25.5)
  * `tablesToSQL` **(Compute Cores)** (Impact: 22.0)
    * *Intent:* /** */
  * `tableHintToSQL` **(Compute Cores)** (Impact: 12.6)
  * `tableOptionToSQL` **(Compute Cores)** (Impact: 11.1)
  * `temporalTableOptionToSQL` **(Compute Cores)** (Impact: 9.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 58`, Structural Keywords (return/def/void/export) `structural_boundaries: 45`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 45`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 40.855
  * `Betweenness (structural):` 0.009885 | `Closeness (structural):` 0.379391
  * `Imports (Out-Degree: 6):` binary, column, expr, insert, interval, util
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `package/lib/command.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.871)
- **Top Global Matches:** file_cluster_4: 6.871, file_cluster_15: 8.279, file_cluster_10: 9.56
- **Magnitude:** 230.52 | **LOC:** 307 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 4.917; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.2%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `commonCmdToSQL` **(Compute Cores)** (Impact: 25.8)
  * `declareToSQL` **(Compute Cores)** (Impact: 11.8)
  * `grantAndRevokeToSQL` **(Compute Cores)** (Impact: 10.3)
  * `ifToSQL` **(Compute Cores)** (Impact: 9.5)
  * `raiseToSQL` **(Callbacks & Closures)** (Impact: 7.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 33 instances
* *State Mutation (weighted view):* 116
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 41`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 50`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.917
  * `Betweenness (structural):` 0.011152 | `Closeness (structural):` 0.218329
  * `Imports (Out-Degree: 7):` column, create, expr, sql, tables, union, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/column.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.022)
- **Top Global Matches:** file_cluster_15: 7.022, file_cluster_10: 7.923, file_cluster_9: 8.263
- **Magnitude:** 224.96 | **LOC:** 265 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **6**; blast radius 109.342; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.1%), Guard Balance (formerly Safety Score) (67.8%)
- **Documentation Coverage:** 93.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `columnToSQL` **(Compute Cores)** (Impact: 21.9)
  * `columnRefToSQL` **(Compute Cores)** (Impact: 14.4)
  * `columnOption` **(Compute Cores)** (Impact: 13.6)
  * `columnDataType` **(Compute Cores)** (Impact: 11.2)
  * `columnOffsetToSQL` **(Callbacks & Closures)** (Impact: 9.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 50`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 109.342
  * `Betweenness (structural):` 0.045843 | `Closeness (structural):` 0.413265
  * `Imports (Out-Degree: 6):` collate, constrain, expr, func, tables, util
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `package/lib/func.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.248)
- **Top Global Matches:** file_cluster_4: 6.248, file_cluster_15: 9.939, file_cluster_6: 11.142
- **Magnitude:** 190.8 | **LOC:** 246 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **5**; blast radius 25.961; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (68.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `funcToSQL` **(Compute Cores)** (Impact: 25.0)
  * `castToSQL` **(Compute Cores)** (Impact: 22.3)
  * `arrayDimensionToSymbol` **(Compute Cores)** (Impact: 10.8)
  * `anyValueFuncToSQL` **(Compute Cores)** (Impact: 3.6)
  * `jsonObjectArgToSQL` **(Compute Cores)** (Impact: 3.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 103
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 41`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.961
  * `Betweenness (structural):` 0.005969 | `Closeness (structural):` 0.321429
  * `Imports (Out-Degree: 5):` collate, column, expr, over, util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/alter.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.683)
- **Top Global Matches:** file_cluster_4: 6.683, file_cluster_15: 10.685, file_cluster_6: 10.874
- **Magnitude:** 150.0 | **LOC:** 211 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 11.315; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `alterExprToSQL` **(Compute Cores)** (Impact: 34.1)
  * `alterToSQL` **(Compute Cores)** (Impact: 15.2)
  * `alterExprPartition` **(Callbacks & Closures)** (Impact: 7.5)
  * `alterViewToSQL` **(Compute Cores)** (Impact: 6.6)
  * `alterFunctionToSQL` **(Compute Cores)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 20 instances
* *State Mutation (weighted view):* 63
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 41`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 23`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.315
  * `Betweenness (structural):` 0.011747 | `Closeness (structural):` 0.304511
  * `Imports (Out-Degree: 7):` column, create, expr, index-definition, select, tables, util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/select.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.31)
- **Top Global Matches:** file_cluster_9: 6.31, file_cluster_15: 7.748, file_cluster_16: 8.547
- **Magnitude:** 112.82 | **LOC:** 138 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **7**; blast radius 14.075; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (72.3%), Complexity Load (formerly Cognitive Load) (68.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `selectToSQL` **(Compute Cores)** (Impact: 18.5)
  * `selectIntoToSQL` **(Compute Cores)** (Impact: 10.9)
  * `distinctToSQL` **(Compute Cores)** (Impact: 6.2)
  * `forXmlToSQL` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 70
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 26`
* *Architecture:* Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.075
  * `Betweenness (structural):` 0.02113 | `Closeness (structural):` 0.312741
  * `Imports (Out-Degree: 7):` collate, column, expr, limit, tables, util, with
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/expr.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 9.357)
- **Top Global Matches:** file_cluster_9: 9.357, file_cluster_10: 9.449, file_cluster_12: 9.458
- **Magnitude:** 105.46 | **LOC:** 149 | **CtrlFlow:** 24.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **19**; blast radius 143.015; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.1%), Guard Balance (formerly Safety Score) (62.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `orderOrPartitionByToSQL` **(Callbacks & Closures)** (Impact: 13.0)
  * `exprToSQL` **(Compute Cores)** (Impact: 9.4)
  * `unaryToSQL` **(Compute Cores)** (Impact: 9.0)
  * `varToSQL` **(Compute Cores)** (Impact: 7.8)
  * `expr_list` **(Callbacks & Closures)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 26`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 143.015
  * `Betweenness (structural):` 0.285564 | `Closeness (structural):` 0.525974
  * `Imports (Out-Degree: 19):` aggregation, alter, array-struct, assign, binary, case, collate, column...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `package/lib/index-definition.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.317)
- **Top Global Matches:** file_cluster_15: 6.317, file_cluster_9: 7.659, file_cluster_16: 8.337
- **Magnitude:** 102.1 | **LOC:** 106 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 10.99; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (76.5%), Guard Balance (formerly Safety Score) (72.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `indexOptionToSQL` **(Compute Cores)** (Impact: 20.3)
  * `indexTypeAndOptionToSQL` **(Compute Cores)** (Impact: 9.5)
  * `indexTypeToSQL` **(Parameter Forwarders)** (Impact: 3.2)
  * `indexOptionListToSQL` **(Parameter Forwarders)** (Impact: 3.0)
  * `indexDefinitionToSQL` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 62
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 24`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.99
  * `Betweenness (structural):` 0.00436 | `Closeness (structural):` 0.231429
  * `Imports (Out-Degree: 2):` expr, util
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/parser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.885)
- **Top Global Matches:** file_cluster_12: 6.885, file_cluster_15: 6.979, file_cluster_10: 8.208
- **Magnitude:** 84.14 | **LOC:** 88 | **CtrlFlow:** 32.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 3.579; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `whiteListCheck` **(Compute Cores)** (Impact: 21.4)
  * `parse` **(Compute Cores)** (Impact: 9.1)
  * `columnsToSQL` **(Callbacks & Closures)** (Impact: 6.3)
  * `_interopRequireDefault` **(Compute Cores)** (Impact: 5.7)
  * `astify` **(Parameter Forwarders)** (Impact: 3.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 9`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 3.579
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` column, expr, parser.all, sql, util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/insert.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.244)
- **Top Global Matches:** file_cluster_15: 6.244, file_cluster_10: 7.099, file_cluster_2: 8.348
- **Magnitude:** 77.1 | **LOC:** 120 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 18.448; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.6%), Complexity Load (formerly Cognitive Load) (60.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `insertToSQL` **(Compute Cores)** (Impact: 8.5)
  * `conflictActionToSQL` **(Compute Cores)** (Impact: 6.6)
  * `partitionToSQL` **(Defensive Guards)** (Impact: 6.4)
  * `conflictTargetToSQL` **(Compute Cores)** (Impact: 6.2)
  * `valuesToSQL` **(Callbacks & Closures)** (Impact: 4.8)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 17`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.448
  * `Betweenness (structural):` 0.010498 | `Closeness (structural):` 0.312741
  * `Imports (Out-Degree: 6):` column, expr, tables, union, update, util
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/show.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.436)
- **Top Global Matches:** file_cluster_9: 7.436, file_cluster_15: 7.826, file_cluster_10: 8.891
- **Magnitude:** 65.76 | **LOC:** 89 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 10.821; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (72.2%), Guard Balance (formerly Safety Score) (62.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `showToSQL` **(Compute Cores)** (Impact: 18.8)
  * `showGrantsForUser` **(Callbacks & Closures)** (Impact: 9.2)
  * `showLikeAndWhereToSQL` **(Compute Cores)** (Impact: 4.8)
  * `showEventToSQL` **(Parameter Forwarders)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 20`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 10`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 10.821
  * `Betweenness (structural):` 0.001878 | `Closeness (structural):` 0.300557
  * `Imports (Out-Degree: 4):` expr, limit, tables, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/binary.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.058)
- **Top Global Matches:** file_cluster_9: 7.058, file_cluster_15: 13.087, file_cluster_16: 13.194
- **Magnitude:** 47.68 | **LOC:** 50 | **CtrlFlow:** 42.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 15.764; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.9%), Guard Balance (formerly Safety Score) (63.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `binaryToSQL` **(Defensive Guards)** (Impact: 22.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 15.764
  * `Betweenness (structural):` 8.1e-05 | `Closeness (structural):` 0.300557
  * `Imports (Out-Degree: 3):` collate, expr, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/aggregation.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.918)
- **Top Global Matches:** file_cluster_9: 6.918, file_cluster_15: 12.973, file_cluster_16: 13.205
- **Magnitude:** 42.9 | **LOC:** 42 | **CtrlFlow:** 45.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 9.977; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (69.0%), Guard Balance (formerly Safety Score) (65.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `aggrToSQL` **(Compute Cores)** (Impact: 18.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 8`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.977
  * `Betweenness (structural):` 0.002413 | `Closeness (structural):` 0.292948
  * `Imports (Out-Degree: 3):` expr, over, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/union.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 10.372)
- **Top Global Matches:** file_cluster_9: 10.372, file_cluster_15: 11.345, file_cluster_16: 11.98
- **Magnitude:** 37.68 | **LOC:** 85 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **18**; blast radius 17.877; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (59.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `multipleToSQL` **(Compute Cores)** (Impact: 9.0)
  * `unionToSQL` **(Compute Cores)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Imports & Includes `import: 18`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 17.877
  * `Betweenness (structural):` 0.122416 | `Closeness (structural):` 0.317025
  * `Imports (Out-Degree: 18):` alter, analyze, command, comment, create, delete, exec, explain...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `package/lib/update.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.04)
- **Top Global Matches:** file_cluster_9: 8.04, file_cluster_15: 8.098, file_cluster_16: 9.695
- **Magnitude:** 36.74 | **LOC:** 62 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 9.37; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (64.5%), Guard Balance (formerly Safety Score) (63.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setToSQL` **(Compute Cores)** (Impact: 12.5)
    * *Intent:* /** */
  * `updateToSQL` **(Parameter Forwarders)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 21
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.37
  * `Betweenness (structural):` 0.003062 | `Closeness (structural):` 0.229137
  * `Imports (Out-Degree: 6):` column, expr, limit, tables, util, with
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/window.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.898)
- **Top Global Matches:** file_cluster_15: 4.898, file_cluster_10: 7.043, file_cluster_2: 7.154
- **Magnitude:** 36.54 | **LOC:** 84 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 14.18; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Guard Balance (formerly Safety Score) (57.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructArgsList` **(Compute Cores)** (Impact: 4.8)
  * `windowFrameExprToSQL` **(Compute Cores)** (Impact: 4.7)
  * `asWindowSpecToSQL` **(Parameter Forwarders)** (Impact: 3.2)
  * `windowSpecificationToSQL` **(Parameter Forwarders)** (Impact: 1.9)
  * `namedWindowExprToSQL` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 15
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 14.18
  * `Betweenness (structural):` 0.002413 | `Closeness (structural):` 0.296703
  * `Imports (Out-Degree: 3):` expr, over, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/case.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.844)
- **Top Global Matches:** file_cluster_15: 6.844, file_cluster_10: 6.903, file_cluster_2: 7.168
- **Magnitude:** 35.76 | **LOC:** 39 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 9.977; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (78.2%), Guard Balance (formerly Safety Score) (68.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `caseToSQL` **(Compute Cores)** (Impact: 8.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 27
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.977
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.292948
  * `Imports (Out-Degree: 1):` expr
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/array-struct.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.621)
- **Top Global Matches:** file_cluster_15: 7.621, file_cluster_9: 8.106, file_cluster_10: 8.432
- **Magnitude:** 35.14 | **LOC:** 63 | **CtrlFlow:** 29.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 9.977; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.5%), Guard Balance (formerly Safety Score) (56.1%), Complexity Load (formerly Cognitive Load) (50.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `arrayStructValueToSQL` **(Compute Cores)** (Impact: 9.2)
  * `arrayExprListToSQL` **(Defensive Guards)** (Impact: 7.7)
  * `arrayStructExprToSQL` **(Compute Cores)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 9.977
  * `Betweenness (structural):` 0.001824 | `Closeness (structural):` 0.292948
  * `Imports (Out-Degree: 4):` column, expr, limit, util
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/constrain.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 6.228)
- **Top Global Matches:** file_cluster_9: 6.228, file_cluster_15: 12.263, file_cluster_16: 12.525
- **Magnitude:** 32.86 | **LOC:** 49 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 19.564; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (79.6%), Guard Balance (formerly Safety Score) (65.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constraintDefinitionToSQL` **(Compute Cores)** (Impact: 9.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 22
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 19.564
  * `Betweenness (structural):` 0.00322 | `Closeness (structural):` 0.262987
  * `Imports (Out-Degree: 3):` column, index-definition, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/sql.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.832)
- **Top Global Matches:** file_cluster_10: 6.832, file_cluster_15: 6.867, file_cluster_2: 8.801
- **Magnitude:** 27.94 | **LOC:** 43 | **CtrlFlow:** 35.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **1**; blast radius 4.936; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.2%), Guard Balance (formerly Safety Score) (55.0%), Complexity Load (formerly Cognitive Load) (51.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `goToSQL` **(Callbacks & Closures)** (Impact: 6.0)
  * `checkSupported` **(Compute Cores)** (Impact: 5.9)
  * `toSQL` **(Defensive Guards)** (Impact: 3.2)
  * `astToSQL` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.936
  * `Betweenness (structural):` 0.001715 | `Closeness (structural):` 0.168926
  * `Imports (Out-Degree: 1):` union
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/collate.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.161)
- **Top Global Matches:** file_cluster_10: 7.161, file_cluster_15: 7.624, file_cluster_2: 7.686
- **Magnitude:** 26.62 | **LOC:** 37 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 102.284; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (76.1%), Guard Balance (formerly Safety Score) (61.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `collateToSQL` **(Defensive Guards)** (Impact: 7.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 6`
* *Architecture:* Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 102.284
  * `Betweenness (structural):` 0.008558 | `Closeness (structural):` 0.345416
  * `Imports (Out-Degree: 2):` expr, util
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `package/lib/delete.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.301)
- **Top Global Matches:** file_cluster_10: 8.301, file_cluster_15: 8.403, file_cluster_2: 8.583
- **Magnitude:** 24.76 | **LOC:** 44 | **CtrlFlow:** 23.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 4.423; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (71.5%), Guard Balance (formerly Safety Score) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `deleteToSQL` **(Defensive Guards)** (Impact: 6.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 17
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 9`
* *Architecture:* Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.423
  * `Betweenness (structural):` 0.000395 | `Closeness (structural):` 0.216288
  * `Imports (Out-Degree: 6):` column, expr, limit, tables, util, with
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/limit.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.084)
- **Top Global Matches:** file_cluster_15: 6.084, file_cluster_10: 7.464, file_cluster_2: 8.19
- **Magnitude:** 23.68 | **LOC:** 45 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 12.506; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (37.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `limitOffsetToSQL` **(Compute Cores)** (Impact: 6.1)
  * `limitToSQL` **(Compute Cores)** (Impact: 5.9)
  * `composePrefixValSuffix` **(Parameter Forwarders)** (Impact: 3.0)
  * `fetchOffsetToSQL` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 12.506
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.248848
  * `Imports (Out-Degree: 2):` expr, util
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `package/lib/explain.js` (JAVASCRIPT) | Magnitude: 8.32 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `package/lib/sql.js` (JAVASCRIPT) | Magnitude: 27.94 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Branches & Conditionals (branch: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 7)
- `package/lib/delete.js` (JAVASCRIPT) | Magnitude: 24.76 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 40), State Mutation (state_mutation: 9), Branches & Conditionals (branch: 8), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `package/lib/parser.js` (JAVASCRIPT) | Magnitude: 84.14 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Variable Declarations (core_var_decl: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Branches & Conditionals (branch: 18)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `package/lib/interval.js` (JAVASCRIPT) | Magnitude: 8.46 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `package/lib/case.js` (JAVASCRIPT) | Magnitude: 35.76 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Branches & Conditionals (branch: 10), State Mutation (state_mutation: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `package/lib/assign.js` (JAVASCRIPT) | Magnitude: 9.72 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Branches & Conditionals (branch: 6), Calls & Signatures With Arguments (args: 3), State Mutation (state_mutation: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `package/lib/update.js` (JAVASCRIPT) | Magnitude: 36.74 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Branches & Conditionals (branch: 11), Variable Declarations (core_var_decl: 8), State Mutation (state_mutation: 7)
- `package/lib/expr.js` (JAVASCRIPT) | Magnitude: 105.46 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 145), Branches & Conditionals (branch: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Variable Declarations (core_var_decl: 20)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/lib/expr.js` -> **Severity: 28.554** (Bridge: 0.2856 * Flux: 99.9925%)
- `package/lib/union.js` -> **Severity: 12.226** (Bridge: 0.1224 * Flux: 99.8705%)
- `package/lib/column.js` -> **Severity: 4.584** (Bridge: 0.0458 * Flux: 99.9999%)
- `package/lib/select.js` -> **Severity: 2.113** (Bridge: 0.0211 * Flux: 100.0%)
- `package/lib/util.js` -> **Severity: 1.974** (Bridge: 0.0197 * Flux: 99.998%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/lib/util.js` -> **Severity: 39.663** (Embedded: 0.609 * Error Risk: 65.1252%)
- `package/lib/expr.js` -> **Severity: 32.887** (Embedded: 0.526 * Error Risk: 62.5253%)
- `package/lib/column.js` -> **Severity: 28.039** (Embedded: 0.4133 * Error Risk: 67.8473%)
- `package/lib/tables.js` -> **Severity: 26.044** (Embedded: 0.3794 * Error Risk: 68.6459%)
- `package/lib/select.js` -> **Severity: 22.626** (Embedded: 0.3127 * Error Risk: 72.3462%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/lib/expr.js` -> **Severity: 14301.5** (Blast Radius: 143.015 * Doc Risk: 100.0%)
- `package/lib/util.js` -> **Severity: 13713.392** (Blast Radius: 155.834 * Doc Risk: 88.0%)
- `package/lib/collate.js` -> **Severity: 10228.4** (Blast Radius: 102.284 * Doc Risk: 100.0%)
- `package/lib/column.js` -> **Severity: 10205.25** (Blast Radius: 109.342 * Doc Risk: 93.3333%)
- `package/lib/tables.js` -> **Severity: 3456.962** (Blast Radius: 40.855 * Doc Risk: 84.6154%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 708 call pairs -- scoped 16.1%, unique 0.0%, ambiguous 0.0%, external 83.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 708 | 16.1% | 0.0% | 0.0% | 83.9% |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pegjs | 1 | 1 | 0 |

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
