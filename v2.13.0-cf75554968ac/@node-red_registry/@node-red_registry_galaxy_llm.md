# ARCHITECTURAL_BRIEF: @node-red_registry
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
- **Scope:** 13 analyzed artifact(s), 3038 LOC.
- **Load-bearing artifact:** `package/lib/registry.js` -- 4 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/lib/installer.js` -- pulls in 11 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/lib/registry.js` at magnitude 585.6 (structural weight, not risk).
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
| Total Artifacts | 14 |
| Analyzed Artifacts (Scanned) | 13 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1 |
| Total LOC | 3038 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 92.9% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.1353 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.3424 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 61.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.3 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| JAVASCRIPT | 11 | 3038 | 84.6% |
| MARKDOWN | 1 | 0 | 7.7% |
| PLAINTEXT | 1 | 0 | 7.7% |

## 4.1 SOURCE ENCODINGS
All 13 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Micro Repo (<30 files)`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Micro Repo (<30 files)` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (3) 46%, Large Core Modules (2) 23%, Data / Markup / Trivial 15%, Callbacks & Closures Files 8%, Parameter Forwarders Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 11 | 84.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 2 | 15.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1*

**Composition by Extension & Reason:**
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 95.4 | 67.4 | 78.7 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 47.9 | 70.0 | 62.4 | 65.3 | 50.6 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 16.7 | 6.0 | 8.7 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 58.9 | 80.0 | 80.0 |
| Connectivity (formerly API Exposure) | 12.3 | 59.3 | 22.7 | 15.4 | 29.8 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 52.0 | 82.6 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 13.7 | 100.0 | 84.2 | 100.0 | 100.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 18.5 | 5.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 50.0 | 100.0 | 92.5 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2 | 1 | 0 | `package/lib/subflow.js` |
| cleanup | 2 | 1 | 0 | `package/lib/installer.js` |
| guards | 85 | 6 | 22 | `package/lib/localfilesystem.js` |
| danger | 47 | 5 | 11 | `package/lib/installer.js` |
| concurrency | 110 | 6 | 36 | `package/lib/loader.js` |
| connectivity | 25 | 11 | 4 | `package/lib/util.js` |
| io | 46 | 6 | 10 | `package/lib/localfilesystem.js` |
| crypto | 0 | 0 | 0 | - |
| ipc | 3 | 1 | 0 | `package/lib/installer.js` |
| time | 0 | 0 | 0 | - |
| serialization | 9 | 5 | 2 | `package/lib/installer.js` |
| regex | 55 | 7 | 16 | `package/lib/installer.js` |
| events | 8 | 4 | 3 | `package/lib/installer.js` |
| tests | 0 | 0 | 0 | - |
| docs | 43 | 8 | 11 | `package/lib/index.js` |
| debt | 20 | 6 | 3 | `package/lib/loader.js` |
| mutation | 1149 | 11 | 218 | `package/lib/registry.js` |
| dead_code | 19 | 5 | 7 | `package/lib/registry.js` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 1 | 1 | 0 | `package/lib/subflow.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/lib/localfilesystem.js` (Hits: 13)
- `package/lib/installer.js` (Hits: 10)
- `package/lib/loader.js` (Hits: 10)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **registry.js** (`package/lib/registry.js`) — 4 inbound connections
2. **util.js** (`package/lib/util.js`) — 4 inbound connections
3. **externalModules.js** (`package/lib/externalModules.js`) — 3 inbound connections
4. **library.js** (`package/lib/library.js`) — 3 inbound connections
5. **plugins.js** (`package/lib/plugins.js`) — 3 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **installer.js** (`package/lib/installer.js`) — 11 outbound dependencies
2. **externalModules.js** (`package/lib/externalModules.js`) — 7 outbound dependencies
3. **index.js** (`package/lib/index.js`) — 7 outbound dependencies
4. **loader.js** (`package/lib/loader.js`) — 7 outbound dependencies
5. **registry.js** (`package/lib/registry.js`) — 6 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `installModule` **(Many-Argument Workhorses)** (@ `package/lib/installer.js`) -> Impact: **110.5** | LOC: 171
- `scanDirForNodesModules` **(Many-Argument Workhorses)** (@ `package/lib/localfilesystem.js`) -> Impact: **65.5** | LOC: 71
- `generateSubflowConfig` **(Compute Cores)** (@ `package/lib/subflow.js`) -> Impact: **57.2** | LOC: 98
- `getNodeFiles` **(Compute Cores)** (@ `package/lib/localfilesystem.js`) -> Impact: **40.9** | LOC: 111
- `checkFlowDependencies` **(Compute Cores)** (@ `package/lib/externalModules.js`) -> Impact: **32.5** | LOC: 56
- `exportPluginSettings` **(Compute Cores)** (@ `package/lib/plugins.js`) -> Impact: **31.7** | LOC: 40
- `checkModuleAllowed` **(Many-Argument Workhorses)** (@ `package/lib/util.js`) -> Impact: **30.7** | LOC: 33
- `copyObjectProperties` **(Compute Cores)** (@ `package/lib/util.js`) -> Impact: **25.6** | LOC: 20
- `loadModuleFiles` **(Callbacks & Closures)** (@ `package/lib/loader.js`) -> Impact: **23.7** | LOC: 50
- `getLocalNodeFiles` **(Defensive Guards)** (@ `package/lib/localfilesystem.js`) -> Impact: **22.9** | LOC: 43
  * *Intent:* /** * Synchronously walks the directory looking for node files. */

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package/lib` | 11 | 3060.46 | 67.4% | 5.98% |
| `package` | 2 | 2.0 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/lib/util.js` -> **16.6986%** Exposure
- `package/lib/loader.js` -> **12.2717%** Exposure
- `package/lib/installer.js` -> **9.8969%** Exposure
- `package/lib/localfilesystem.js` -> **9.1962%** Exposure
- `package/lib/externalModules.js` -> **9.0248%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/lib/library.js` -> **100.0%** Exposure
- `package/lib/localfilesystem.js` -> **100.0%** Exposure
- `package/lib/plugins.js` -> **100.0%** Exposure
- `package/lib/installer.js` -> **99.9999%** Exposure
- `package/lib/loader.js` -> **99.9999%** Exposure

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `30` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/lib/registry.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.3)
- **Top Global Matches:** file_cluster_15: 7.3, file_cluster_4: 7.781, file_cluster_9: 8.363
- **Magnitude:** 585.6 | **LOC:** 779 | **CtrlFlow:** 22.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 138.451; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (82.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `removeModule` **(Compute Cores)** (Impact: 22.9)
  * `saveNodeList` **(I/O & Config Routines)** (Impact: 18.6)
  * `getNodeList` **(Compute Cores)** (Impact: 16.9)
  * `cleanModuleList` **(I/O & Config Routines)** (Impact: 16.9)
  * `addModule` **(Compute Cores)** (Impact: 16.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 77 instances
* *Async & Concurrency (weighted view):* 30
* *State Mutation (weighted view):* 261
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 117`, Structural Keywords (return/def/void/export) `structural_boundaries: 158`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 34`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 107`, Commented-Out Code `dead_code: 8`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 138.451
  * `Betweenness (structural):` 0.127525 | `Closeness (structural):` 0.340278
  * `Imports (Out-Degree: 3):` externalModules, library, subflow, util, fs, path
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/installer.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.453)
- **Top Global Matches:** file_cluster_6: 7.453, file_cluster_4: 10.68, file_cluster_8: 16.545
- **Magnitude:** 573.6 | **LOC:** 626 | **CtrlFlow:** 24.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 38.044; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `installModule` **(Many-Argument Workhorses)** (Impact: 110.5)
  * `init` **(Compute Cores)** (Impact: 20.9)
  * `installTarball` **(Compute Cores)** (Impact: 20.9)
  * `checkPrereq` **(Defensive Guards)** (Impact: 18.6)
  * `getModuleVersionFromNPM` **(Many-Argument Workhorses)** (Impact: 18.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 15 instances
* *Amplified Cascading Flux:* 63 instances
* *Async & Concurrency (weighted view):* 111
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 92`, Structural Keywords (return/def/void/export) `structural_boundaries: 117`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 78`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 36`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 38.044
  * `Betweenness (structural):` 0.002525 | `Closeness (structural):` 0.194444
  * `Imports (Out-Degree: 5):` index, library, plugins, registry, util, util, child_process, fs-extra...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/loader.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.121)
- **Top Global Matches:** file_cluster_9: 8.121, file_cluster_15: 8.731, file_cluster_12: 8.944
- **Magnitude:** 553.88 | **LOC:** 560 | **CtrlFlow:** 18.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 38.044; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 93.75% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadModuleFiles` **(Callbacks & Closures)** (Impact: 23.7)
  * `loadModuleTypeFiles` **(Defensive Guards)** (Impact: 20.2)
  * `loadNodeSet` **(Defensive Guards)** (Impact: 18.3)
    * *Intent:* /** * Loads the specified node into the runtime * has the following properties added: * err: any err...
  * `loadNodeTemplate` **(Compute Cores)** (Impact: 15.6)
  * `loadPlugin` **(Defensive Guards)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 27 instances
* *Amplified Cascading Flux:* 62 instances
* *Async & Concurrency (weighted view):* 172
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 75`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 73`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 37`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 38.044
  * `Betweenness (structural):` 0.04798 | `Closeness (structural):` 0.204167
  * `Imports (Out-Degree: 3):` localfilesystem, registry, util, util, fs-extra, path, semver
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/localfilesystem.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.163)
- **Top Global Matches:** file_cluster_6: 7.163, file_cluster_4: 8.367, file_cluster_9: 15.256
- **Magnitude:** 492.52 | **LOC:** 596 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 38.23; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.0%), Complexity Load (formerly Cognitive Load) (55.7%)
- **Documentation Coverage:** 73.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scanDirForNodesModules` **(Many-Argument Workhorses)** (Impact: 65.5)
  * `getNodeFiles` **(Compute Cores)** (Impact: 40.9)
  * `getLocalNodeFiles` **(Defensive Guards)** (Impact: 22.9)
    * *Intent:* /** * Synchronously walks the directory looking for node files. */
  * `scanTreeForNodesModules` **(Compute Cores)** (Impact: 21.7)
    * *Intent:* /** * Scans the node_modules path for nodes */
  * `convertModuleFileListToObject` **(Compute Cores)** (Impact: 17.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 75 instances
* *State Mutation (weighted view):* 243
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 87`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 93`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 38.23
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.170139
  * `Imports (Out-Degree: 1):` util, util, fs, path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/externalModules.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.78)
- **Top Global Matches:** file_cluster_4: 6.78, file_cluster_15: 11.162, file_cluster_6: 11.356
- **Magnitude:** 251.98 | **LOC:** 313 | **CtrlFlow:** 21.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **7**; blast radius 130.594; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (94.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkFlowDependencies` **(Compute Cores)** (Impact: 32.5)
  * `installModule` **(Callbacks & Closures)** (Impact: 20.1)
  * `init` **(Compute Cores)** (Impact: 9.3)
  * `parseModuleName` **(Compute Cores)** (Impact: 8.1)
  * `refreshExternalModules` **(Defensive Guards)** (Impact: 7.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 46
* *State Mutation (weighted view):* 95
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 39`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 41`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 21`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 130.594
  * `Betweenness (structural):` 0.10101 | `Closeness (structural):` 0.371212
  * `Imports (Out-Degree: 1):` util, util, clone, fs-extra, module, path, url
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/plugins.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.116)
- **Top Global Matches:** file_cluster_4: 6.116, file_cluster_6: 9.922, file_cluster_9: 11.125
- **Magnitude:** 206.84 | **LOC:** 248 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 97.834; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.7%), Guard Balance (formerly Safety Score) (68.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exportPluginSettings` **(Compute Cores)** (Impact: 31.7)
  * `registerPlugin` **(Many-Argument Workhorses)** (Impact: 13.4)
  * `removeModule` **(Defensive Guards)** (Impact: 13.1)
  * `getPluginInfo` **(Compute Cores)** (Impact: 11.2)
  * `getPluginConfig` **(Compute Cores)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 44`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 39`, Commented-Out Code `dead_code: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 97.834
  * `Betweenness (structural):` 0.022727 | `Closeness (structural):` 0.340278
  * `Imports (Out-Degree: 1):` registry, util, clone
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/util.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.89)
- **Top Global Matches:** file_cluster_15: 6.89, file_cluster_10: 7.276, file_cluster_16: 8.828
- **Magnitude:** 152.06 | **LOC:** 208 | **CtrlFlow:** 23.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 188.199; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (95.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.4%), Connectivity (formerly Api Exposure) (59.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `checkModuleAllowed` **(Many-Argument Workhorses)** (Impact: 30.7)
  * `copyObjectProperties` **(Compute Cores)** (Impact: 25.6)
  * `checkAgainstList` **(Compute Cores)** (Impact: 14.7)
  * `createNodeApi` **(Callbacks & Closures)** (Impact: 9.1)
  * `requireModule` **(Compute Cores)** (Impact: 6.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 11`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 188.199
  * `Betweenness (structural):` 0.256313 | `Closeness (structural):` 0.371212
  * `Imports (Out-Degree: 3):` externalModules, index, util, path, semver, url
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/lib/subflow.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.899)
- **Top Global Matches:** file_cluster_8: 7.899, file_cluster_6: 13.477, file_cluster_4: 21.557
- **Magnitude:** 123.46 | **LOC:** 127 | **CtrlFlow:** 34.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 66.678; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (86.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateSubflowConfig` **(Compute Cores)** (Impact: 57.2)
  * `oneditsave` **(Compute Cores)** (Impact: 17.1)
  * `getSubflowType` **(Compute Cores)** (Impact: 4.5)
  * `label` **(Interface Declarations)** (Impact: 2.1)
  * `labelStyle` **(Interface Declarations)** (Impact: 2.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 7`
* *Risk/State:* State Mutation `state_mutation: 11`
* *Architecture:* Public / Exported Surface `api: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 66.678
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.266667
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/lib/library.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.911)
- **Top Global Matches:** file_cluster_10: 6.911, file_cluster_15: 7.41, file_cluster_11: 8.161
- **Magnitude:** 98.58 | **LOC:** 99 | **CtrlFlow:** 18.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **2**; blast radius 83.739; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.9%), Guard Balance (formerly Safety Score) (69.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getFlowsFromPath` **(Callbacks & Closures)** (Impact: 14.3)
  * `removeNodeExamplesDir` **(Compute Cores)** (Impact: 6.1)
  * `addNodeExamplesDir` **(Callbacks & Closures)** (Impact: 5.6)
  * `getExampleFlowPath` **(Parameter Forwarders)** (Impact: 3.8)
  * `init` **(State Mutators)** (Impact: 1.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 12 instances
* *Async & Concurrency (weighted view):* 26
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 6`
* *Risk/State:* State Mutation `state_mutation: 14`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 6`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 83.739
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.355556
  * `Imports (Out-Degree: 0):` fs, path
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/lib/index.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.669)
- **Top Global Matches:** file_cluster_10: 6.669, file_cluster_11: 7.366, file_cluster_15: 8.366
- **Magnitude:** 16.72 | **LOC:** 330 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 87.241; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (89.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.9%), Connectivity (formerly Api Exposure) (14.6%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `enableNodeSet` **(Callbacks & Closures)** (Impact: 3.4)
  * `init` **(State Mutators)** (Impact: 2.0)
    * *Intent:* /** * Initialise the registry with a reference to a runtime object */
  * `addModule` **(Callbacks & Closures)** (Impact: 1.7)
  * `load` **(Interface Declarations)** (Impact: 1.2)
    * *Intent:* /** * Triggers the intial discovery and loading of all Node-RED node modules. * found on the node pa...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 4`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 7`
* *Defense:* Documentation Blocks `doc: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 87.241
  * `Betweenness (structural):` 0.229798 | `Closeness (structural):` 0.272222
  * `Imports (Out-Degree: 7):` deprecated, externalModules, installer, library, loader, plugins, registry
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/lib/deprecated.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.242)
- **Top Global Matches:** file_cluster_15: 5.242, file_cluster_2: 5.505, file_cluster_10: 5.868
- **Magnitude:** 5.22 | **LOC:** 66 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 38.044; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (29.8%), Mutation Surface (formerly State Flux) (16.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get` **(Parameter Forwarders)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 1`, Function Declarations `func_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.044
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.231884
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/README.md` (MARKDOWN | Tier 1)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.451
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/package.json` (PLAINTEXT | Tier 2)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 27.451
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

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `package/lib/util.js` -> **Severity: 24.501** (Bridge: 0.2563 * Flux: 95.59%)
- `package/lib/registry.js` -> **Severity: 12.752** (Bridge: 0.1275 * Flux: 99.9999%)
- `package/lib/externalModules.js` -> **Severity: 10.101** (Bridge: 0.101 * Flux: 99.9994%)
- `package/lib/loader.js` -> **Severity: 4.798** (Bridge: 0.048 * Flux: 99.9999%)
- `package/lib/index.js` -> **Severity: 3.159** (Bridge: 0.2298 * Flux: 13.7452%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/lib/library.js` -> **Severity: 24.565** (Embedded: 0.3556 * Error Risk: 69.0884%)
- `package/lib/externalModules.js` -> **Severity: 23.776** (Embedded: 0.3712 * Error Risk: 64.0484%)
- `package/lib/plugins.js` -> **Severity: 23.233** (Embedded: 0.3403 * Error Risk: 68.2768%)
- `package/lib/registry.js` -> **Severity: 23.074** (Embedded: 0.3403 * Error Risk: 67.8105%)
- `package/lib/util.js` -> **Severity: 20.801** (Embedded: 0.3712 * Error Risk: 56.0343%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/lib/util.js` -> **Severity: 18819.9** (Blast Radius: 188.199 * Doc Risk: 100.0%)
- `package/lib/registry.js` -> **Severity: 13845.1** (Blast Radius: 138.451 * Doc Risk: 100.0%)
- `package/lib/externalModules.js` -> **Severity: 13059.4** (Blast Radius: 130.594 * Doc Risk: 100.0%)
- `package/lib/plugins.js` -> **Severity: 9783.4** (Blast Radius: 97.834 * Doc Risk: 100.0%)
- `package/lib/library.js` -> **Severity: 8373.9** (Blast Radius: 83.739 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 604 call pairs -- scoped 25.5%, unique 0.0%, ambiguous 0.0%, external 74.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 604 | 25.5% | 0.0% | 0.0% | 74.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 11 source files by call graph, 0 headers by include count, 2 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/lib/registry.js` | 4 | 13 | 17 |
| `package/lib/util.js` | 4 | 11 | 13 |
| `package/lib/installer.js` | 1 | 1 | 2 |
| `package/lib/loader.js` | 1 | 1 | 4 |
| `package/lib/localfilesystem.js` | 1 | 2 | 8 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @node-red/util | 7 | 7 | 0 |
| fs-extra | 3 | 3 | 0 |
| clone | 2 | 2 | 0 |
| semver | 2 | 2 | 0 |
| tar | 1 | 1 | 0 |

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
