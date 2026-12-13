# ARCHITECTURAL_BRIEF: vscode-languageserver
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
- **Scope:** 60 analyzed artifact(s), 2830 LOC.
- **Load-bearing artifact:** `package/lib/common/server.js` -- 20 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/lib/common/server.js` -- pulls in 18 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/lib/common/server.js` at magnitude 620.44 (structural weight, not risk).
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
| Total Artifacts | 61 |
| Analyzed Artifacts (Scanned) | 60 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1 |
| Total LOC | 2830 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 98.4% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4041 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5555 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.1642 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 5 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 28 | 2481 | 46.7% |
| TYPESCRIPT | 27 | 347 | 45.0% |
| PLAINTEXT | 3 | 0 | 5.0% |
| MARKDOWN | 1 | 0 | 1.7% |
| BATCH | 1 | 2 | 1.7% |

## 4.1 SOURCE ENCODINGS
All 60 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 25%, Callbacks & Closures Files 20%, Generic / Templated Code Files 20%, Large Core Modules (3) 12%, Declarative / Non-Code 7%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 56 | 93.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 6.7% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1*

**Composition by Extension & Reason:**
- `.ts`: 1x Excluded (Saturation: Line 1 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 15.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 87.6 | 31.0 | 49.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 32.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 10.7 | 2.4 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 27.9 | 10.2 | 5.6 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 90.6 | 10.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 7.7 | 0.1 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 51.2 | 71.7 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 4 | 2 | 0 | `package/lib/common/textDocuments.js` |
| cleanup | 8 | 5 | 0 | `package/lib/common/progress.js` |
| guards | 93 | 15 | 7 | `package/lib/common/textDocuments.d.ts` |
| danger | 93 | 29 | 2 | `package/lib/node/main.js` |
| concurrency | 44 | 13 | 1 | `package/lib/common/server.js` |
| connectivity | 351 | 51 | 11 | `package/lib/common/server.js` |
| io | 15 | 2 | 0 | `package/bin/installServerIntoExtension` |
| crypto | 0 | 0 | 0 | - |
| ipc | 0 | 0 | 0 | - |
| time | 1 | 1 | 0 | `package/lib/common/semanticTokens.js` |
| serialization | 1 | 1 | 0 | `package/lib/node/files.js` |
| regex | 5 | 4 | 0 | `package/lib/common/utils/uuid.js` |
| events | 16 | 3 | 0 | `package/lib/node/main.js` |
| tests | 0 | 0 | 0 | - |
| docs | 88 | 22 | 4 | `package/lib/common/textDocuments.d.ts` |
| debt | 75 | 6 | 0 | `package/lib/common/server.js` |
| mutation | 630 | 30 | 32 | `package/lib/common/server.js` |
| dead_code | 98 | 20 | 6 | `package/lib/common/textDocuments.d.ts` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/bin/installServerIntoExtension` (Hits: 11)
- `package/lib/node/files.js` (Hits: 4)
- `package/License.txt` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **server.js** (`package/lib/common/server.js`) — 20 inbound connections
2. **api.js** (`package/lib/common/api.js`) — 4 inbound connections
3. **textDocuments.js** (`package/lib/common/textDocuments.js`) — 4 inbound connections
4. **notebook.js** (`package/lib/common/notebook.js`) — 3 inbound connections
5. **semanticTokens.js** (`package/lib/common/semanticTokens.js`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **server.js** (`package/lib/common/server.js`) — 18 outbound dependencies
2. **api.d.ts** (`package/lib/common/api.d.ts`) — 7 outbound dependencies
3. **api.js** (`package/lib/common/api.js`) — 6 outbound dependencies
4. **main.js** (`package/lib/node/main.js`) — 6 outbound dependencies
5. **main.d.ts** (`package/lib/node/main.d.ts`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `createConnection` **(Callbacks & Closures)** (@ `package/lib/common/server.js`) -> Impact: **102.1** | LOC: 242
- `_createConnection` **(Many-Argument Workhorses)** (@ `package/lib/node/main.js`) -> Impact: **62.0** | LOC: 78
- `listen` **(Compute Cores)** (@ `package/lib/common/notebook.js`) -> Impact: **49.7** | LOC: 118
  * *Intent:* /** * Listens for `low level` notification on the given connection to * update the notebook documents managed by this instance. * * Please note that t...
- `resolve` **(Many-Argument Workhorses)** (@ `package/lib/node/files.js`) -> Impact: **25.9** | LOC: 70
- `computeDiff` **(I/O & Config Routines)** (@ `package/lib/common/semanticTokens.js`) -> Impact: **21.4** | LOC: 48
- `listen` **(Callbacks & Closures)** (@ `package/lib/common/textDocuments.js`) -> Impact: **18.5** | LOC: 58
  * *Intent:* /** * Listens for `low level` notification on the given connection to * update the text documents managed by this instance. * * Please note that the c...
- `patchConsole` **(Compute Cores)** (@ `package/lib/node/main.js`) -> Impact: **15.6** | LOC: 57
- `ConfigurationFeature` **(Defensive Guards)** (@ `package/lib/common/configuration.js`) -> Impact: **15.5** | LOC: 28
- `createConnection` **(Many-Argument Workhorses)** (@ `package/lib/browser/main.js`) -> Impact: **14.6** | LOC: 24
- `createConnection` **(Many-Argument Workhorses)** (@ `package/lib/node/main.js`) -> Impact: **14.5** | LOC: 21

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **I/O & Config Routines**: dominated by I/O and configuration handling
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/lib/common` | 37 | 1447.57 | 13.62% | 38.88% |
| `package/lib/node` | 6 | 493.69 | 26.79% | 32.84% |
| `package/lib/common/utils` | 4 | 95.63 | 15.94% | 50.0% |
| `package/lib/browser` | 2 | 66.69 | 51.21% | 0.0% |
| `package` | 9 | 42.96 | 0.0% | 0.0% |
| `package/bin` | 1 | 28.22 | 33.07% | 0.0% |
| `package/typings` | 1 | 0.53 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/lib/common/notebook.d.ts` -> **100.0%** Exposure
- `package/lib/common/semanticTokens.d.ts` -> **100.0%** Exposure
- `package/lib/common/textDocuments.d.ts` -> **100.0%** Exposure
- `package/lib/node/files.d.ts` -> **100.0%** Exposure
- `package/lib/common/server.js` -> **99.9996%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/lib/browser/main.js` -> **100.0%** Exposure
- `package/lib/common/api.js` -> **100.0%** Exposure
- `package/lib/common/notebook.js` -> **100.0%** Exposure
- `package/lib/common/progress.js` -> **100.0%** Exposure
- `package/lib/common/semanticTokens.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/lib/common/server.js` -> **0** Orphaned Functions | **43** Duplicates
- `package/lib/common/textDocuments.d.ts` -> **18** Orphaned Functions | **0** Duplicates
- `package/lib/common/notebook.d.ts` -> **15** Orphaned Functions | **0** Duplicates
- `package/lib/common/semanticTokens.d.ts` -> **10** Orphaned Functions | **0** Duplicates
- `package/lib/common/progress.d.ts` -> **7** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `49` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/lib/common/server.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.94)
- **Top Global Matches:** file_cluster_10: 8.94, file_cluster_15: 9.966, file_cluster_11: 10.316
- **Magnitude:** 620.44 | **LOC:** 750 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **18**; blast radius 148.406; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (100.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 97.5124% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createConnection` **(Callbacks & Closures)** (Impact: 102.1)
  * `combine` **(Compute Cores)** (Impact: 12.6)
  * `combineFeatures` **(Compute Cores)** (Impact: 11.6)
  * `register` **(Compute Cores)** (Impact: 10.6)
  * `registerSingle1` **(Callbacks & Closures)** (Impact: 8.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 31
* *State Mutation (weighted view):* 81
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 253`, Calls & Signatures With Arguments `args: 212`, Function Declarations `func_start: 149`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 57`, Commented-Out Code `dead_code: 1`, Duplicated Logic `duplicate_logic: 43`
* *Architecture:* Public / Exported Surface `api: 82`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 148.406
  * `Betweenness (structural):` 0.127557 | `Closeness (structural):` 0.336989
  * `Imports (Out-Degree: 17):` callHierarchy, configuration, diagnostic, fileOperations, foldingRange, inlayHint, inlineValue, linkedEditingRange...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `package/lib/node/main.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.093)
