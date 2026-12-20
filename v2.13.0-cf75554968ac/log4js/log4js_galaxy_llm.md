# ARCHITECTURAL_BRIEF: log4js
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
- **Scope:** 32 analyzed artifact(s), 2745 LOC.
- **Load-bearing artifact:** `package/lib/configuration.js` -- 6 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/lib/appenders/index.js` -- pulls in 18 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/lib/layouts.js` at magnitude 346.32 (structural weight, not risk).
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
| Total Artifacts | 33 |
| Analyzed Artifacts (Scanned) | 32 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1 |
| Total LOC | 2745 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 97.0% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3291 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.5554 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6818 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 4 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 27 | 2440 | 84.4% |
| MARKDOWN | 3 | 0 | 9.4% |
| PLAINTEXT | 1 | 0 | 3.1% |
| TYPESCRIPT | 1 | 305 | 3.1% |

## 4.1 SOURCE ENCODINGS
All 32 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Callbacks & Closures Files 25%, Large Core Modules (3) 22%, Parameter Forwarders Files 22%, Data / Markup / Trivial 16%, Compute Cores Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 28 | 87.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 12.5% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 83.0 | 29.9 | 24.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 56.6 | 57.4 | 52.9 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 10.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 30.2 | 2.6 | 80.0 |
| Connectivity (formerly API Exposure) | 0.0 | 49.2 | 20.3 | 20.1 | 20.1 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 92.3 | 8.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 82.1 | 98.8 | 91.7 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.1 | 0.3 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 86.2 | 97.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 3 | 3 | 0 | `package/lib/LoggingEvent.js` |
| cleanup | 5 | 4 | 1 | `package/lib/appenders/multiFile.js` |
| guards | 31 | 11 | 3 | `package/lib/appenders/fileSync.js` |
| danger | 74 | 14 | 4 | `package/types/log4js.d.ts` |
| concurrency | 6 | 3 | 0 | `package/lib/appenders/multiFile.js` |
| connectivity | 106 | 27 | 5 | `package/types/log4js.d.ts` |
| io | 13 | 2 | 0 | `package/lib/appenders/fileSync.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 18 | 3 | 0 | `package/lib/clustering.js` |
| time | 10 | 4 | 1 | `package/lib/connect-logger.js` |
| serialization | 1 | 1 | 0 | `package/lib/log4js.js` |
| regex | 22 | 8 | 2 | `package/lib/connect-logger.js` |
| events | 37 | 11 | 4 | `package/lib/appenders/multiprocess.js` |
| tests | 0 | 0 | 0 | - |
| docs | 45 | 13 | 5 | `package/types/log4js.d.ts` |
| debt | 8 | 6 | 1 | `package/lib/logger.js` |
| mutation | 656 | 27 | 43 | `package/lib/layouts.js` |
| dead_code | 32 | 5 | 1 | `package/types/log4js.d.ts` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/lib/appenders/fileSync.js` (Hits: 11)
- `package/lib/log4js.js` (Hits: 2)
- `package/CHANGELOG.md` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **configuration.js** (`package/lib/configuration.js`) — 6 inbound connections
2. **levels.js** (`package/lib/levels.js`) — 6 inbound connections
3. **LoggingEvent.js** (`package/lib/LoggingEvent.js`) — 4 inbound connections
4. **clustering.js** (`package/lib/clustering.js`) — 4 inbound connections
5. **dateFile.js** (`package/lib/appenders/dateFile.js`) — 2 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.js** (`package/lib/appenders/index.js`) — 18 outbound dependencies
2. **log4js.js** (`package/lib/log4js.js`) — 12 outbound dependencies
3. **layouts.js** (`package/lib/layouts.js`) — 6 outbound dependencies
4. **logger.js** (`package/lib/logger.js`) — 6 outbound dependencies
5. **file.js** (`package/lib/appenders/file.js`) — 4 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `patternLayout` **(Many-Argument Workhorses)** (@ `package/lib/layouts.js`) -> Impact: **100.6** | LOC: 314
  * *Intent:* * The key represents the token name whereas the value can be a string or function * which is called to extract the value to put in the log message. If...
- `getLogger` **(Compute Cores)** (@ `package/lib/connect-logger.js`) -> Impact: **49.2** | LOC: 83
  * *Intent:* * - `:response-time` * - `:remote-addr` * - `:date` * - `:method` * - `:url` * - `:referrer` * - `:user-agent` * - `:status` * */
