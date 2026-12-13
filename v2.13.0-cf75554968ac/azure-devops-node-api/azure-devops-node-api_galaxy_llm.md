# ARCHITECTURAL_BRIEF: azure-devops-node-api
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
- **Scope:** 93 analyzed artifact(s), 24263 LOC.
- **Load-bearing artifact:** `package/interfaces/common/VsoBaseInterfaces.js` -- 37 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `package/WebApi.js` -- pulls in 41 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `package/WebApi.js` at magnitude 430.74 (structural weight, not risk).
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
| Total Artifacts | 164 |
| Analyzed Artifacts (Scanned) | 93 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 71 |
| Total LOC | 24263 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 56.7% |
| Dominant Lang | JAVASCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3311 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4183 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.6943 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 12 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 76 | 22711 | 81.7% |
| JAVASCRIPT | 13 | 1552 | 14.0% |
| PLAINTEXT | 3 | 0 | 3.2% |
| MARKDOWN | 1 | 0 | 1.1% |

## 4.1 SOURCE ENCODINGS
All 93 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 42%, Generic / Templated Code Files 29%, Data / Markup / Trivial 10%, Compute Cores Files 6%, Parameter Forwarders Files 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 89 | 95.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 4 | 4.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 71*

**Composition by Extension & Reason:**
- `.js`: 8x Excluded (Saturation: Line 12 exceeds 500 chars), 2x Excluded (Machine-Generated Source Code Signature: 122 LOC), 2x Excluded (Machine-Generated Source Code Signature: 76 LOC)
- `.ts`: 1x Excluded (Saturation: Line 23 exceeds 500 chars), 1x Excluded (Saturation: Line 26 exceeds 500 chars), 1x Excluded (Saturation: Line 63 exceeds 500 chars)
- `no_extension`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 92.2 | 23.0 | 13.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.3 | 41.5 | 53.5 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 42.6 | 7.9 | 0.0 |
| Test Surface (formerly Testing Exposure) | 2.3 | 80.0 | 29.4 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 78.6 | 11.6 | 8.3 | 5.6 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 39.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 27.1 | 15.9 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 23.1 | 25.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 0 | 0 | 0 | - |
| cleanup | 0 | 0 | 0 | - |
| guards | 59 | 26 | 1 | `package/VsoClient.d.ts` |
| danger | 1293 | 61 | 40 | `package/interfaces/TestInterfaces.d.ts` |
| concurrency | 2310 | 38 | 66 | `package/TaskAgentApiBase.d.ts` |
| connectivity | 2430 | 88 | 72 | `package/interfaces/TestInterfaces.d.ts` |
| io | 5 | 2 | 0 | `package/WebApi.js` |
| crypto | 2 | 2 | 0 | `package/WebApi.js` |
| ipc | 0 | 0 | 0 | - |
| time | 4 | 2 | 0 | `package/Serialization.js` |
| serialization | 2 | 1 | 0 | `package/WebApi.js` |
| regex | 10 | 4 | 0 | `package/Serialization.js` |
| events | 0 | 0 | 0 | - |
| tests | 0 | 0 | 0 | - |
| docs | 8929 | 76 | 259 | `package/interfaces/TestInterfaces.d.ts` |
| debt | 2237 | 37 | 66 | `package/TaskAgentApiBase.d.ts` |
| mutation | 3309 | 86 | 117 | `package/interfaces/ReleaseInterfaces.d.ts` |
| dead_code | 135 | 40 | 1 | `package/WebApi.d.ts` |
| credential | 0 | 0 | 0 | - |
| threat | 0 | 0 | 0 | - |
| ml_ai | 0 | 0 | 0 | - |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `package/WebApi.js` (Hits: 4)
- `package/interfaces/common/VsoBaseInterfaces.d.ts` (Hits: 1)
- `package/AlertApi.d.ts` (Hits: 0)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **VsoBaseInterfaces.js** (`package/interfaces/common/VsoBaseInterfaces.js`) — 37 inbound connections
2. **VSSInterfaces.d.ts** (`package/interfaces/common/VSSInterfaces.d.ts`) — 35 inbound connections
3. **ClientApiBases.js** (`package/ClientApiBases.js`) — 27 inbound connections
4. **CoreInterfaces.d.ts** (`package/interfaces/CoreInterfaces.d.ts`) — 11 inbound connections
5. **GalleryInterfaces.d.ts** (`package/interfaces/GalleryInterfaces.d.ts`) — 4 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **WebApi.js** (`package/WebApi.js`) — 41 outbound dependencies
2. **WebApi.d.ts** (`package/WebApi.d.ts`) — 34 outbound dependencies
3. **WikiApi.d.ts** (`package/WikiApi.d.ts`) — 6 outbound dependencies
4. **CoreApi.d.ts** (`package/CoreApi.d.ts`) — 5 outbound dependencies
5. **GitApi.d.ts** (`package/GitApi.d.ts`) — 5 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_getTranslatedField` **(Many-Argument Workhorses)** (@ `package/Serialization.js`) -> Impact: **91.5** | LOC: 86
- `queryTestRuns` **(Compute Cores)** (@ `package/TestResultsApi.d.ts`) -> Impact: **63.7** | LOC: 1
- `queryTestRuns` **(Compute Cores)** (@ `package/TestResultsApi.d.ts`) -> Impact: **63.7** | LOC: 1
  * *Intent:* * @param {number[]} planIds - Plan Ids of the Runs to be queried, comma separated list of valid ids. * @param {boolean} isAutomated - Automation type ...
- `constructor` **(Many-Argument Workhorses)** (@ `package/WebApi.js`) -> Impact: **53.2** | LOC: 81
  * *Intent:* /* * Factory to return client apis and handlers */
- `readReportingRevisionsGet` **(Compute Cores)** (@ `package/WorkItemTrackingApi.d.ts`) -> Impact: **46.9** | LOC: 1
- `readReportingRevisionsGet` **(Compute Cores)** (@ `package/WorkItemTrackingApi.d.ts`) -> Impact: **46.9** | LOC: 1
  * *Intent:* * * @param {string} project - Project ID or project name * @param {string[]} fields - A list of fields to return in work item revisions. Omit this par...
- `replaceRouteValues` **(Compute Cores)** (@ `package/VsoClient.js`) -> Impact: **44.7** | LOC: 63
  * *Intent:* // helper method copied directly from VSS\WebAPI\restclient.ts
- `getItems` **(Compute Cores)** (@ `package/FileContainerApiBase.d.ts`) -> Impact: **43.3** | LOC: 1
- `getItems` **(Compute Cores)** (@ `package/FileContainerApiBase.d.ts`) -> Impact: **43.3** | LOC: 1
  * *Intent:* * * @param {number} containerId - The requested container Id * @param {string} scope - A guid representing the scope of the container. This is often t...
- `getHfsItem` **(Compute Cores)** (@ `package/GitApi.d.ts`) -> Impact: **39.7** | LOC: 1

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `package` | 42 | 1949.02 | 36.25% | 82.9% |
| `package/opensource/node-http-ntlm` | 2 | 220.44 | 27.56% | 0.0% |
| `package/interfaces` | 32 | 207.13 | 11.48% | 1.77% |
| `package/interfaces/common` | 9 | 106.33 | 9.63% | 11.11% |
| `package/handlers` | 8 | 30.22 | 2.22% | 18.88% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `package/AlertApi.d.ts` -> **100.0%** Exposure
- `package/CIXApi.d.ts` -> **100.0%** Exposure
- `package/CoreApi.d.ts` -> **100.0%** Exposure
- `package/DashboardApi.d.ts` -> **100.0%** Exposure
- `package/ExtensionManagementApi.d.ts` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `package/ClientApiBases.js` -> **100.0%** Exposure
- `package/Serialization.js` -> **100.0%** Exposure
- `package/VsoClient.js` -> **100.0%** Exposure
- `package/interfaces/common/System.js` -> **100.0%** Exposure
- `package/interfaces/common/SystemDataInterfaces.js` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `package/TaskAgentApiBase.d.ts` -> **1** Orphaned Functions | **312** Duplicates
- `package/GitApi.d.ts` -> **1** Orphaned Functions | **304** Duplicates
- `package/TestResultsApi.d.ts` -> **1** Orphaned Functions | **242** Duplicates
- `package/WorkItemTrackingApi.d.ts` -> **1** Orphaned Functions | **180** Duplicates
- `package/GalleryApi.d.ts` -> **1** Orphaned Functions | **168** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `28` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `package/WebApi.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.316)
- **Top Global Matches:** file_cluster_7: 9.316, file_cluster_14: 10.023, file_cluster_12: 11.277
- **Magnitude:** 430.74 | **LOC:** 497 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **41**; blast radius 5.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 42.3913% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Many-Argument Workhorses)** (Impact: 53.2)
    * *Intent:* /* * Factory to return client apis and handlers */
  * `_getResourceAreaUrl` **(Compute Cores)** (Impact: 15.2)
  * `getHandlerFromToken` **(Compute Cores)** (Impact: 7.3)
  * `_readTaskLibSecrets` **(Compute Cores)** (Impact: 6.6)
  * `getLocationsApi` **(Callbacks & Closures)** (Impact: 5.7)
    * *Intent:* // TODO: Don't call resource area here? Will cause infinite loop?
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 18 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 124
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 132`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 88`, TODO / Stub Markers `planned_debt: 24`, Unreferenced Definitions `unreferenced_by_name: 32`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` AlertApi, BuildApi, CIXApi, CoreApi, DashboardApi, ExtensionManagementApi, FeatureManagementApi, FileContainerApi...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/Serialization.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.162)
- **Top Global Matches:** file_cluster_4: 9.162, file_cluster_6: 9.556, file_cluster_9: 12.398
- **Magnitude:** 334.42 | **LOC:** 273 | **CtrlFlow:** 37.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 21.258; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.6%), Guard Balance (formerly Safety Score) (69.3%)
- **Documentation Coverage:** 40.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getTranslatedField` **(Many-Argument Workhorses)** (Impact: 91.5)
  * `_getTranslatedEnumValue` **(Many-Argument Workhorses)** (Impact: 32.0)
  * `_getTranslatedArray` **(Many-Argument Workhorses)** (Impact: 17.0)
  * `_getTranslatedObject` **(Many-Argument Workhorses)** (Impact: 16.6)
  * `deserialize` **(Defensive Guards)** (Impact: 16.5)
    * *Intent:* /** * Process a pure JSON object (e.g. that came from a REST call) and transform it into a JS object...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 37 instances
* *State Mutation (weighted view):* 114
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 76`, Structural Keywords (return/def/void/export) `structural_boundaries: 58`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 40`
* *Architecture:* Public / Exported Surface `api: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.258
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.166126
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/VsoClient.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.025)
- **Top Global Matches:** file_cluster_6: 6.025, file_cluster_4: 10.239, file_cluster_8: 15.226
- **Magnitude:** 295.32 | **LOC:** 266 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **2**; blast radius 24.267; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (94.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.3%)
- **Documentation Coverage:** 28.5714% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `replaceRouteValues` **(Compute Cores)** (Impact: 44.7)
    * *Intent:* // helper method copied directly from VSS\WebAPI\restclient.ts
  * `autoNegotiateApiVersion` **(Compute Cores)** (Impact: 33.7)
  * `queryParamsToStringHelper` **(Compute Cores)** (Impact: 24.1)
  * `getRequestUrl` **(Many-Argument Workhorses)** (Impact: 13.1)
  * `beginGetAreaLocations` **(Compute Cores)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 38 instances
* *Async & Concurrency (weighted view):* 15
* *State Mutation (weighted view):* 128
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 49`, Structural Keywords (return/def/void/export) `structural_boundaries: 42`, Calls & Signatures With Arguments `args: 17`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 52`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.267
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.187541
  * `Imports (Out-Degree: 0):` path, url
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `package/opensource/node-http-ntlm/ntlm.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 4.338)
- **Top Global Matches:** file_cluster_15: 4.338, file_cluster_2: 6.813, file_cluster_16: 7.275
- **Magnitude:** 219.44 | **LOC:** 391 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **1**; blast radius 5.058; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.4%), Complexity Load (formerly Cognitive Load) (55.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `createType3Message` **(Many-Argument Workhorses)** (Impact: 13.4)
  * `parseType2Message` **(Compute Cores)** (Impact: 10.3)
  * `createType1Message` **(Compute Cores)** (Impact: 6.3)
  * `binaryArray2bytes` **(Compute Cores)** (Impact: 6.1)
  * `insertZerosEvery7Bits` **(Compute Cores)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 98`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 1`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 5.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` crypto
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/GitApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 12.8)
- **Top Global Matches:** file_cluster_5: 12.8, file_cluster_0: 14.739, file_cluster_12: 15.499
- **Magnitude:** 144.09 | **LOC:** 1605 | **CtrlFlow:** 210.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 5.202; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.082% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getHfsItem` **(Compute Cores)** (Impact: 39.7)
  * `getHfsItemContent` **(Compute Cores)** (Impact: 39.7)
  * `getHfsItemText` **(Compute Cores)** (Impact: 39.7)
  * `getHfsItemZip` **(Compute Cores)** (Impact: 39.7)
  * `getItem` **(Compute Cores)** (Impact: 39.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 664`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 305`, Function Declarations `func_start: 305`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Duplicated Logic `duplicate_logic: 304`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 304`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 152`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.000111 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 5):` ClientApiBases, CoreInterfaces, GitInterfaces, VSSInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/TaskAgentApi.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.966)
- **Top Global Matches:** file_cluster_12: 6.966, file_cluster_7: 8.959, file_cluster_5: 10.021
- **Magnitude:** 127.3 | **LOC:** 204 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **2**; blast radius 5.918; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (97.0%), Mutation Surface (formerly State Flux) (86.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (55.3%)
- **Documentation Coverage:** 22.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_getAccountUrl` **(Compute Cores)** (Impact: 22.6)
  * `getTaskContentZip` **(Many-Argument Workhorses)** (Impact: 12.3)
    * *Intent:* /** */
  * `getTaskDefinition` **(Many-Argument Workhorses)** (Impact: 12.3)
    * *Intent:* /** */
  * `getTaskDefinitions` **(Compute Cores)** (Impact: 11.1)
    * *Intent:* /** */
  * `deleteTaskDefinition` **(Compute Cores)** (Impact: 8.2)
    * *Intent:* /** */
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 27`, Structural Keywords (return/def/void/export) `structural_boundaries: 55`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 10`
* *Architecture:* Public / Exported Surface `api: 8`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.918
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.021739
  * `Imports (Out-Degree: 0):` TaskAgentApiBase, url
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `package/TaskAgentApiBase.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.355)
- **Top Global Matches:** file_cluster_5: 11.355, file_cluster_0: 12.215, file_cluster_12: 13.883
- **Magnitude:** 81.89 | **LOC:** 1235 | **CtrlFlow:** 89.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 6.492; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.0799% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDeploymentTargets` **(Compute Cores)** (Impact: 39.7)
  * `getDeploymentTargets` **(Compute Cores)** (Impact: 39.7)
    * *Intent:* * * @param {string} project - Project ID or project name * @param {number} deploymentGroupId - ID of...
  * `getTaskGroups` **(Compute Cores)** (Impact: 24.1)
  * `getTaskGroups` **(Compute Cores)** (Impact: 24.1)
    * *Intent:* /** * List task groups. * * @param {string} project - Project ID or project name * @param {string} t...
  * `getAgents` **(Compute Cores)** (Impact: 19.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 290`, Structural Keywords (return/def/void/export) `structural_boundaries: 66`, Calls & Signatures With Arguments `args: 313`, Function Declarations `func_start: 313`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Duplicated Logic `duplicate_logic: 312`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 312`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 156`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.492
  * `Betweenness (structural):` 0.000538 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 4):` ClientApiBases, TaskAgentInterfaces, VSSInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/TestResultsApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.44)
- **Top Global Matches:** file_cluster_5: 11.44, file_cluster_12: 14.958, file_cluster_7: 15.239
- **Magnitude:** 80.68 | **LOC:** 1111 | **CtrlFlow:** 108.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 5.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.1029% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `queryTestRuns` **(Compute Cores)** (Impact: 63.7)
  * `queryTestRuns` **(Compute Cores)** (Impact: 63.7)
    * *Intent:* * @param {number[]} planIds - Plan Ids of the Runs to be queried, comma separated list of valid ids....
  * `getTestRuns` **(Compute Cores)** (Impact: 28.5)
  * `getTestRuns` **(Compute Cores)** (Impact: 28.5)
    * *Intent:* /** * @param {string} project - Project ID or project name * @param {string} buildUri * @param {stri...
  * `getTestResultsByPipeline` **(Compute Cores)** (Impact: 26.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 274`, Structural Keywords (return/def/void/export) `structural_boundaries: 56`, Calls & Signatures With Arguments `args: 243`, Function Declarations `func_start: 243`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Duplicated Logic `duplicate_logic: 242`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 242`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 121`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.000266 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 4):` ClientApiBases, TestInterfaces, VSSInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/ClientApiBases.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.006)
- **Top Global Matches:** file_cluster_12: 6.006, file_cluster_15: 6.988, file_cluster_16: 8.969
- **Magnitude:** 63.56 | **LOC:** 61 | **CtrlFlow:** 15.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **27** in-repo importer(s); it depends on **4**; blast radius 38.12; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.2%), Connectivity (formerly Api Exposure) (78.6%), Guard Balance (formerly Safety Score) (69.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `extractRateLimitHeaders` **(Compute Cores)** (Impact: 16.8)
  * `createAcceptHeader` **(Parameter Forwarders)** (Impact: 3.6)
  * `constructor` **(State Mutators)** (Impact: 2.6)
  * `formatResponse` **(Parameter Forwarders)** (Impact: 2.4)
  * `createRequestOptions` **(Parameter Forwarders)** (Impact: 2.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 7 instances
* *State Mutation (weighted view):* 29
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 38.12
  * `Betweenness (structural):` 0.007286 | `Closeness (structural):` 0.298447
  * `Imports (Out-Degree: 2):` Serialization, VsoClient, HttpClient, RestClient
  * `Imported By (In-Degree: 27):` (Excluded from Brief to save tokens)

### `package/WorkItemTrackingApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.703)
- **Top Global Matches:** file_cluster_5: 11.703, file_cluster_0: 13.123, file_cluster_12: 14.431
- **Magnitude:** 60.36 | **LOC:** 830 | **CtrlFlow:** 133.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 5.202; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.1381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readReportingRevisionsGet` **(Compute Cores)** (Impact: 46.9)
  * `readReportingRevisionsGet` **(Compute Cores)** (Impact: 46.9)
    * *Intent:* * * @param {string} project - Project ID or project name * @param {string[]} fields - A list of fiel...
  * `updateWorkItem` **(Compute Cores)** (Impact: 18.1)
  * `updateWorkItem` **(Compute Cores)** (Impact: 18.1)
    * *Intent:* /** * Updates a single work item. * * @param {VSSInterfaces.JsonPatchDocument} document - The JSON P...
  * `getComments` **(Compute Cores)** (Impact: 17.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 270`, Structural Keywords (return/def/void/export) `structural_boundaries: 43`, Calls & Signatures With Arguments `args: 181`, Function Declarations `func_start: 181`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Duplicated Logic `duplicate_logic: 180`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 180`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 90`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.00017 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 5):` ClientApiBases, CoreInterfaces, WorkItemTrackingInterfaces, VSSInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/interfaces/common/SystemDataInterfaces.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.07)
- **Top Global Matches:** file_cluster_2: 5.07, file_cluster_12: 6.07, file_cluster_17: 6.438
- **Magnitude:** 54.48 | **LOC:** 174 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 7.543; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (39.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 33`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Documentation Blocks `doc: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 7.543
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0301
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/GalleryApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 12.543)
- **Top Global Matches:** file_cluster_5: 12.543, file_cluster_14: 14.231, file_cluster_7: 15.086
- **Magnitude:** 48.38 | **LOC:** 697 | **CtrlFlow:** 91.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 5.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.1479% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getCategoryTree` **(Compute Cores)** (Impact: 21.1)
  * `getCategoryTree` **(Compute Cores)** (Impact: 21.1)
    * *Intent:* /** * @param {string} product * @param {string} categoryId * @param {number} lcid * @param {string} ...
  * `getRootCategories` **(Compute Cores)** (Impact: 15.9)
  * `getAssetWithToken` **(Compute Cores)** (Impact: 15.9)
  * `getRootCategories` **(Compute Cores)** (Impact: 15.9)
    * *Intent:* /** * @param {string} product * @param {number} lcid * @param {string} source * @param {string} prod...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 172`, Structural Keywords (return/def/void/export) `structural_boundaries: 57`, Calls & Signatures With Arguments `args: 169`, Function Declarations `func_start: 169`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, Duplicated Logic `duplicate_logic: 168`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 168`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 84`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.000179 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 3):` GalleryCompatHttpClientBase, GalleryInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/TfvcApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 13.967)
- **Top Global Matches:** file_cluster_0: 13.967, file_cluster_9: 16.667, file_cluster_5: 16.865
- **Magnitude:** 29.59 | **LOC:** 255 | **CtrlFlow:** 282.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 5.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.5102% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getChangeset` **(Compute Cores)** (Impact: 38.2)
  * `getChangeset` **(Compute Cores)** (Impact: 38.2)
    * *Intent:* * Retrieve a Tfvc Changeset * * @param {number} id - Changeset Id to retrieve. * @param {string} pro...
  * `getItem` **(Compute Cores)** (Impact: 24.1)
  * `getItemContent` **(Compute Cores)** (Impact: 24.1)
  * `getItemText` **(Compute Cores)** (Impact: 24.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 12`, Calls & Signatures With Arguments `args: 49`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Duplicated Logic `duplicate_logic: 48`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 48`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 24`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.000146 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 4):` ClientApiBases, TfvcInterfaces, VSSInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/interfaces/common/System.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.053)
- **Top Global Matches:** file_cluster_7: 5.053, file_cluster_12: 6.27, file_cluster_5: 8.611
- **Magnitude:** 29.52 | **LOC:** 48 | **CtrlFlow:** 3.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 6.805; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (56.3%), Connectivity (formerly Api Exposure) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 9`
* *Architecture:* Public / Exported Surface `api: 5`
* *Defense:* Documentation Blocks `doc: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 6.805
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.016304
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/TestPlanApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 10.325)
- **Top Global Matches:** file_cluster_0: 10.325, file_cluster_15: 13.947, file_cluster_5: 14.258
- **Magnitude:** 27.71 | **LOC:** 452 | **CtrlFlow:** 91.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 5.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.2632% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getTestCaseList` **(Compute Cores)** (Impact: 31.2)
  * `getTestCaseList` **(Compute Cores)** (Impact: 31.2)
    * *Intent:* * Get Test Case List return those test cases which have all the configuration Ids as mentioned in th...
  * `getPointsList` **(Compute Cores)** (Impact: 22.2)
  * `getPointsList` **(Compute Cores)** (Impact: 22.2)
    * *Intent:* /** * Get all the points inside a suite based on some filters * * @param {string} project - Project ...
  * `getTestEntityCountByPlanId` **(Compute Cores)** (Impact: 21.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 94`, Structural Keywords (return/def/void/export) `structural_boundaries: 30`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Duplicated Logic `duplicate_logic: 94`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 94`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 47`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.000146 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 4):` ClientApiBases, TestPlanInterfaces, VSSInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/interfaces/TaskAgentInterfaces.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.774)
- **Top Global Matches:** file_cluster_7: 4.774, file_cluster_12: 6.804, file_cluster_5: 8.611
- **Magnitude:** 23.85 | **LOC:** 4223 | **CtrlFlow:** 42.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 8.976; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.3%), Mutation Surface (formerly State Flux) (54.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (13.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 48 instances
* *State Mutation (weighted view):* 147
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 971`, Structural Keywords (return/def/void/export) `structural_boundaries: 660`, Class / Struct Declarations `class_start: 268`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 117`, State Mutation `state_mutation: 51`
* *Architecture:* Public / Exported Surface `api: 269`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 642`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.976
  * `Betweenness (structural):` 0.001075 | `Closeness (structural):` 0.034783
  * `Imports (Out-Degree: 3):` DistributedTaskCommonInterfaces, FormInputInterfaces, VSSInterfaces
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/interfaces/TestInterfaces.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.975)
- **Top Global Matches:** file_cluster_7: 4.975, file_cluster_12: 6.92, file_cluster_5: 8.734
- **Magnitude:** 23.33 | **LOC:** 6096 | **CtrlFlow:** 48.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 8.77; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (24.0%), Complexity Load (formerly Cognitive Load) (13.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 27 instances
* *State Mutation (weighted view):* 93
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1459`, Structural Keywords (return/def/void/export) `structural_boundaries: 664`, Class / Struct Declarations `class_start: 298`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 151`, State Mutation `state_mutation: 39`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 299`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1037`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.77
  * `Betweenness (structural):` 0.000776 | `Closeness (structural):` 0.03882
  * `Imports (Out-Degree: 3):` CoreInterfaces, SystemDataInterfaces, VSSInterfaces
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/WorkApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.894)
- **Top Global Matches:** file_cluster_0: 8.894, file_cluster_15: 13.297, file_cluster_5: 13.394
- **Magnitude:** 19.96 | **LOC:** 504 | **CtrlFlow:** 18.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 5.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.2101% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getDeliveryTimelineData` **(Compute Cores)** (Impact: 9.8)
  * `getDeliveryTimelineData` **(Compute Cores)** (Impact: 9.8)
    * *Intent:* /** * Get Delivery View Data * * @param {string} project - Project ID or project name * @param {stri...
  * `getBoardBadge` **(Generic / Templated Code)** (Impact: 6.8)
  * `getBoardBadgeData` **(Compute Cores)** (Impact: 6.8)
  * `getPredefinedQueryResults` **(Generic / Templated Code)** (Impact: 6.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 119`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Duplicated Logic `duplicate_logic: 118`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 118`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 59`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.000273 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 4):` ClientApiBases, CoreInterfaces, WorkInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/interfaces/ReleaseInterfaces.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.726)
- **Top Global Matches:** file_cluster_7: 4.726, file_cluster_12: 6.725, file_cluster_5: 8.575
- **Magnitude:** 19.6 | **LOC:** 4544 | **CtrlFlow:** 40.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 5.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (49.6%), Connectivity (formerly Api Exposure) (12.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 38 instances
* *State Mutation (weighted view):* 119
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 814`, Structural Keywords (return/def/void/export) `structural_boundaries: 540`, Class / Struct Declarations `class_start: 217`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 100`, State Mutation `state_mutation: 43`
* *Architecture:* Public / Exported Surface `api: 218`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 849`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` DistributedTaskCommonInterfaces, FormInputInterfaces, VSSInterfaces
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/interfaces/GitInterfaces.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.392)
- **Top Global Matches:** file_cluster_7: 4.392, file_cluster_12: 7.571, file_cluster_5: 8.21
- **Magnitude:** 19.36 | **LOC:** 4349 | **CtrlFlow:** 39.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **3**; blast radius 11.605; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (41.0%), Connectivity (formerly Api Exposure) (13.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 100
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 784`, Structural Keywords (return/def/void/export) `structural_boundaries: 583`, Class / Struct Declarations `class_start: 232`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 142`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 233`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 795`, Locks & Synchronization `sync_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 11.605
  * `Betweenness (structural):` 0.001015 | `Closeness (structural):` 0.034783
  * `Imports (Out-Degree: 3):` CoreInterfaces, PolicyInterfaces, VSSInterfaces
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `package/WorkItemTrackingProcessApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.111)
- **Top Global Matches:** file_cluster_0: 9.111, file_cluster_15: 13.48, file_cluster_5: 13.548
- **Magnitude:** 19.22 | **LOC:** 522 | **CtrlFlow:** 14.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 5.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.2174% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 6.8)
  * `moveControlToGroup` **(Generic / Templated Code)** (Impact: 5.3)
  * `moveControlToGroup` **(Generic / Templated Code)** (Impact: 5.3)
    * *Intent:* /** * Moves a control to a specified group. * * @param {WorkItemTrackingProcessInterfaces.Control} c...
  * `getWorkItemTypeField` **(Generic / Templated Code)** (Impact: 4.5)
  * `getWorkItemTypeField` **(Generic / Templated Code)** (Impact: 4.5)
    * *Intent:* /** * Returns a field in a work item type. * * @param {string} processId - The ID of the process. * ...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 115`, Function Declarations `func_start: 115`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Duplicated Logic `duplicate_logic: 114`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 114`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 57`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.000129 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 3):` ClientApiBases, WorkItemTrackingProcessInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/CoreApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 10.409)
- **Top Global Matches:** file_cluster_5: 10.409, file_cluster_0: 13.755, file_cluster_12: 13.919
- **Magnitude:** 15.9 | **LOC:** 260 | **CtrlFlow:** 77.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 5.202; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.3425% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `getProjects` **(Compute Cores)** (Impact: 14.7)
  * `getProjects` **(Compute Cores)** (Impact: 14.7)
    * *Intent:* /** * Get all projects in the organization that the authenticated user has access to. * * @param {an...
  * `getTeams` **(Compute Cores)** (Impact: 12.3)
  * `getTeams` **(Compute Cores)** (Impact: 12.3)
    * *Intent:* /** * Get a list of teams. * * @param {string} projectId * @param {boolean} mine - If true return al...
  * `getAllTeams` **(Compute Cores)** (Impact: 11.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 60`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Duplicated Logic `duplicate_logic: 66`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 66`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.00017 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 5):` ClientApiBases, CoreInterfaces, OperationsInterfaces, VSSInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/WikiApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 11.125)
- **Top Global Matches:** file_cluster_5: 11.125, file_cluster_0: 13.373, file_cluster_12: 14.44
- **Magnitude:** 15.53 | **LOC:** 244 | **CtrlFlow:** 110.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 5.202; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.5556% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `listComments` **(Compute Cores)** (Impact: 22.2)
  * `listComments` **(Compute Cores)** (Impact: 22.2)
    * *Intent:* /** * Returns a pageable list of comments. * * @param {string} project - Project ID or project name ...
  * `getPageText` **(Compute Cores)** (Impact: 13.3)
  * `getPageZip` **(Compute Cores)** (Impact: 13.3)
  * `getPageText` **(Compute Cores)** (Impact: 13.3)
    * *Intent:* /** * Gets metadata or content of the wiki page for the provided path. Content negotiation is done b...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 45`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Duplicated Logic `duplicate_logic: 44`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 44`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 22`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.000326 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 6):` ClientApiBases, CommentsInterfaces, GitInterfaces, WikiInterfaces, VSSInterfaces, VsoBaseInterfaces
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `package/interfaces/BuildInterfaces.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 4.875)
- **Top Global Matches:** file_cluster_7: 4.875, file_cluster_12: 6.48, file_cluster_5: 8.455
- **Magnitude:** 15.23 | **LOC:** 3621 | **CtrlFlow:** 42.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 5.058; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (46.1%), Connectivity (formerly Api Exposure) (12.6%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 26 instances
* *State Mutation (weighted view):* 86
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 644`, Structural Keywords (return/def/void/export) `structural_boundaries: 446`, Class / Struct Declarations `class_start: 172`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 69`, State Mutation `state_mutation: 34`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 173`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 696`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 5.058
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` CoreInterfaces, DistributedTaskCommonInterfaces, TestInterfaces, TfvcInterfaces, VSSInterfaces
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `package/WorkItemTrackingProcessDefinitionsApi.d.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.262)
- **Top Global Matches:** file_cluster_0: 9.262, file_cluster_15: 13.54, file_cluster_5: 13.608
- **Magnitude:** 15.02 | **LOC:** 425 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 5.202; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Concurrency Surface (formerly Concurrency) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 25.2688% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `constructor` **(Compute Cores)** (Impact: 6.8)
  * `setControlInGroup` **(Generic / Templated Code)** (Impact: 5.3)
  * `setControlInGroup` **(Generic / Templated Code)** (Impact: 5.3)
    * *Intent:* /** * Moves a control to a new group * * @param {WorkItemTrackingProcessDefinitionsInterfaces.Contro...
  * `getWorkItemType` **(Generic / Templated Code)** (Impact: 4.0)
  * `getWorkItemType` **(Generic / Templated Code)** (Impact: 4.0)
    * *Intent:* /** * Returns a work item type of the process. * * @param {string} processId - The ID of the process...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 93`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Duplicated Logic `duplicate_logic: 92`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 92`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 46`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.202
  * `Betweenness (structural):` 0.000129 | `Closeness (structural):` 0.01087
  * `Imports (Out-Degree: 3):` ClientApiBases, WorkItemTrackingProcessDefinitionsInterfaces, VsoBaseInterfaces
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

- `package/ClientApiBases.js` -> **Severity: 0.729** (Bridge: 0.0073 * Flux: 100.0%)
- `package/interfaces/common/VSSInterfaces.d.ts` -> **Severity: 0.404** (Bridge: 0.0094 * Flux: 42.8225%)
- `package/interfaces/CoreInterfaces.d.ts` -> **Severity: 0.155** (Bridge: 0.0026 * Flux: 58.8707%)
- `package/interfaces/GalleryInterfaces.d.ts` -> **Severity: 0.062** (Bridge: 0.0009 * Flux: 69.0297%)
- `package/interfaces/TaskAgentInterfaces.d.ts` -> **Severity: 0.058** (Bridge: 0.0011 * Flux: 54.0157%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `package/interfaces/common/VSSInterfaces.d.ts` -> **Severity: 24.677** (Embedded: 0.4078 * Error Risk: 60.5164%)
- `package/ClientApiBases.js` -> **Severity: 20.723** (Embedded: 0.2984 * Error Risk: 69.4345%)
- `package/VsoClient.js` -> **Severity: 13.942** (Embedded: 0.1875 * Error Risk: 74.3435%)
- `package/interfaces/GraphInterfaces.d.ts` -> **Severity: 13.508** (Embedded: 0.2384 * Error Risk: 56.6667%)
- `package/Serialization.js` -> **Severity: 11.518** (Embedded: 0.1661 * Error Risk: 69.3307%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `package/ClientApiBases.js` -> **Severity: 1906.0** (Blast Radius: 38.12 * Doc Risk: 50.0%)
- `package/Serialization.js` -> **Severity: 850.32** (Blast Radius: 21.258 * Doc Risk: 40.0%)
- `package/VsoClient.js` -> **Severity: 693.342** (Blast Radius: 24.267 * Doc Risk: 28.5714%)
- `package/handlers/basiccreds.js` -> **Severity: 577.5** (Blast Radius: 5.775 * Doc Risk: 100.0%)
- `package/handlers/bearertoken.js` -> **Severity: 577.5** (Blast Radius: 5.775 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 350 call pairs -- scoped 25.1%, unique 0.0%, ambiguous 1.7%, external 73.1%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| javascript | 350 | 25.1% | 0.0% | 1.7% | 73.1% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 49 source files by call graph, 0 headers by include count, 44 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `package/VsoClient.js` | 2 (+1 possible) | 6 | 8 |
| `package/ClientApiBases.js` | 1 | 1 | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| typed-rest-client | 14 | 16 | 0 |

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