- **Top Global Matches:** file_cluster_12: 8.093, file_cluster_4: 9.01, file_cluster_7: 10.647
- **Magnitude:** 298.7 | **LOC:** 275 | **CtrlFlow:** 24.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 25.136; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_createConnection` **(Many-Argument Workhorses)** (Impact: 62.0)
  * `patchConsole` **(Compute Cores)** (Impact: 15.6)
  * `createConnection` **(Many-Argument Workhorses)** (Impact: 14.5)
  * `setupExitTimer` **(Defensive Guards)** (Impact: 9.8)
  * `assert` **(Compute Cores)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 39 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 7
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 53`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 50`
* *Architecture:* Public / Exported Surface `api: 5`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.136
  * `Betweenness (structural):` 0.012858 | `Closeness (structural):` 0.033898
  * `Imports (Out-Degree: 4):` api, server, is, files, node:util, node
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/common/notebook.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.756)
- **Top Global Matches:** file_cluster_10: 7.756, file_cluster_15: 8.19, file_cluster_11: 8.47
- **Magnitude:** 215.48 | **LOC:** 253 | **CtrlFlow:** 16.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 25.853; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (69.1%)
- **Documentation Coverage:** 95.2381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listen` **(Compute Cores)** (Impact: 49.7)
    * *Intent:* /** * Listens for `low level` notification on the given connection to * update the notebook document...
  * `constructor` **(State Mutators)** (Impact: 4.9)
  * `findNotebookDocumentForCell` **(Compute Cores)** (Impact: 4.5)
  * `updateCellMap` **(State Mutators)** (Impact: 3.1)
  * `openTextDocument` **(State Mutators)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 30`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.853
  * `Betweenness (structural):` 0.004676 | `Closeness (structural):` 0.224653
  * `Imports (Out-Degree: 1):` textDocuments, vscode-languageserver-protocol
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/node/files.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.057)
- **Top Global Matches:** file_cluster_12: 8.057, file_cluster_9: 8.547, file_cluster_15: 10.098
- **Magnitude:** 176.02 | **LOC:** 263 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 16.629; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (78.8%), Concurrency Surface (formerly Concurrency) (68.1%)
- **Documentation Coverage:** 70.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolve` **(Many-Argument Workhorses)** (Impact: 25.9)
  * `resolveModulePath` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `uriToFilePath` **(Compute Cores)** (Impact: 13.8)
    * *Intent:* /** * complete implementation of handling VS Code URIs. */
  * `resolveGlobalNodePath` **(Defensive Guards)** (Impact: 13.5)
    * *Intent:* /** * Resolve the global npm package path. * implement this themselves since they know best what kin...
  * `resolveGlobalYarnPath` **(Defensive Guards)** (Impact: 12.1)
    * *Intent:* /* * Resolve the global yarn pakage path. * implement this themselves since they know best what kind...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 17 instances
* *Async & Concurrency (weighted view):* 9
* *State Mutation (weighted view):* 56
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 35`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 22`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.629
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.045198
  * `Imports (Out-Degree: 0):` child_process, fs, path, url
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/common/semanticTokens.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.036)
- **Top Global Matches:** file_cluster_4: 8.036, file_cluster_10: 9.249, file_cluster_12: 9.686
- **Magnitude:** 125.54 | **LOC:** 155 | **CtrlFlow:** 15.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **1**; blast radius 25.853; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.4%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (70.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `computeDiff` **(I/O & Config Routines)** (Impact: 21.4)
  * `push` **(Many-Argument Workhorses)** (Impact: 8.2)
  * `buildEdits` **(Interface Declarations)** (Impact: 3.5)
  * `previousResult` **(State Mutators)** (Impact: 3.1)
  * `SemanticTokensFeature` **(Callbacks & Closures)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 16`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 25.853
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.224653
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/common/progress.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.472)
- **Top Global Matches:** file_cluster_15: 6.472, file_cluster_12: 6.794, file_cluster_11: 6.846
- **Magnitude:** 114.6 | **LOC:** 160 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 18.049; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ProgressFeature` **(Defensive Guards)** (Impact: 13.3)
  * `report` **(Compute Cores)** (Impact: 7.7)
  * `initialize` **(Defensive Guards)** (Impact: 6.3)
  * `attachWorkDone` **(Compute Cores)** (Impact: 5.6)
  * `attachPartialResult` **(Compute Cores)** (Impact: 5.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 36`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 19`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 9`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 18.049
  * `Betweenness (structural):` 0.000146 | `Closeness (structural):` 0.205932
  * `Imports (Out-Degree: 1):` uuid, vscode-languageserver-protocol
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/common/textDocuments.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.373)
- **Top Global Matches:** file_cluster_12: 7.373, file_cluster_11: 7.9, file_cluster_10: 7.972
- **Magnitude:** 76.32 | **LOC:** 173 | **CtrlFlow:** 9.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **1**; blast radius 44.362; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (65.7%), Guard Balance (formerly Safety Score) (62.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listen` **(Callbacks & Closures)** (Impact: 18.5)
    * *Intent:* /** * Listens for `low level` notification on the given connection to * update the text documents ma...
  * `constructor` **(State Mutators)** (Impact: 1.9)
    * *Intent:* /** * Create a new text document manager. */
  * `onWillSaveWaitUntil` **(State Mutators)** (Impact: 1.6)
    * *Intent:* /** * Sets a handler that will be called if a participant wants to provide * edits during a text doc...
  * `get` **(Parameter Forwarders)** (Impact: 1.6)
    * *Intent:* /** * Returns the document for the given URI. Returns undefined if * the document is not managed by ...
  * `onDidOpen` **(Interface Declarations)** (Impact: 1.1)
    * *Intent:* /** * An event that fires when a text document managed by this manager * has been opened. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 11`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 21`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 12`, Immutability (const/readonly/final) `immutability_locks: 6`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 44.362
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.187157
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/browser/main.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.658)
- **Top Global Matches:** file_cluster_12: 7.658, file_cluster_7: 8.688, file_cluster_10: 10.048
- **Magnitude:** 66.06 | **LOC:** 63 | **CtrlFlow:** 32.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 25.136; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.6%), Guard Balance (formerly Safety Score) (76.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createConnection` **(Many-Argument Workhorses)** (Impact: 14.6)
  * `shutdownReceived` **(State Mutators)** (Impact: 1.6)
  * `connectionFactory` **(Callbacks & Closures)** (Impact: 1.6)
  * `initialize` **(Callbacks & Closures)** (Impact: 1.5)
  * `exit` **(Callbacks & Closures)** (Impact: 1.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 16`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 3`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 25.136
  * `Betweenness (structural):` 0.012274 | `Closeness (structural):` 0.033898
  * `Imports (Out-Degree: 1):` api, browser
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/common/utils/is.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.438)
- **Top Global Matches:** file_cluster_12: 6.438, file_cluster_7: 8.243, file_cluster_15: 8.976
- **Magnitude:** 52.18 | **LOC:** 44 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 36.291; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (95.7%), Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `typedArray` **(Defensive Guards)** (Impact: 3.6)
  * `boolean` **(Parameter Forwarders)** (Impact: 3.0)
  * `string` **(Parameter Forwarders)** (Impact: 3.0)
  * `number` **(Parameter Forwarders)** (Impact: 3.0)
  * `stringArray` **(Callbacks & Closures)** (Impact: 3.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 36.291
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.225223
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/common/workspaceFolder.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.64)
- **Top Global Matches:** file_cluster_12: 6.64, file_cluster_7: 8.739, file_cluster_10: 9.261
- **Magnitude:** 44.0 | **LOC:** 45 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (60.2%), Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `WorkspaceFoldersFeature` **(Defensive Guards)** (Impact: 11.6)
  * `initialize` **(Callbacks & Closures)** (Impact: 4.7)
  * `onDidChangeWorkspaceFolders` **(I/O & Config Routines)** (Impact: 4.5)
  * `fillServerCapabilities` **(Defensive Guards)** (Impact: 3.1)
  * `constructor` **(Interface Declarations)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/common/utils/uuid.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 6.466)
- **Top Global Matches:** file_cluster_11: 6.466, file_cluster_12: 6.469, file_cluster_15: 7.016
- **Magnitude:** 41.6 | **LOC:** 98 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 32.071; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (66.0%), Guard Balance (formerly Safety Score) (57.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Parameter Forwarders)** (Impact: 3.1)
    * *Intent:* /** * Parses a UUID that is of the format xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx. */
  * `constructor` **(I/O & Config Routines)** (Impact: 2.0)
  * `constructor` **(State Mutators)** (Impact: 1.6)
  * `equals` **(Parameter Forwarders)** (Impact: 1.6)
  * `_oneOf` **(Parameter Forwarders)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 11`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 32.071
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.214325
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/common/configuration.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 9.005)
- **Top Global Matches:** file_cluster_9: 9.005, file_cluster_12: 9.427, file_cluster_7: 11.256
- **Magnitude:** 40.88 | **LOC:** 39 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 16.73; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (79.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.3%), Connectivity (formerly Api Exposure) (40.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ConfigurationFeature` **(Defensive Guards)** (Impact: 15.5)
  * `_getConfiguration` **(Defensive Guards)** (Impact: 9.1)
  * `getConfiguration` **(Compute Cores)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 1):` is, vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/common/api.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.571)
- **Top Global Matches:** file_cluster_12: 8.571, file_cluster_7: 8.629, file_cluster_10: 9.801
- **Magnitude:** 34.66 | **LOC:** 38 | **CtrlFlow:** 45.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 45.909; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (61.9%), Connectivity (formerly Api Exposure) (60.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 45.909
  * `Betweenness (structural):` 0.026885 | `Closeness (structural):` 0.090395
  * `Imports (Out-Degree: 5):` inlineCompletion.proposed, notebook, semanticTokens, server, textDocuments, vscode-languageserver-protocol
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/bin/installServerIntoExtension` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.878)
- **Top Global Matches:** file_cluster_12: 7.878, file_cluster_2: 8.07, file_cluster_7: 8.939
- **Magnitude:** 28.22 | **LOC:** 74 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 9.309; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Guard Balance (formerly Safety Score) (87.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 4`
* *Architecture:* File & Network I/O `io: 11`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.309
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` child_process, fs, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/common/fileOperations.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.916)
- **Top Global Matches:** file_cluster_10: 7.916, file_cluster_12: 7.927, file_cluster_7: 8.603
- **Magnitude:** 24.08 | **LOC:** 44 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (63.6%), Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FileOperationsFeature` **(Callbacks & Closures)** (Impact: 3.1)
  * `onDidCreateFiles` **(Callbacks & Closures)** (Impact: 1.7)
  * `onDidRenameFiles` **(Callbacks & Closures)** (Impact: 1.7)
  * `onDidDeleteFiles` **(Callbacks & Closures)** (Impact: 1.7)
  * `onWillCreateFiles` **(Callbacks & Closures)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/common/callHierarchy.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.35)
- **Top Global Matches:** file_cluster_12: 8.35, file_cluster_7: 8.397, file_cluster_10: 8.908
- **Magnitude:** 18.4 | **LOC:** 35 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (56.4%), Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CallHierarchyFeature` **(Callbacks & Closures)** (Impact: 2.7)
  * `callHierarchy` **(Callbacks & Closures)** (Impact: 2.0)
  * `onPrepare` **(Callbacks & Closures)** (Impact: 1.7)
  * `onIncomingCalls` **(Callbacks & Closures)** (Impact: 1.7)
  * `onOutgoingCalls` **(Callbacks & Closures)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/common/typeHierarchy.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.35)