- `fileAppender` **(Many-Argument Workhorses)** (@ `package/lib/appenders/file.js`) -> Impact: **47.6** | LOC: 105
  * *Intent:* /** * File Appender writing the logs to a text file. Supports rolling of logs by size. * * (defaults to basicLayout). * if not provided then logs won'...
- `assembleTokens` **(Many-Argument Workhorses)** (@ `package/lib/connect-logger.js`) -> Impact: **39.8** | LOC: 76
  * *Intent:* /** * Adds custom {token, replacement} objects to defaults, * overwriting the defaults if any tokens clash * * [{ token: string-or-regexp, replacement...
- `fileAppender` **(Many-Argument Workhorses)** (@ `package/lib/appenders/fileSync.js`) -> Impact: **32.2** | LOC: 61
  * *Intent:* /** * File Appender writing the logs to a text file. Supports rolling of logs by size. * * (defaults to basicLayout). * if not provided then logs won'...
- `configure` **(Compute Cores)** (@ `package/lib/appenders/multiFile.js`) -> Impact: **30.2** | LOC: 84
- `formatAsDate` **(Compute Cores)** (@ `package/lib/layouts.js`) -> Impact: **25.1** | LOC: 52
- `appender` **(Compute Cores)** (@ `package/lib/appenders/tcp.js`) -> Impact: **24.6** | LOC: 76
- `inheritFromParent` **(Many-Argument Workhorses)** (@ `package/lib/categories.js`) -> Impact: **23.9** | LOC: 37
  * *Intent:* /** * Add inherited config to this category. That includes extra appenders from parent, * and level, if none is set on this category. * This is recurs...
- `defaultParseCallStack` **(Many-Argument Workhorses)** (@ `package/lib/logger.js`) -> Impact: **19.8** | LOC: 50
  * *Intent:* /** * */

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/lib` | 10 | 1124.8 | 33.24% | 8.18% |
| `package/lib/appenders` | 17 | 876.82 | 29.27% | 6.09% |
| `package` | 4 | 15.2 | 0.0% | 0.0% |
| `package/types` | 1 | 7.47 | 8.05% | 100.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/types/log4js.d.ts` -> **99.9979%** Exposure
- `package/lib/appenders/tcp-server.js` -> **81.7574%** Exposure
- `package/lib/clusteringBrowser.js` -> **81.7574%** Exposure
- `package/lib/appenders/multiFile.js` -> **21.7467%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/lib/LoggingEvent.js` -> **100.0%** Exposure
- `package/lib/connect-logger.js` -> **100.0%** Exposure
- `package/lib/appenders/multiFile.js` -> **99.9987%** Exposure
- `package/lib/appenders/file.js` -> **99.9982%** Exposure
- `package/lib/appenders/tcp-server.js` -> **99.997%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/types/log4js.d.ts` -> **26** Orphaned Functions | **0** Duplicates
- `package/lib/appenders/tcp-server.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/lib/clusteringBrowser.js` -> **2** Orphaned Functions | **0** Duplicates
- `package/lib/appenders/multiFile.js` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `40` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/lib/layouts.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.762)
- **Top Global Matches:** file_cluster_15: 5.762, file_cluster_11: 7.221, file_cluster_16: 8.131
- **Magnitude:** 346.32 | **LOC:** 487 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **6**; blast radius 24.131; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (58.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 90.1961% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `patternLayout` **(Many-Argument Workhorses)** (Impact: 100.6)
    * *Intent:* * The key represents the token name whereas the value can be a string or function * which is called ...
  * `formatAsDate` **(Compute Cores)** (Impact: 25.1)
  * `fileName` **(Compute Cores)** (Impact: 19.5)
  * `pad` **(Compute Cores)** (Impact: 11.3)
  * `convertFileURLToPath` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* // support for ESM as it uses url instead of path for file /* istanbul ignore next: unsure how to si...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 64
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 42`, Structural Keywords (return/def/void/export) `structural_boundaries: 61`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 44`
* *Risk/State:* State Mutation `state_mutation: 26`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.131
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.073733
  * `Imports (Out-Degree: 0):` date-format, debug, os, path, url, util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/connect-logger.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.405)
- **Top Global Matches:** file_cluster_6: 6.405, file_cluster_4: 11.916, file_cluster_8: 13.927
- **Magnitude:** 245.66 | **LOC:** 324 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 22.438; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%), Complexity Load (formerly Cognitive Load) (51.4%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getLogger` **(Compute Cores)** (Impact: 49.2)
    * *Intent:* * - `:response-time` * - `:remote-addr` * - `:date` * - `:method` * - `:url` * - `:referrer` * - `:u...
  * `assembleTokens` **(Many-Argument Workhorses)** (Impact: 39.8)
    * *Intent:* /** * Adds custom {token, replacement} objects to defaults, * overwriting the defaults if any tokens...
  * `handler` **(I/O & Config Routines)** (Impact: 15.7)
  * `matchRules` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* * logging level. * There are two types of rules: * - RANGE: matches a code within a certain range * ...
  * `createNoLogCondition` **(Defensive Guards)** (Impact: 8.1)
    * *Intent:* * NOT LOGGING http://example.com/hoge.gif and * http://example.com/hoge.gif?fuga and http://example....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 24 instances
* *State Mutation (weighted view):* 89
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 41`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.438
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.032258
  * `Imports (Out-Degree: 1):` levels
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/appenders/fileSync.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.379)
- **Top Global Matches:** file_cluster_12: 6.379, file_cluster_15: 6.853, file_cluster_11: 8.523
- **Magnitude:** 153.92 | **LOC:** 259 | **CtrlFlow:** 13.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 22.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fileAppender` **(Many-Argument Workhorses)** (Impact: 32.2)
    * *Intent:* /** * File Appender writing the logs to a text file. Supports rolling of logs by size. * * (defaults...
  * `touchFile` **(Defensive Guards)** (Impact: 12.2)
  * `mkdir` **(Defensive Guards)** (Impact: 10.0)
    * *Intent:* // attempt to create the directory
  * `roll` **(Defensive Guards)** (Impact: 9.8)
  * `configure` **(Compute Cores)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 36
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 18`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 0):` debug, fs, os, path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/appenders/multiprocess.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.32)
- **Top Global Matches:** file_cluster_15: 6.32, file_cluster_10: 6.931, file_cluster_11: 7.816
- **Magnitude:** 126.96 | **LOC:** 192 | **CtrlFlow:** 12.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 20.681; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Concurrency Surface (formerly Concurrency) (65.1%), Guard Balance (formerly Safety Score) (58.5%)
- **Documentation Coverage:** 88.2353% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `workerAppender` **(Compute Cores)** (Impact: 19.1)
  * `logServer` **(Many-Argument Workhorses)** (Impact: 15.8)
    * *Intent:* /** * Creates a server, listening on config.loggerPort, config.loggerHost. * Output goes to config.a...
  * `configure` **(Many-Argument Workhorses)** (Impact: 9.9)
  * `chunkReceived` **(Compute Cores)** (Impact: 6.3)
  * `shutdown` **(Callbacks & Closures)** (Impact: 6.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 8 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 15`
* *Risk/State:* State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.681
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` LoggingEvent, debug, net
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/logger.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.61)
- **Top Global Matches:** file_cluster_12: 5.61, file_cluster_15: 8.381, file_cluster_7: 8.91
- **Magnitude:** 126.72 | **LOC:** 246 | **CtrlFlow:** 13.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 22.438; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 86.2069% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `defaultParseCallStack` **(Many-Argument Workhorses)** (Impact: 19.8)
    * *Intent:* /** * */
  * `log` **(Compute Cores)** (Impact: 13.1)
  * `_log` **(Defensive Guards)** (Impact: 8.6)
  * `setParseCallStackFunction` **(Compute Cores)** (Impact: 7.5)
  * `callStackLinesToSkip` **(State Mutators)** (Impact: 4.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 19`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 18`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 18`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 22.438
  * `Betweenness (structural):` 0.000538 | `Closeness (structural):` 0.032258
  * `Imports (Out-Degree: 5):` LoggingEvent, categories, clustering, configuration, levels, debug
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/appenders/file.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.154)
- **Top Global Matches:** file_cluster_4: 9.154, file_cluster_6: 9.574, file_cluster_12: 14.278
- **Magnitude:** 116.34 | **LOC:** 155 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 39.952; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.7%), Guard Balance (formerly Safety Score) (65.8%)
- **Documentation Coverage:** 88.8889% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fileAppender` **(Many-Argument Workhorses)** (Impact: 47.6)
    * *Intent:* /** * File Appender writing the logs to a text file. Supports rolling of logs by size. * * (defaults...
  * `app` **(Callbacks & Closures)** (Impact: 7.9)
  * `configure` **(Compute Cores)** (Impact: 6.1)
  * `shutdown` **(Compute Cores)** (Impact: 4.6)
  * `openTheStream` **(Callbacks & Closures)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 39
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 39.952
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.089606
  * `Imports (Out-Degree: 0):` debug, os, path, streamroller
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/LoggingEvent.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.346)
- **Top Global Matches:** file_cluster_12: 6.346, file_cluster_15: 8.26, file_cluster_10: 8.486
- **Magnitude:** 101.1 | **LOC:** 158 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 66.475; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (67.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.7%)
- **Documentation Coverage:** 77.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 16.9)
    * *Intent:* /** * Models a logging event. */
  * `deserialise` **(Defensive Guards)** (Impact: 12.0)
  * `canSerialise` **(Parameter Forwarders)** (Impact: 3.0)
  * `serialise` **(Parameter Forwarders)** (Impact: 3.0)
  * `deserialise` **(Parameter Forwarders)** (Impact: 3.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 52
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 22`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 66.475
  * `Betweenness (structural):` 0.004301 | `Closeness (structural):` 0.143695
  * `Imports (Out-Degree: 1):` levels, flatted
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/appenders/multiFile.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.158)
- **Top Global Matches:** file_cluster_9: 7.158, file_cluster_10: 8.747, file_cluster_15: 9.539
- **Magnitude:** 98.14 | **LOC:** 92 | **CtrlFlow:** 18.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 20.681; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (92.3%), Complexity Load (formerly Cognitive Load) (83.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure` **(Compute Cores)** (Impact: 30.2)
  * `appender` **(Compute Cores)** (Impact: 11.5)
  * `checkForTimeout` **(Compute Cores)** (Impact: 9.5)
  * `shutdown` **(Callbacks & Closures)** (Impact: 6.7)
  * `findFileKey` **(Callbacks & Closures)** (Impact: 3.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 9 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 5`
* *Risk/State:* State Mutation `state_mutation: 10`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.681
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` file, debug, path
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/appenders/tcp.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.786)
- **Top Global Matches:** file_cluster_10: 6.786, file_cluster_15: 7.28, file_cluster_11: 8.131
- **Magnitude:** 86.26 | **LOC:** 93 | **CtrlFlow:** 14.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 22.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (92.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `appender` **(Compute Cores)** (Impact: 24.6)
  * `createSocket` **(Callbacks & Closures)** (Impact: 7.5)
  * `shutdown` **(Callbacks & Closures)** (Impact: 6.3)
  * `log` **(State Mutators)** (Impact: 4.6)
  * `configure` **(Callbacks & Closures)** (Impact: 4.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 6 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 24
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 12`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 2`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 0):` debug, net
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/categories.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.921)
- **Top Global Matches:** file_cluster_10: 5.921, file_cluster_15: 7.566, file_cluster_16: 8.306
- **Magnitude:** 85.88 | **LOC:** 220 | **CtrlFlow:** 11.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 26.253; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `inheritFromParent` **(Many-Argument Workhorses)** (Impact: 23.9)
    * *Intent:* /** * Add inherited config to this category. That includes extra appenders from parent, * and level,...
  * `configForCategory` **(Compute Cores)** (Impact: 9.6)
  * `setup` **(Callbacks & Closures)** (Impact: 5.3)
  * `addCategoryInheritance` **(Callbacks & Closures)** (Impact: 3.3)
    * *Intent:* /** * Walk all categories in the config, and pull down any configuration from parent to child. * Thi...
  * `setLevelForCategory` **(Callbacks & Closures)** (Impact: 1.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 13`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 18`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 26.253
  * `Betweenness (structural):` 0.013978 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 3):` appenders, configuration, levels, debug
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/appenders/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.451)
- **Top Global Matches:** file_cluster_12: 7.451, file_cluster_10: 8.989, file_cluster_15: 9.581
- **Magnitude:** 75.08 | **LOC:** 183 | **CtrlFlow:** 10.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **18**; blast radius 29.877; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.0%), Guard Balance (formerly Safety Score) (58.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (23.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadAppenderModule` **(Compute Cores)** (Impact: 12.5)
  * `createAppender` **(Compute Cores)** (Impact: 9.6)
  * `setup` **(Callbacks & Closures)** (Impact: 8.2)
  * `getAppender` **(Compute Cores)** (Impact: 7.6)
  * `tryLoading` **(Defensive Guards)** (Impact: 2.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 28
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 20`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 29.877
  * `Betweenness (structural):` 0.03871 | `Closeness (structural):` 0.072581
  * `Imports (Out-Degree: 15):` clustering, configuration, layouts, levels, adapters, categoryFilter, console, dateFile...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/levels.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.912)
- **Top Global Matches:** file_cluster_15: 5.912, file_cluster_10: 6.601, file_cluster_11: 7.024
- **Magnitude:** 69.26 | **LOC:** 156 | **CtrlFlow:** 9.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **1**; blast radius 110.962; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Guard Balance (formerly Safety Score) (59.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.2%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getLevel` **(Compute Cores)** (Impact: 11.2)
    * *Intent:* /** * converts given String to corresponding Level */
  * `addLevels` **(Callbacks & Closures)** (Impact: 6.8)
  * `isLessThanOrEqualTo` **(Parameter Forwarders)** (Impact: 3.1)
  * `isGreaterThanOrEqualTo` **(Parameter Forwarders)** (Impact: 3.1)
  * `isEqualTo` **(Parameter Forwarders)** (Impact: 3.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 9 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 13`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 110.962
  * `Betweenness (structural):` 0.003226 | `Closeness (structural):` 0.217742
  * `Imports (Out-Degree: 1):` configuration
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `package/lib/log4js.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.968)
- **Top Global Matches:** file_cluster_12: 6.968, file_cluster_15: 9.3, file_cluster_10: 9.348
- **Magnitude:** 54.48 | **LOC:** 187 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 20.681; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (88.1%), Guard Balance (formerly Safety Score) (55.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (8.5%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `shutdown` **(Many-Argument Workhorses)** (Impact: 14.2)
    * *Intent:* * This callback type is called `shutdownCallback` and is displayed as a global symbol. * */ /** * Sh...
  * `getLogger` **(Compute Cores)** (Impact: 7.6)
    * *Intent:* /** * Get a logger instance. */
  * `configure` **(Compute Cores)** (Impact: 5.3)
  * `complete` **(State Mutators)** (Impact: 4.7)
  * `sendLogEventToAppender` **(Callbacks & Closures)** (Impact: 3.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 9`, Structural Keywords (return/def/void/export) `structural_boundaries: 15`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 1`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.681
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 10):` appenders, recording, categories, clustering, configuration, connect-logger, layouts, levels...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/clustering.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.411)
- **Top Global Matches:** file_cluster_10: 7.411, file_cluster_12: 7.947, file_cluster_15: 9.121
- **Magnitude:** 53.78 | **LOC:** 106 | **CtrlFlow:** 31.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 36.735; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.8%), Guard Balance (formerly Safety Score) (58.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (48.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `receiver` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* // in a multi-process node environment, worker loggers will use // process.send
  * `send` **(Callbacks & Closures)** (Impact: 6.3)
  * `isMaster` **(Callbacks & Closures)** (Impact: 4.1)
  * `onlyOnMaster` **(Callbacks & Closures)** (Impact: 3.5)
  * `isPM2Master` **(Callbacks & Closures)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 18
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 8`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 36.735
  * `Betweenness (structural):` 0.003763 | `Closeness (structural):` 0.134409
  * `Imports (Out-Degree: 2):` LoggingEvent, configuration, cluster, debug
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/appenders/tcp-server.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 7.813)
- **Top Global Matches:** file_cluster_9: 7.813, file_cluster_10: 8.933, file_cluster_15: 10.693
- **Magnitude:** 45.18 | **LOC:** 50 | **CtrlFlow:** 20.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 20.681; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (81.8%), Guard Balance (formerly Safety Score) (61.2%), Complexity Load (formerly Cognitive Load) (57.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure` **(Callbacks & Closures)** (Impact: 16.2)
  * `send` **(Callbacks & Closures)** (Impact: 9.5)
  * `shutdown` **(Callbacks & Closures)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 9`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 6`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 20.681
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` LoggingEvent, clustering, debug, net
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/appenders/dateFile.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.409)
- **Top Global Matches:** file_cluster_12: 7.409, file_cluster_10: 8.409, file_cluster_15: 9.376
- **Magnitude:** 44.42 | **LOC:** 77 | **CtrlFlow:** 9.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 24.131; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.2%)
- **Documentation Coverage:** 83.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `appender` **(Many-Argument Workhorses)** (Impact: 8.4)
    * *Intent:* /** * File appender that rolls files according to a date pattern. * also used to check when to roll ...
  * `configure` **(Compute Cores)** (Impact: 8.0)
  * `app` **(Compute Cores)** (Impact: 4.6)
  * `openTheStream` **(Callbacks & Closures)** (Impact: 2.8)
  * `shutdown` **(State Mutators)** (Impact: 1.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 7`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 6`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.131
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.073733
  * `Imports (Out-Degree: 0):` os, streamroller
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/configuration.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.481)
- **Top Global Matches:** file_cluster_10: 5.481, file_cluster_15: 8.78, file_cluster_2: 8.905
- **Magnitude:** 28.54 | **LOC:** 65 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **2**; blast radius 145.317; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Mutation Surface (formerly State Flux) (47.7%), Connectivity (formerly Api Exposure) (23.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `throwExceptionIf` **(Defensive Guards)** (Impact: 6.6)
  * `anObject` **(Defensive Guards)** (Impact: 4.3)
  * `anInteger` **(Defensive Guards)** (Impact: 4.3)
  * `configure` **(Callbacks & Closures)** (Impact: 2.0)
  * `addPreProcessingListener` **(Callbacks & Closures)** (Impact: 1.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 145.317
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.215054
  * `Imports (Out-Degree: 0):` debug, util
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `package/lib/appenders/adapters.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.657)
- **Top Global Matches:** file_cluster_12: 6.657, file_cluster_7: 8.898, file_cluster_10: 8.993
- **Magnitude:** 25.8 | **LOC:** 47 | **CtrlFlow:** 17.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 22.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `maxFileSizeUnitTransform` **(Defensive Guards)** (Impact: 9.5)
  * `adapter` **(Callbacks & Closures)** (Impact: 3.9)
  * `modifyConfig` **(Callbacks & Closures)** (Impact: 2.9)
  * `fileAppenderAdapter` **(Parameter Forwarders)** (Impact: 1.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/appenders/noLogFilter.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.436)
- **Top Global Matches:** file_cluster_10: 5.436, file_cluster_15: 7.352, file_cluster_2: 8.372
- **Magnitude:** 21.54 | **LOC:** 44 | **CtrlFlow:** 14.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 22.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.1%), Guard Balance (formerly Safety Score) (54.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `noLogFilter` **(Callbacks & Closures)** (Impact: 7.8)
    * *Intent:* /** * Returns a function that will exclude the events in case they match * with the regular expressi...
  * `removeNullOrEmptyRegexp` **(Callbacks & Closures)** (Impact: 3.0)
    * *Intent:* /** * The function removes empty or null regexp from the array */
  * `configure` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 7
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 3`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 0):` debug
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/appenders/categoryFilter.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.059)
- **Top Global Matches:** file_cluster_10: 5.059, file_cluster_15: 6.311, file_cluster_2: 7.484
- **Magnitude:** 13.22 | **LOC:** 20 | **CtrlFlow:** 12.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 22.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `categoryFilter` **(Callbacks & Closures)** (Impact: 5.7)
  * `configure` **(Parameter Forwarders)** (Impact: 2.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 0):` debug
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/appenders/console.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 7.018)
- **Top Global Matches:** file_cluster_7: 7.018, file_cluster_12: 8.539, file_cluster_5: 9.892
- **Magnitude:** 13.08 | **LOC:** 19 | **CtrlFlow:** 7.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 22.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (56.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure` **(Parameter Forwarders)** (Impact: 3.8)
  * `consoleAppender` **(Callbacks & Closures)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/appenders/stderr.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.419)
- **Top Global Matches:** file_cluster_10: 5.419, file_cluster_15: 6.9, file_cluster_2: 7.945
- **Magnitude:** 13.06 | **LOC:** 16 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 22.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure` **(Parameter Forwarders)** (Impact: 3.8)
  * `stderrAppender` **(Callbacks & Closures)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/appenders/stdout.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.419)
- **Top Global Matches:** file_cluster_10: 5.419, file_cluster_15: 6.9, file_cluster_2: 7.945
- **Magnitude:** 13.06 | **LOC:** 16 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 22.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (91.7%), Guard Balance (formerly Safety Score) (54.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `configure` **(Parameter Forwarders)** (Impact: 3.8)
  * `stdoutAppender` **(Callbacks & Closures)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 6
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 2`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/clusteringBrowser.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.375)
- **Top Global Matches:** file_cluster_10: 5.375, file_cluster_2: 9.401, file_cluster_15: 9.446
- **Magnitude:** 13.06 | **LOC:** 20 | **CtrlFlow:** 7.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (81.8%), Mutation Surface (formerly State Flux) (69.0%), Guard Balance (formerly Safety Score) (52.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `onlyOnMaster` **(Callbacks & Closures)** (Impact: 3.5)
  * `sendToListeners` **(Callbacks & Closures)** (Impact: 1.6)
  * `onMessage` **(Callbacks & Closures)** (Impact: 1.6)
  * `isMaster` **(Callbacks & Closures)** (Impact: 1.1)
    * *Intent:* /* istanbul ignore file */ // This is used in browsers only and is designed to allow the rest of // ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 5`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 20.681
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/lib/appenders/logLevelFilter.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.826)
- **Top Global Matches:** file_cluster_15: 5.826, file_cluster_10: 6.533, file_cluster_2: 7.343
- **Magnitude:** 12.16 | **LOC:** 21 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 22.374; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `logLevelFilter` **(Many-Argument Workhorses)** (Impact: 7.4)
  * `configure` **(Parameter Forwarders)** (Impact: 2.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 22.374
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.064516
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/lib/appenders/index.js` -> **Severity: 3.834** (Bridge: 0.0387 * Flux: 99.0473%)
- `package/lib/categories.js` -> **Severity: 1.378** (Bridge: 0.014 * Flux: 98.5617%)
- `package/lib/LoggingEvent.js` -> **Severity: 0.43** (Bridge: 0.0043 * Flux: 100.0%)
- `package/lib/clustering.js` -> **Severity: 0.376** (Bridge: 0.0038 * Flux: 99.7916%)
- `package/lib/levels.js` -> **Severity: 0.322** (Bridge: 0.0032 * Flux: 99.9016%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/lib/levels.js` -> **Severity: 13.05** (Embedded: 0.2177 * Error Risk: 59.9316%)
- `package/lib/configuration.js` -> **Severity: 10.305** (Embedded: 0.2151 * Error Risk: 47.9179%)
- `package/lib/LoggingEvent.js` -> **Severity: 9.71** (Embedded: 0.1437 * Error Risk: 67.5745%)
- `package/lib/clustering.js` -> **Severity: 7.809** (Embedded: 0.1344 * Error Risk: 58.1011%)
- `package/lib/appenders/file.js` -> **Severity: 5.895** (Embedded: 0.0896 * Error Risk: 65.7915%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/lib/configuration.js` -> **Severity: 14531.7** (Blast Radius: 145.317 * Doc Risk: 100.0%)
- `package/lib/levels.js` -> **Severity: 10087.456** (Blast Radius: 110.962 * Doc Risk: 90.9091%)
- `package/lib/LoggingEvent.js` -> **Severity: 5170.279** (Blast Radius: 66.475 * Doc Risk: 77.7778%)
- `package/lib/clustering.js` -> **Severity: 3673.5** (Blast Radius: 36.735 * Doc Risk: 100.0%)
- `package/lib/appenders/file.js` -> **Severity: 3551.289** (Blast Radius: 39.952 * Doc Risk: 88.8889%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 6 literal sites + 2 sites through wrappers = 8

- `stderrAppender` (function, debug_prints, primitive): 1 call sites in 1 files -- `package/lib/appenders/stderr.js`
- `stdoutAppender` (function, debug_prints, primitive): 1 call sites in 1 files -- `package/lib/appenders/stdout.js`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 592 call pairs -- scoped 26.9%, unique 0.0%, ambiguous 5.6%, external 67.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 592 | 26.9% | 0.0% | 5.6% | 67.6% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 27 source files by call graph, 0 headers by include count, 5 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/lib/levels.js` | 6 | 15 | 23 |
| `package/lib/configuration.js` | 5 (+1 possible) | 3 | 1 |
| `package/lib/LoggingEvent.js` | 4 (+1 possible) | 6 | 8 |
| `package/lib/categories.js` | 2 | 5 | 5 |
| `package/lib/appenders/adapters.js` | 1 | 1 | 0 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| debug | 16 | 16 | 0 |
| streamroller | 2 | 2 | 0 |
| date-format | 1 | 1 | 0 |
| flatted | 1 | 1 | 0 |
| rfdc | 1 | 1 | 0 |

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