- **Top Global Matches:** file_cluster_12: 8.35, file_cluster_7: 8.397, file_cluster_10: 8.908
- **Magnitude:** 18.4 | **LOC:** 35 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (56.4%), Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TypeHierarchyFeature` **(Callbacks & Closures)** (Impact: 2.7)
  * `typeHierarchy` **(Callbacks & Closures)** (Impact: 2.0)
  * `onPrepare` **(Callbacks & Closures)** (Impact: 1.7)
  * `onSupertypes` **(Callbacks & Closures)** (Impact: 1.7)
  * `onSubtypes` **(Callbacks & Closures)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/common/diagnostic.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.17)
- **Top Global Matches:** file_cluster_7: 8.17, file_cluster_12: 8.494, file_cluster_10: 9.423
- **Magnitude:** 17.42 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (56.4%), Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `DiagnosticFeature` **(Callbacks & Closures)** (Impact: 2.5)
  * `diagnostics` **(Callbacks & Closures)** (Impact: 1.9)
  * `on` **(Callbacks & Closures)** (Impact: 1.7)
  * `onWorkspace` **(Callbacks & Closures)** (Impact: 1.7)
  * `refresh` **(Callbacks & Closures)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/common/inlayHint.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 8.31)
- **Top Global Matches:** file_cluster_7: 8.31, file_cluster_12: 8.625, file_cluster_10: 9.537
- **Magnitude:** 17.42 | **LOC:** 31 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (56.4%), Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `InlayHintFeature` **(Callbacks & Closures)** (Impact: 2.5)
  * `inlayHint` **(Callbacks & Closures)** (Impact: 1.9)
  * `on` **(Callbacks & Closures)** (Impact: 1.7)
  * `resolve` **(Callbacks & Closures)** (Impact: 1.7)
  * `refresh` **(Callbacks & Closures)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/node/resolve.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.734)
- **Top Global Matches:** file_cluster_10: 5.734, file_cluster_2: 6.289, file_cluster_17: 7.268
- **Magnitude:** 15.3 | **LOC:** 20 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (6.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 9.309
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/common/foldingRange.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.716)
- **Top Global Matches:** file_cluster_7: 7.716, file_cluster_12: 8.508, file_cluster_10: 10.019
- **Magnitude:** 14.14 | **LOC:** 27 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.6%), Connectivity (formerly Api Exposure) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `FoldingRangeFeature` **(Callbacks & Closures)** (Impact: 2.3)
  * `on` **(Callbacks & Closures)** (Impact: 1.7)
  * `foldingRange` **(Callbacks & Closures)** (Impact: 1.6)
  * `refresh` **(Callbacks & Closures)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/common/inlineValue.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.721)
- **Top Global Matches:** file_cluster_7: 7.721, file_cluster_12: 8.631, file_cluster_5: 10.144
- **Magnitude:** 14.02 | **LOC:** 26 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.6%), Connectivity (formerly Api Exposure) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `InlineValueFeature` **(Callbacks & Closures)** (Impact: 2.2)
  * `on` **(Callbacks & Closures)** (Impact: 1.7)
  * `inlineValue` **(Callbacks & Closures)** (Impact: 1.6)
  * `refresh` **(Callbacks & Closures)** (Impact: 1.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/browser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.45)
- **Top Global Matches:** file_cluster_2: 3.45, file_cluster_17: 5.342, file_cluster_13: 6.422
- **Magnitude:** 13.04 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 9.309; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.309
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` main
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/node.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.45)
- **Top Global Matches:** file_cluster_2: 3.45, file_cluster_17: 5.342, file_cluster_13: 6.422
- **Magnitude:** 13.04 | **LOC:** 7 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 9.309; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Connectivity (formerly Api Exposure) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 9.309
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` main
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/common/moniker.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.461)
- **Top Global Matches:** file_cluster_7: 7.461, file_cluster_12: 8.658, file_cluster_5: 10.055
- **Magnitude:** 11.68 | **LOC:** 24 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 16.73; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (46.6%), Mutation Surface (formerly State Flux) (35.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `MonikerFeature` **(Callbacks & Closures)** (Impact: 2.1)
  * `on` **(Callbacks & Closures)** (Impact: 1.7)
  * `moniker` **(Callbacks & Closures)** (Impact: 1.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.73
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.202556
  * `Imports (Out-Degree: 0):` vscode-languageserver-protocol
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `package/lib/common/fileOperations.js` (JAVASCRIPT) | Magnitude: 24.08 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Calls & Signatures With Arguments (args: 13), Public / Exported Surface (api: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `package/lib/common/utils/uuid.js` (JAVASCRIPT) | Magnitude: 41.6 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 11), Calls & Signatures With Arguments (args: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `package/lib/common/callHierarchy.js` (JAVASCRIPT) | Magnitude: 18.4 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 8), Closures & Lambdas (closures: 7)
- `package/lib/common/typeHierarchy.js` (JAVASCRIPT) | Magnitude: 18.4 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Calls & Signatures With Arguments (args: 8), Closures & Lambdas (closures: 7)
- `package/lib/common/api.js` (JAVASCRIPT) | Magnitude: 34.66 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Short-Circuit Boolean Operators (short_circuit: 8), Calls & Signatures With Arguments (args: 8)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/lib/common/server.js` -> **Severity: 12.756** (Bridge: 0.1276 * Flux: 100.0%)
- `package/lib/common/api.js` -> **Severity: 2.688** (Bridge: 0.0269 * Flux: 100.0%)
- `package/lib/node/main.js` -> **Severity: 1.286** (Bridge: 0.0129 * Flux: 100.0%)
- `package/lib/browser/main.js` -> **Severity: 1.227** (Bridge: 0.0123 * Flux: 100.0%)
- `package/lib/common/notebook.js` -> **Severity: 0.468** (Bridge: 0.0047 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/lib/common/server.js` -> **Severity: 18.484** (Embedded: 0.337 * Error Risk: 54.8499%)
- `package/lib/common/notebook.js` -> **Severity: 15.124** (Embedded: 0.2247 * Error Risk: 67.3231%)
- `package/lib/common/semanticTokens.js` -> **Severity: 14.804** (Embedded: 0.2247 * Error Risk: 65.8964%)
- `package/lib/common/utils/is.js` -> **Severity: 12.701** (Embedded: 0.2252 * Error Risk: 56.3934%)
- `package/lib/common/utils/uuid.js` -> **Severity: 12.297** (Embedded: 0.2143 * Error Risk: 57.3744%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/lib/common/server.js` -> **Severity: 14471.425** (Blast Radius: 148.406 * Doc Risk: 97.5124%)
- `package/lib/common/utils/is.js` -> **Severity: 3629.1** (Blast Radius: 36.291 * Doc Risk: 100.0%)
- `package/lib/common/utils/uuid.js` -> **Severity: 2623.991** (Blast Radius: 32.071 * Doc Risk: 81.8182%)
- `package/lib/common/semanticTokens.js` -> **Severity: 2585.3** (Blast Radius: 25.853 * Doc Risk: 100.0%)
- `package/lib/browser/main.js` -> **Severity: 2513.6** (Blast Radius: 25.136 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 594 call pairs -- scoped 17.2%, unique 0.0%, ambiguous 20.5%, external 62.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 594 | 17.2% | 0.0% | 20.5% | 62.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 45 source files by call graph, 0 headers by include count, 15 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/lib/node/files.js` | 13 | 55 | 1 |
| `package/lib/common/server.js` | 11 (+5 possible) | 17 | 13 |
| `package/lib/common/textDocuments.js` | 4 | 8 | 1 |
| `package/lib/common/semanticTokens.js` | 3 | 4 | 6 |
| `package/lib/common/utils/is.js` | 3 | 12 | 6 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| vscode-languageserver-protocol | 41 | 41 | 0 |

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
